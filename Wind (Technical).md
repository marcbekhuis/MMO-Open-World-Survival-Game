# Wind in Unreal Engine 5

A technical design and implementation research guide based on the [Wind specification](Wind.md), covering the wind field, the air that flyers push around, the effects of that air on the world, how the field is drawn on foliage, cloth, effects, and clouds, and the cloud layer that the field carries.

## Research Baseline

This guide follows the same Unreal Engine 5.9 baseline as [Server Architecture (Technical)](<Server-architecture (Technical).md>). Engine facts were checked against Epic's documentation on 7 December 2026 and are linked where first used; the Dynamic Wind and Niagara facts of sections 5.2 and 5.5 were rechecked against the installed 5.9.0 engine and the 5.9 release notes on 11 December 2026. Where a fact comes only from a forum post or a third-party source, the sentence says so. The code is an implementation sketch: it shows the shape of the data and the order of the logic, and every API call needs validating against the engine version in use before it becomes production code.

The wind field is a rule system, specified as plain functions over plain data and independent of Unreal actors, like the flight rules of [Flight (Technical)](<Flight (Technical).md>) that sample it. Unreal is the integration layer that draws the result. Two engine facts shape that split. The [Wind Directional Source](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWindDirectionalSourceComponent) and the scene's wind parameters live on the rendering side, reachable only through [`FSceneInterface`](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FSceneInterface) in C++, and whether they exist on a headless dedicated server is unverified. The engine's newer [Dynamic Wind for Nanite Foliage](https://dev.epicgames.com/documentation/unreal-engine/dynamic-wind-for-nanite-foliage-in-unreal-engine) is a presentation system too. The game's own field is therefore the single source of wind, and every engine wind feature is one of its consumers.

---

## Table of Contents

1. [Pipeline Overview](#1-pipeline-overview)
2. [The Wind Field](#2-the-wind-field)
3. [Local Sources from Flyers](#3-local-sources-from-flyers)
4. [Effects on the World](#4-effects-on-the-world)
5. [Drawing the Wind](#5-drawing-the-wind)
6. [Clouds](#6-clouds)
7. [Network and Cost](#7-network-and-cost)
8. [Design Validation Cases](#8-design-validation-cases)
9. [Further Reading](#9-further-reading)

---

## 1. Pipeline Overview

```
Server (authoritative)                                  Every client (presentation)
----------------------                                  ---------------------------
weather state, terrain grids ─► UWindFieldSubsystem ◄── same replicated inputs ──► UWindFieldSubsystem
                                   │  base field (layers 1-5)                         │
replicated flyer state ──────────► UWindSourceSubsystem ◄── same flyer state ───────► UWindSourceSubsystem
                                   │  mean downwash, wakes                            │  + wingbeat pulses
                                   ▼                                                  ▼
                  UWindEffectsSubsystem (section 4)                 UWindPresentationSubsystem (section 5)
                  flames, fire fanning, smoke, dust                 Dynamic Wind forces, wind volume texture,
                                                                    cloth, effects, cloud carving
                  UCloudFieldSubsystem (section 6) ◄────────────── same function ────► cloud layout texture
                  sight through cloud, icing, cold                                     Volumetric Cloud material
```

The server and every client compute the base field and the flyer sources from the same replicated inputs, so no wind is sent over the network. The server uses the result for rules; each client uses it to draw. Only the clients add the wingbeat pulses, which are presentation.

## 2. The Wind Field

### 2.1 Composition

`UWindFieldSubsystem` answers one question: what is the air doing at this point at this time. It is a deterministic function of replicated weather state and cooked terrain data, so the server and the owning client get the same answer for flight prediction, and every client can draw its wind from it.

```cpp
struct FWindSample
{
    FVector3f Horizontal;   // m/s, prevailing wind adjusted for height and terrain
    float Vertical;         // m/s; positive is lift (ridge, thermal), negative is sink
    float Turbulence;       // 0..1, gust amplitude used for drift, pull-out margin, and presentation noise
};
```

The base sample sums five layers:

1. **Prevailing wind.** Each region's direction and strength for the current season and weather, from the weather state that [Weather, Time, and Seasons](Weather-time-and-seasons.md) defines, replicated as a few numbers per region and blended across region edges.
2. **Height profile.** Wind speed grows with height above ground by a power law whose exponent depends on surface roughness, so it is weak and broken near the ground and strong and steady higher up. Roughness — forest, open water, built-up ground — comes from a land-cover grid baked with the level, and the same grid sets the near-ground turbulence that decays with height.
3. **Ridge lift.** Where the wind blows against rising terrain, the air is pushed upward in proportion to the wind speed and the slope facing it, decaying with height above the slope. The terrain gradient is precomputed per tile, so the term costs a lookup.
4. **Thermals and sink.** By day, thermals rise over surfaces with a heat factor from their biome, strongest over the [Mesa](Biomes/Mesa.md) and the [Scorching Desert](Biomes/Scorching-desert.md), scaled by sun elevation. Cold water gives gentle sink, and night removes thermals entirely.
5. **Cloud turbulence.** Inside convective and storm cloud, read from the cloud field of [section 6.1](#61-the-cloud-layout), `Turbulence` rises with the cloud's density class, so flying through a building storm tower is rough before the weather severity of [Flight (Technical)](<Flight (Technical).md#72-weather>) forces a landing.

Thermals are discrete columns with a position, radius, strength, and lifetime. A column drifts with the wind at its mid-height and leans with the height profile, so the birds and flyers that circle in it are carried along with it; a column that stood still in a wind could not be held by a bird that circles at 11 metres a second. The server rolls them for each region and time window and replicates the short list, rather than having clients reproduce them from a seed, for the same reason the [Settlement Generation guide](<Settlement-generation (Technical).md>) gives: Epic makes no promise that a seeded random stream matches across platforms.

### 2.2 Who Samples What

The flight rules sample the base field only. A flyer's own downwash does not act on itself, and the wakes of other flyers are left out of the flight rules so that the owning client's prediction never depends on the interpolated position of another creature. Everything else — the effects of section 4 and all presentation — samples the base field plus the local sources of section 3:

```cpp
FWindSample UWindFieldSubsystem::SampleBase(const FVector& PosSI, double TimeS) const;   // flight, breath, survival
FWindSample UWindFieldSubsystem::SampleWithSources(const FVector& PosSI, double TimeS) const;   // effects, presentation
```

The survival layer reads the base field for the wind chill of [Survival](Survival.md#temperature-and-exposure), and [Procedural Animation (Technical)](<Procedural-animation (Technical).md#45-wind>) reads it at a flyer's body and wingtips.

## 3. Local Sources from Flyers

### 3.1 The Source Record

A local source is a small, short-lived disturbance of the air with a shape and a strength. `UWindSourceSubsystem` keeps the list on the server and on every client and sums the sources' contributions into `SampleWithSources`.

```cpp
enum class EWindSourceKind : uint8
{
    Downwash,   // a cone of air driven down from a flyer's wings
    Outwash,    // the same air spreading radially along the ground under a low flyer
    Vortex,     // one of a wake's pair of counter-rotating line vortices
    Burst       // a single expanding pulse: a landing, a standing launch
};

struct FWindSource
{
    EWindSourceKind Kind;
    FVector PositionSI;        // metres; the cone apex, the burst centre, or the vortex segment's midpoint
    FVector AxisSI;            // cone or vortex direction, unit length
    float RadiusM;             // footprint; for a cone, the radius at one span below the apex
    float StrengthMs;          // characteristic speed at the core, m/s
    float AgeS = 0.f;
    float LifetimeS;           // the source fades to zero over its lifetime
    uint32 OwnerId;            // the flyer that made it, for caps and debugging
};
```

### 3.2 Downwash from Momentum

A flyer of weight `W = m·g` and wingspan `b` supports itself by driving air down through a disc of area `A = π (b/2)²`. Momentum theory gives the induced speed in a hover as

```
v_h = sqrt(W / (2 ρ A))           ρ = 1,2 kg/m³ at sea level, falling with altitude
```

and in forward flight at airspeed `V` the same weight is carried by a larger mass of air, so the induced speed falls:

```
v_i ≈ v_h² / max(V, v_h)
```

For a flyer of 5 tonnes and a 35-metre span, the scale of a [Royal Dragon](Creatures/Royal-dragon.md), `v_h` is about 4,6 m/s, and at a cruise of 25 m/s the steady wash falls below 1 m/s. For the [Highland Dragon](Creatures/Highland-dragon.md), 70 tonnes on a 90-metre span, `v_h` is about 6,7 m/s over a disc more than six times larger. These figures come from the simple theory above and have not been checked against measured animal flight; they set the order of magnitude, and the presentation gain of [section 5.1](#51-the-wind-volume) adjusts the look.

The flight sub-mode of [Flight (Technical)](<Flight (Technical).md#31-sub-modes-and-transitions>) scales the result:

| Sub-mode | Downwash strength | Pulses | Notes |
|---|---|---|---|
| `StandingLaunch`, `Hover` | `v_h × 1,5` | deep | the hardest work; also emits a `Burst` of `v_h × 3` at lift-off |
| `Powered`, climbing | `v_i × 1,3` | deep | |
| `Powered`, level | `v_i` | shallow | |
| `Settle` | `v_h × 1,2` | deep | emits a `Burst` of `v_h × 3` at touchdown |
| `Glide` | `v_i × (1 − max(0, WingFold))` | none | a steady wake only; nothing once the wings are folded |
| `ManaDrift`, `ManaSurge` | 0 | none | mana-borne lift moves no air |

When the flyer's height above ground `h` is less than its span, the cone meets the ground and an `Outwash` source spreads radially from the point beneath it, at the downwash strength scaled by `(1 − h / b)` and decaying with distance beyond one span. Real rotor outwash studies, such as [NASA's measurements of rotorcraft outwash](https://ntrs.nasa.gov/api/citations/20160006428/downloads/20160006428.pdf), place its peak within about one rotor diameter of the ground, which is the shape this term follows.

### 3.3 Wingbeat Pulses

Real flapping wings shed a pulse of air with each downstroke rather than a steady stream. The pulses are what make the canopy bow and spring back in time with the wings, and they are presentation only. Each client multiplies the downwash strength by a pulse shaped from the wing-stroke phase that [Procedural Animation (Technical)](<Procedural-animation (Technical).md#4-the-flight-solve>) already advances, with the stroke depth setting the amplitude: a deep stroke peaks near twice the mean, a shallow one barely above it. The server uses the mean, so no rule depends on a phase that clients advance on their own.

### 3.4 Wakes

A flyer leaves a pair of counter-rotating vortices along its track. Their circulation follows from the weight it carries and its speed, `Γ = W / (ρ V b₀)` with the vortex spacing `b₀ = π b / 4`, and the pair sinks at `w = Γ / (2π b₀)` while drifting with the base field. The source subsystem drops a `Vortex` segment pair every few metres of track while the flyer is in `Powered`, `Settle`, or a `Glide` with its wings less than half folded, below a height of three spans, with a lifetime of 8 seconds as a reference value, so a low pass leaves a line of stirred treetops that keeps moving after the flyer has gone. Segments are swept along the path between ticks, so a fast flyer leaves a continuous wake rather than a dotted one.

### 3.5 Caps

Only flyers heavy enough to matter emit sources: a reference threshold of 50 kilograms keeps birds and small creatures out of the list. Each client keeps sources for the 16 nearest qualifying flyers and the server keeps them for every qualifying flyer in a region it owns. Sources beyond three spans above the ground are dropped for everything except clouds, which read them at any height ([section 6.4](#64-flyers-in-cloud)).

## 4. Effects on the World

`UWindEffectsSubsystem` runs on the server at 5 Hz. For each qualifying flyer below three spans, it gathers the world objects inside its sources' footprint and applies the rules below, sampling `SampleWithSources` with the mean downwash and any `Burst`. A Royal Dragon's burst of about 14 m/s puts out a torch and a Highland Dragon's of about 20 m/s puts out any campfire, while neither does so by flying past. Every effect it causes is replicated state, so every client sees the same flame go out and the same smoke clear.

| Object | Owner of the rule | Effect of strong local wind |
|---|---|---|
| Exposed flames — torches, candles, open lanterns, campfires | [Fire (Technical)](<Fire (Technical).md#5-wind-and-fire>) | Go out above their extinguish threshold |
| Burning vegetation, pieces, and patches | [Fire (Technical)](<Fire (Technical).md#5-wind-and-fire>) | Fanned: intensity and spread rate rise with the wind across them |
| Burning mist from a dragon's breath | [Fire (Technical)](<Fire (Technical).md#3-dragon-fire>) | Carried with the wind, which can blow it back over its target or its source |
| Smoke volumes | [Fire (Technical)](<Fire (Technical).md#6-smoke>) | Dispersed above a threshold; otherwise advected |
| Loose surfaces — dry sand and soil, powder snow, ash | this guide | Raise an obscuring dust volume |

Loose surfaces are the ground's [surface types](https://dev.epicgames.com/documentation/unreal-engine/add-a-surface-type-in-unreal-engine), the same physical materials that flight's strip validation reads. When the outwash over such a surface exceeds a lift threshold, a reference value of 5 m/s, the subsystem spawns a dust volume: a sphere about one span across, lasting about 4 seconds, which blocks AI sight through the same occlusion test smoke uses and is drawn on clients as a dust or snow cloud. A `Burst` over loose ground raises the largest volume, which is why a dragon landing on a dry riverbed blinds everyone near it.

Tall grass and brush are drawn flattened by every client from the same replicated flyer state, so a player lying in grass beneath a dragon is exposed to every other player's eyes without a server rule. AI perception does not model concealment in grass, so nothing changes on the server.

## 5. Drawing the Wind

### 5.1 The Wind Volume

Each client rasterises the field around the camera into a small 3D velocity texture every frame: a reference of 128 × 128 × 32 cells at 2 metres, centred on the camera and snapped to the cell grid to keep it from swimming. Each cell holds `SampleWithSources` plus the wingbeat pulses, multiplied by a presentation gain of 1 by default, which art direction may raise for flyer sources alone when the physical numbers read too subtly on screen. Grass, ground cover, particles, and the cloud material read this texture; the Dynamic Wind path below reads it as an external velocity volume.

### 5.2 Trees, Shrubs, and Large Plants

Trees, shrubs, and other large plants use Epic's [Dynamic Wind for Nanite Foliage](https://dev.epicgames.com/documentation/unreal-engine/dynamic-wind-for-nanite-foliage-in-unreal-engine). Epic's documentation states its requirements and limits:

- it is Experimental, in 5.8 and still in 5.9, with a warning to use caution when shipping it;
- it requires Shader Model 6 and [Nanite Foliage](https://dev.epicgames.com/documentation/unreal-engine/nanite-foliage), itself Experimental, and plants built as skeletal meshes, authored in the Procedural Vegetation Editor or imported through USD or JSON;
- it offers Dynamic Wind Force components with Radial, Directional, Swirl, and Cone shapes and burst or Friedlander pulse events, Push Capsules that follow moving actors, and up to four external velocity volume textures;
- a plant reached by a force or capsule is promoted to its own simulation, capped per mesh by Max Active Instances, 256 by default, and demoted after a 3-second grace period.

An Epic staff post on the Unreal forums in September 2026 said Dynamic Wind was expected to be production-ready in 5.9 and that Niagara-authored velocity volumes are planned. It was not: the [5.9 Preview release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-preview-release-notes) of 19 November 2026 still called it Experimental, and the 5.9.0 engine ships the plugin marked Experimental. They describe each bone simulated on the GPU as a slow sway plus a fast flutter from its mass and exposure, plants sharing a small set of simulations until a local force promotes them, and a lighter, stylised mode at lower cost. The same notes add Nanite culling that handles skinned and world-position-offset instances as their own class of work, which is the forest case this game stresses. The final [5.9 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes) add force-based simulation, a drag-and-integrator mode that is the plugin's default and lets each plant react to gameplay forces and wind drag on its own, beside a cheaper stateless mode with no per-instance forces, together with skeletal wind data imported through USD. The game builds on this path and tracks the plugin across engine versions.

The mapping is direct. The prevailing wind of each region drives a Directional force from the base field. A flyer's `Downwash` is a Cone force attached to the creature with the wingbeat pulses as its amplitude curve, its `Burst` events are burst forces at the point beneath it, and its `Vortex` segments are Swirl forces left behind along its track. A Push Capsule on each large creature's body handles physical contact, so a dragon landing among saplings pushes them aside, and the wind volume of section 5.1 is bound as an external velocity volume for everything the forces do not express. Max Active Instances per tree mesh is the main cost lever: a dragon's low pass over dense forest promotes the canopy along its trough, and the cap decides how wide that trough can be drawn.

A swaying plant has no body of its own that can stop anything, so collision is a separate, rigid shape beside it. Each tree carries an undrawn cylinder as wide as its trunk and half as tall as the tree, at most 8 metres, which stops bodies, arrows, and sight tests and does not sway. The trees that [Movement](Movement.md#climbing) lets a person climb by their low branches carry rigid limbs for those branches as well. Every other branch bears nothing, and small birds sit on authored perch points that carry no collision. Shrubs and saplings have no collision and can be walked and shot through.

### 5.3 Grass and Ground Cover

Grass, standing crops, and low ground cover sway rather than bend at joints, and there are far more of them than of trees. Their materials displace vertices by world position offset from the wind volume texture, which keeps them off the skeletal Dynamic Wind path and keeps the Nanite bounds cost of world position offset to short meshes, where it is smallest; Epic's Nanite Foliage documentation explains that world position offset forces worst-case displacement bounds, the reason it moved tall foliage to skinning.

### 5.4 Cloth, Hair, and Thin Materials

Every [Chaos Cloth](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/ClothingSimulation/SetWind) asset — cloaks, banners, tent walls, sails, awnings, hides on a frame — receives one wind velocity per cloth component per frame, sampled from `SampleWithSources` at the component's bounds centre, with the pulses added. Cloth simulation runs on the CPU, so one vector per component is the right granularity, and a banner 300 metres away is updated at the reduced rate of its LOD. Drag and lift are set per asset, so a sail catches far more wind than a cloak. Groom hair and fur are fed the same sampled vector; their wind inputs in 5.8 are unverified and need checking before implementation.

### 5.5 Effects

Smoke, embers, falling leaves, dust, spray, and snow are Niagara systems that read the wind volume through a sampler on the texture. Epic offers no 3D wind-field data interface for Niagara, in 5.8 or in 5.9, so the sampler is the game's own. Flyer sources drive three more cosmetic systems from the same data. An `Outwash` or `Burst` over a water surface spawns spray and a ripple ring, and a low `Downwash` over water leaves a spray line along the track. The same sources over snow, scree, or dust on a slope steeper than a reference 30 degrees spawn small sliding sloughs of snow or a pour of grit off the ledges below. Neither changes the terrain or any rule.

## 6. Clouds

### 6.1 The Cloud Layout

Clouds are drawn by the engine but decided by the game, for the reason the wind is: rules cannot depend on what a client happens to render. `UCloudFieldSubsystem` is a deterministic function of the replicated weather state and cooked noise tiles, evaluated identically on the server and on every client.

```cpp
enum class ECloudClass : uint8 { Clear, Fair, Layer, Towering, Storm };
enum class ECloudLayer : uint8 { Low, High };

struct FCloudLayerState    // one per layer in each region's replicated weather state
{
    ECloudClass Class;     // the high layer takes only Clear, Fair, or Layer
    float Coverage;        // 0..1
    float BaseAltitudeM;   // above the world datum
    float TopAltitudeM;
};

struct FCloudSample
{
    float Coverage;        // 0..1 at this column, both layers combined
    float Density;         // 0..1 at the queried point, 0 in clear air
    ECloudLayer Layer;     // the layer the point lies in; undefined when Density is 0
    ECloudClass Class;     // that layer's class
};
```

Each region's weather state carries a `FCloudLayerState` for each of the two layers, blended across region edges like the prevailing wind. The low layer holds every class. Its base follows the region's ground, with valley mist as a low base in a `Layer` class and mountain caps as `Fair` coverage pinned to the peaks, and in clear and settled weather its top stays at least a reference 800 metres below the high layer's base, which is the gap flyers cross. The [Floating Islands](Biomes/Floating-islands.md) hang from about 500 metres to 3 kilometres up, so the lowest lie beneath the low layer or inside it and the highest ride in the gap, just under the ice cloud. The high layer is a thin band of ice cloud whose base is set at a reference 300 metres below the world's thin-air altitude from [Flight (Technical)](<Flight (Technical).md#73-altitude-and-cold>), with a reference thickness of 600 metres, about 3 200 metres by default, so its height moves with that one server setting rather than drifting apart from it. Its density is capped at a reference 0,3, so it veils the sun rather than blacking it out. A `Towering` low layer raises tower tops through the gap into the high band. A `Storm` low layer sets its top above the high layer's top and fills the gap across its coverage, which is how the gap closes. The fine shape inside each envelope comes from tiling noise textures cooked with the game, sampled at positions advected by the wind at that layer's mid-height, so the high layer drifts faster than the low one, as the height profile of [section 2.1](#21-composition) gives, and the same clouds drift past the same ridge for everyone. The noise is a cooked texture rather than a seeded random stream, for the cross-platform reason given in [section 2.1](#21-composition).

### 6.2 Rendering

Clients draw clouds with the [Volumetric Cloud component](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-cloud-component-in-unreal-engine) and its [cloud material](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-cloud-material-in-unreal-engine), alongside the Sky Atmosphere. The cloud material is a Volume-domain material, and the game's material reads a cloud layout texture each client builds from `UCloudFieldSubsystem` around the camera, plus the same cooked noise, so what is drawn and what the server evaluates come from one function.

Epic's guidance for gameplay that flies through cloud is followed as written: Quality Mode 0, Beer shadow maps rather than ray-marched shadows, and a single multiple-scattering octave. Epic documents that the highest quality mode does not support intersection with opaque meshes and that the cloud system does not support ray tracing; the game uses neither.

The component draws a single slab of cloud between its Layer Bottom Altitude and Layer Height, listed in the [component properties](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-cloud-component-properties-in-unreal-engine), so both layers live in one component. Its bottom sits at the world datum and its height reaches the top of the high band, and the material builds each layer inside the slab from the sample's altitude, read through the Cloud Sample Attributes node, masked to that layer's base and top from the layout texture, then joins the two by taking the larger density at each sample. That joining method comes from a [community forum thread](https://forums.unrealengine.com/t/multiple-volumetric-cloud-layers/229217) and is unverified. Epic's pages disagree on whether Layer Height counts from the ground or from Layer Bottom, so the value is checked against 5.9 when the component is set up. The slab is thicker than a single deck would need, and most of it is empty air between the layers, so the march's cost over the empty gap is a validation case below.

Clouds cast their shadows on the land through the sun's [directional light](https://dev.epicgames.com/documentation/en-us/unreal-engine/directional-lights-in-unreal-engine) with Cast Cloud Shadows enabled; the moon's light, the second of the two directional lights the component accepts, does the same more faintly. The engine builds a cloud shadow map by marching the cloud material toward the light, so the darkening on the ground is the transmittance through the cloud above it, and a shadow's depth follows the density the sun passes through without any rule of the game's own. Thin high cloud and the ragged edges of a heap shade lightly, a dense deck heavily, and the two layers stack because the march passes through both. Because both layers are one volume, the Beer shadow map that lights the cloud itself also lets the high layer shade the top of the low deck, which is the shadow a flyer in the gap sees sliding across the floor beneath it. The light's Cloud Shadow on Surface Strength is a global multiplier set below 1, so the darkest storm leaves the ground readable; forum reports of terrain going black at full strength are the reason, and the value is tuned in prototyping. The cloud shadow's extent around the camera and its map resolution are scalability settings. A flyer high in the gap sees cloud shadows across the land to the extent's edge and none beyond it, so the extent is set against the [render distance](Dynamic-culling-and-render-distance.md) at which that view still reads. The drawn shadow is presentation, derived by every client from the same cloud field, so every player sees the same shade in the same place. The server reads the same field for the one rule that depends on it, the sun's heat ([section 6.3](#63-cloud-in-play)).

The golden orange of the layers at sunrise and dusk comes from the light that reaches them, never from a tint the game paints on. The sun's directional light is the Sky Atmosphere's sun light, so the atmosphere filters it along its long, low path at dawn and it arrives at the cloud already warm. The component's Use Per Sample Atmospheric Light Transmittance is enabled, which the [component properties](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-cloud-component-properties-in-unreal-engine) describe as applying the atmosphere's transmittance at each cloud sample rather than once for the whole light. That lets the top of the low deck and the underside of the high layer, at different heights, take their own shades of gold and copper. The option costs more than the global transmittance, and a [community report](https://community.cesium.com/t/terrain-lighting-bug-in-scene-with-volumetric-clouds-after-upgrading-to-ue5/23371) links it to wrong terrain lighting with the sun at grazing angles, which is the sunrise case itself; the report is unverified and is a validation case below. Epic's [SIGGRAPH 2020 course](https://blog.selfshadow.com/publications/s2020-shading-course/hillaire/s2020_pbs_hillaire_slides.pdf) notes that multiple scattering is what keeps a sunset from looking yellowish, so the single multiple-scattering octave chosen above is judged at dawn as well as at noon. Whether the layers catch the sun while the valleys below are still in the planet's shadow depends on how the Sky Atmosphere's planet model lights the cloud with the sun near the horizon, which is unverified and measured in the same case.

### 6.3 Cloud in Play

The server reads the cloud field for five rules, which [Weather, Time, and Seasons](Weather-time-and-seasons.md#clouds) describes in play:

- **Sight.** An [AI Perception](https://dev.epicgames.com/documentation/unreal-engine/ai-perception-in-unreal-engine) sight check between two points marches the cloud field in eight samples and accumulates optical depth; above a threshold the sight is blocked. A hunting dragon that loses its prey into a cloud bank loses sight of it, and its abandonment timer starts. Players see what their client draws, which is the same cloud.
- **Cold and wet.** Inside cloud, a character counts as standing in wet weather for the exposure rules of [Survival](Survival.md#temperature-and-exposure), on top of the altitude lapse that flight already supplies.
- **Shade.** For the exposure rules of [Survival](Survival.md#temperature-and-exposure) the server works out how much sun reaches a character: one trace toward the sun for anything solid, then the same eight-sample march through the cloud above, giving a share between 0 and 1. It runs every two seconds for characters under an open sky in daylight and only where the biome's heat or cold makes a difference. The sun's part of the heat is multiplied by that share.
- **Icing.** Where the air inside cloud is below freezing, ice builds on a winged flyer at a rate set by cloud density and airspeed, and its mass is added to the flight load of [Flight (Technical)](<Flight (Technical).md#71-load>), raising climb cost and stall speed. Ice sheds once the flyer is in clear air above freezing, and slowly in clear air below it. Ice on the wings is drawn on clients from a replicated quantised fraction.
- **Turbulence.** The fifth layer of the base field ([section 2.1](#21-composition)).

### 6.4 Flyers in Cloud

The tunnels, vortices, and vapour that a flyer drags through cloud are presentation. The cloud material carries a small array of carve capsules, the 8 nearest flyers inside cloud, each with a start and end point, a radius of about half a span, and an age, passed in through a material parameter collection. Density inside a capsule is reduced and returns over a reference of 20 seconds, so a tunnel closes behind a dragon from the edges in. `Vortex` sources inside cloud twist the noise lookup around their axis, which curls the tunnel walls. At the points where a flyer enters and leaves a cloud face, Niagara systems throw wisps, torn puffs, and a short trail of vapour pulled out behind the wings, which carry the drama a slow density change cannot.

No shipped game or engine sample found during research disturbs volumetric clouds this way. Microsoft Flight Simulator does not, by its forum community's account, and Guerrilla describes flying through clouds as the hardest performance case of its own cloud system in [Nubis, Evolved](https://www.guerrilla-games.com/read/nubis-evolved). Feeding positions into a cloud material through a parameter collection, and the cost of the carve per ray-march sample, are therefore unverified and are among the validation cases below. Real hole-punch clouds are an ice-crystal effect that grows slowly over hours, as [NASA's Earth Observatory](https://earthobservatory.nasa.gov/images/152486/making-sense-of-holes-in-the-clouds) describes; the quick-closing tunnel of a dragon is the game's own invention and is not modelled on them.

### 6.5 Light Inside Cloud

When dragons fight inside a cloud bank, an observer outside sees only the cloud lit from within: orange blooms that swell and fade as each jet of fire pours, now here, now there, with a dark shape crossing the glow when a flyer passes near the cloud's face. Lightning lights a storm tower the same way.

The engine does not provide this directly. Epic's documentation lists only atmospheric directional lights and the Sky Light as lighting the volumetric cloud, and community reports agree that point and spot lights placed inside a cloud have no effect, while they do light volumetric fog. The game therefore adds an emissive term to its cloud material. A light array, a reference of 8 entries, each with a position, radius, and colour times intensity, is filled each frame from replicated events — a dragon's fire jet while it pours, a large fire spell, a lightning strike from the weather — and passed through the same parameter collection as the carve capsules. Each ray-march sample inside a light's sphere adds emission scaled by the local density and a smooth falloff from the light, which makes the dense heart of the cloud glow brightest and the ragged edges least. A cloud-space bounding check skips the loop for samples far from every light. The creatures themselves receive an ordinary dynamic light from their own fire, so a flyer near the cloud's face is lit or silhouetted against the glow without the cloud casting a shadow on it.

Guerrilla's GDC talk on [real-time volumetric superstorms](https://gdcvault.com/play/1028023/The-Real-Time-Volumetric-Superstorms) covers internal lightning in its cloud system, which is the closest precedent found; its method was not reviewed. The glow has no self-shadowing inside the cloud, its per-sample cost is unmeasured, and the cloud's temporal reprojection may smear a fast flash, so all three are validation cases. Because every input is replicated state, every observer sees the same flash at the same place, which turns a fight in the clouds into something a whole valley can watch.

## 7. Network and Cost

The wind field, flyer sources, and cloud field cost no bandwidth of their own. Their inputs are the replicated region weather state, the short thermal list, and each flyer's position, velocity, sub-mode, and mass, all of which other systems already replicate. Clients interpolate remote flyers, so their sources trail the server's by the interpolation delay; the rules run on the server's sources, and the visual lag is a fraction of a second on a creature already seen at that position.

The server's added work is the source list and the 5 Hz effects pass for qualifying flyers below three spans, which is small beside the flight rules those flyers already run. A client's cost is the wind volume rasterisation, the force components and promoted plants of Dynamic Wind, cloth sampling, and the cloud carve and light loops; each has a cap in this guide, and the scalability settings lower the volume's resolution, Max Active Instances, the cloud array sizes, and the cloth update rate.

## 8. Design Validation Cases

Prototyping should demonstrate each of the following before the system is considered sound:

| Scenario | Expected outcome |
|---|---|
| A Royal Dragon makes a standing launch beside a camp with torches and a cooking fire | The torches go out on every client at the same moment; the cooking fire gutters; a burning cart beside it flares and spreads |
| The same dragon passes low over dense forest at cruise, then glides the same line | The canopy bows in a pulsed trough and keeps stirring along the track for several seconds; the glide leaves a faint even wake with no pulses |
| A smoke screen across a ford, then a dragon passing low over it | The smoke drifts with the wind, then tears apart under the downwash, and AI sight across the ford is restored |
| A Highland Dragon lands on a dry riverbed among players and AI scouts | A dust cloud about one span across blinds AI sight for a few seconds and is drawn on every client |
| Dynamic Wind with a flyer's Cone force and Push Capsule over a forest at the density of the [Ancient Forest](Biomes/Ancient-forest.md) | The trough reads clearly within the Max Active Instances cap and the frame budget; the cap's effect on the trough's width is measured |
| A banner, a cloak, and a tent wall under a dragon taking off | All three snap with each wingbeat pulse and settle after it leaves |
| A dragon flies through a cloud bank, then bursts from its top | A tunnel opens and closes from its edges over about 20 seconds; vapour trails from the wings at the exit; the carve's cost per frame is measured |
| Two dragons exchange fire inside a cloud bank, watched from the ground | The cloud glows from within at each jet, from the same places for every observer; the cost of the light loop and any temporal smearing of the flash are measured |
| A rider flees a hunting dragon into a cloud bank | The dragon's sight test fails inside the cloud and its abandonment timer starts |
| A flyer crosses sub-freezing cloud for several minutes | Ice builds, the flight load rises measurably, and the ice sheds once the flyer is in clear air above freezing |
| Fair weather with a high veil, then a low deck under a high sheet, watched from a valley floor | Heaps throw dark cores with paler fringes, the veil only softens the light, and the deck under the sheet is darker than either alone; the ground stays readable at the darkest; two observers see the same shade |
| A flyer climbs through a low deck into the gap and crosses it | Clear air between a white floor and the high veil, with the high layer's shadow moving over the deck faster than the deck drifts; the march's added cost for the empty gap is measured on the target PC |
| A flyer holds in the gap through sunrise | The deck's top and the high layer's underside turn golden orange, each its own shade, and fade toward white as the sun climbs; terrain lighting stays correct at grazing sun with per-sample transmittance on; whether the clouds light before the valleys below is recorded |
| A storm builds while a flyer is in the gap | Towers rise through the gap first, then the storm fills it, and the flyer's sight test and turbulence change as each tower reaches it |

## 9. Further Reading

- [Dynamic Wind for Nanite Foliage](https://dev.epicgames.com/documentation/unreal-engine/dynamic-wind-for-nanite-foliage-in-unreal-engine)
- [Nanite Foliage](https://dev.epicgames.com/documentation/unreal-engine/nanite-foliage)
- [Unreal Engine 5.9 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes): force-based Dynamic Wind
- [Dynamic Wind plugin roadmap, Unreal Engine forums](https://forums.unrealengine.com/t/dynamicwind-plugin-roadmap-and-possibility-of-per-instance-animation/2838172)
- [Chaos Cloth: Set Wind](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/ClothingSimulation/SetWind)
- [Volumetric Cloud Component](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-cloud-component-in-unreal-engine)
- [Volumetric Cloud Material](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-cloud-material-in-unreal-engine)
- [Volumetric Cloud Component Properties](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-cloud-component-properties-in-unreal-engine): the layer altitudes and shadow settings
- [Directional Lights](https://dev.epicgames.com/documentation/en-us/unreal-engine/directional-lights-in-unreal-engine): cloud shadows on the land
- [Physically Based and Scalable Atmospheres in Unreal Engine, SIGGRAPH 2020](https://blog.selfshadow.com/publications/s2020-shading-course/hillaire/s2020_pbs_hillaire_slides.pdf), multiple scattering and the colour of clouds at sunset
- [Multiple volumetric cloud layers, Unreal Engine forums](https://forums.unrealengine.com/t/multiple-volumetric-cloud-layers/229217), the unverified method for building two layers in one material
- [Volumetric Fog](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-fog-in-unreal-engine)
- [UWindDirectionalSourceComponent API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWindDirectionalSourceComponent)
- [FSceneInterface API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FSceneInterface)
- [Wind Simulation in God of War, GDC 2019](https://gdcvault.com/play/1025972/Wind-Simulation-in-God-of), the precedent for one simulated wind feeding foliage, cloth, and effects
- [Using vorticles to simulate wind in Ghost of Tsushima](https://gamedeveloper.com/design/using-vorticles-to-simulate-wind-in-i-ghost-of-tsushima-i-), the precedent for cheap local wind sources
- [Nubis, Evolved](https://www.guerrilla-games.com/read/nubis-evolved) and [The Real-Time Volumetric Superstorms, GDC](https://gdcvault.com/play/1028023/The-Real-Time-Volumetric-Superstorms), Guerrilla's cloud system and its internal lighting
- [Rotorcraft outwash measurements, NASA](https://ntrs.nasa.gov/api/citations/20160006428/downloads/20160006428.pdf)

## Continue Reading

Continue with the [Wind specification](Wind.md) this guide implements, [Flight (Technical)](<Flight (Technical).md>) for the flight rules that sample the base field, [Fire (Technical)](<Fire (Technical).md>) for the fire, flame, and smoke rules the local wind drives, and [Procedural Animation (Technical)](<Procedural-animation (Technical).md>) for the wing solve that reads the field and advances the stroke phase the pulses follow.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
