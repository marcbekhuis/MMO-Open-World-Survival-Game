# Fire in Unreal Engine 5

A technical design and implementation research guide based on the [Fire specification](Fire.md), covering how the server decides what burns, how dragon fire's two phases are resolved, how fire is put out, how wind drives it, and how it is drawn near and far.

## Research Baseline

This guide follows the same Unreal Engine 5.9 baseline as [Server Architecture (Technical)](<Server-architecture (Technical).md>). Engine facts were checked against Epic's documentation on 7 December 2026 and are linked where first used. The code is an implementation sketch: it shows the shape of the data and the order of the logic, and every API call needs validating against the engine version in use before it becomes production code.

One finding shapes the whole design. The engine's fluid and volume features are not ready to carry fire at this game's scale. Epic's [Niagara Fluids](https://dev.epicgames.com/documentation/en-us/unreal-engine/niagara-fluids-in-unreal-engine) documentation warns that fluid simulations can be heavy, recommends baking them to flipbooks for real-time use, and warns of a possible GPU crash on Windows, and [Heterogeneous Volumes](https://dev.epicgames.com/documentation/en-us/unreal-engine/heterogeneous-volumes-in-unreal-engine) are marked Experimental with advice to use caution when shipping. No shipped game using either at runtime was found. Fire that reaches everything it touches is therefore decided on the server as cheap geometric rules — sweeps, traces, cells, and patches — and drawn on clients with baked simulations, collision-aware particles, and surface flames placed where those rules say fire is. A live fluid simulation is an optional top tier of presentation, never a source of truth.

---

## Table of Contents

1. [Pipeline Overview](#1-pipeline-overview)
2. [Data Model](#2-data-model)
3. [Dragon Fire](#3-dragon-fire)
4. [Burning and Putting Out](#4-burning-and-putting-out)
5. [Wind and Fire](#5-wind-and-fire)
6. [Smoke](#6-smoke)
7. [Drawing Fire](#7-drawing-fire)
8. [Network and Persistence](#8-network-and-persistence)
9. [Design Validation Cases](#9-design-validation-cases)
10. [Further Reading](#10-further-reading)

---

## 1. Pipeline Overview

```
Server (authoritative)                                         Clients (presentation)
----------------------                                         ----------------------
ignition sources ─► UFireSubsystem::Ignite ─┬─► vegetation fire cells (sparse, per region) ─┐
 (spells, torches, breath,                  ├─► burning building pieces (Building guide)     │
  sparks, burning bodies)                   ├─► burning patches (clinging liquid, oil)       ├─► replicated
                                            ├─► burning bodies and held items                │   state
                                            └─► smoke volumes ◄── UWindFieldSubsystem         │
dragon breath ─► jet sweep ─► mist volumes, liquid globs ─► patches, ignitions, burns ───────┘
                                                                     │
UVitalsComponent ◄── FDamageEvent (Burn) ◄──────────────────────────┘
                                                          tiered fire, smoke, light, cloud glow
```

Everything that decides an outcome — what is burning, how long it burns, who is hurt — runs on the server. Clients draw what the replicated state says and add cosmetic detail, such as the exact path of flame along a ceiling, that no rule depends on.

## 2. Data Model

### 2.1 Fuels

Every burnable thing names a fuel. Building materials already carry `bFlammable` and a fire `Resistance` in [Building System (Technical)](<Building-system (Technical).md#6-damage-fire-and-repair>); vegetation, items, and liquids carry a `UFuelDefinition`.

```cpp
UENUM()
enum class EFuelClass : uint8 { Grass, Brush, Crop, LeafLitter, DeadWood, Cloth, Hide, Oil, DragonLiquid };

UCLASS()
class UFuelDefinition : public UPrimaryDataAsset
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere) EFuelClass Class;
    UPROPERTY(EditAnywhere) float IgnitionThreshold = 1.f;    // heat needed to catch, scaled up by wetness
    UPROPERTY(EditAnywhere) float BurnSeconds = 30.f;         // at full intensity, before the fuel is spent
    UPROPERTY(EditAnywhere) float SpreadChance = 0.3f;        // per neighbour per tick, before wind, slope, and dryness
    UPROPERTY(EditAnywhere) float StandingHealthPerS = 4.f;   // health a second on bare skin while standing in it, section 4.1
    UPROPERTY(EditAnywhere) float OnBodyHealthPerS = 4.f;     // ... while it burns on the body
    UPROPERTY(EditAnywhere) bool bClinging = false;           // sticks to what it hits; water only weakens it (section 4)
    UPROPERTY(EditAnywhere) float SoakDosePerM2 = 0.f;        // clinging only: water needed to put out one square metre
};
```

Dryness is a 0-to-1 value per region, derived from the weather state's recent precipitation and the season, and replicated with it. It scales every ignition threshold and spread chance in that region.

### 2.2 Vegetation Fire Cells

Ground fire runs on a coarse grid of 4-metre cells, 250 by 250 per one-kilometre region. The fuel of each cell comes from the land-cover grid baked with the level, the same grid that sets surface roughness for the wind field in [Wind (Technical)](<Wind (Technical).md#21-composition>). Only cells that are burning or scorched hold state, in a sparse map:

```cpp
enum class ECellFire : uint8 { Burning, Scorched };

struct FFireCell
{
    ECellFire State;
    float Intensity;              // 0..1 while burning
    float FuelLeft;               // seconds at full intensity
    int32 RegrowDay;              // scorched until this world day; then the entry is removed
};
```

Each region server ticks its burning cells at 2 Hz. A burning cell spends fuel, damages bodies inside it through [Health and Wounds (Technical)](<Health-and-wounds (Technical).md>) with the `Burn` kind, ignites flammable building pieces whose footprint overlaps it, and tries to spread to its eight neighbours as section 5 describes. Living trees are not fuel. Tree instances inside a burning cell take a scorched visual state from the cell, so they blacken and smoke and are never removed. A cell that has burned out becomes `Scorched` with a regrow day a season ahead, during which it cannot burn again. A cell on a region edge that would ignite a neighbour across the boundary sends an ignition message to the server that owns that region, in the same way as the hit claims of [Server Architecture](Server-architecture.md#6-combat-across-servers).

### 2.3 Burning Patches

Liquid fuel that lands on a surface becomes a burning patch, a small record with a position and an extent rather than a cell, because it can lie on a wall, a roof, or a shield as easily as on the ground.

```cpp
struct FBurningPatch
{
    FVector PositionSI;
    FVector NormalSI;
    float AreaM2;
    const UFuelDefinition* Fuel;   // DragonLiquid, Oil
    float FuelLeft;                // seconds
    float WaterDose = 0.f;         // accumulated, section 4
    FPatchAttachment Attachment;   // none, a building piece, a creature's body region, or an item instance
};
```

A patch on the ground or a building piece ignites the cell or piece beneath it; a patch attached to a body or an item moves with it. Liquid on a slope runs: a patch whose surface is steeper than a reference of 15 degrees spawns a smaller patch a few metres downhill every second, until it reaches flatter ground or its fuel is spent, so dragon fire collects in ditches and gullies. This running is exempt from the sight rule of section 3.3 and carries the liquid where the dragon cannot see.

### 2.4 Exposed Flames

Torches, candles, lanterns, cooking fires, campfires, and braziers are exposed flames: placed objects or held items with a lit state and an extinguish threshold for wind, used in section 5.

## 3. Dragon Fire

### 3.1 The Jet

A dragon's breath is a creature ability owned by the creature's AI and combat, as [Flight (Technical)](<Flight (Technical).md#12-air-conflict-hooks>) records, with its tell, duration, reach, and recovery set in the bestiary entry. When the jet begins, the server writes a jet record onto the creature, replicated to every relevant client: start time, species fire profile, and the head's aim, sent at the creature's movement rate while the jet pours. Clients draw the whole jet from that record.

```cpp
USTRUCT()
struct FFireProfile
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere) float ReachM = 45.f;            // the liquid's full reach
    UPROPERTY(EditAnywhere) float MistReachFraction = 0.6f; // the mist billow fills the first part of the jet
    UPROPERTY(EditAnywhere) float MistConeDeg = 18.f;
    UPROPERTY(EditAnywhere) float MistLifeS = 2.5f;
    UPROPERTY(EditAnywhere) float LiquidSpeedMs = 30.f;
    UPROPERTY(EditAnywhere) float GlobsPerSecond = 12.f;
    UPROPERTY(EditAnywhere) float CurlM = 1.5f;             // drawing only: how far clients draw flame past an edge it strikes
    UPROPERTY(EditAnywhere) float MistHealthPerS = 20.f;    // bare skin in the mist, section 4.1
    UPROPERTY(EditAnywhere) FVector MouthOnGroundCm;        // measured mouth point in body space, standing
    UPROPERTY(EditAnywhere) FVector MouthInFlightCm;        // ... and flying
    UPROPERTY(EditAnywhere) const UFuelDefinition* Liquid;  // DragonLiquid
};
```

A dedicated server animates no skeleton, so it cannot ask where the head is. Each species carries a mouth point, the average place of the mouth over its fire-breathing animations, measured once on the ground and once in flight. That point is the one that counts: the server throws the fire from it and judges harm from it, while clients draw the flame from the mouth they see. So that the two agree, clients turn the neck and head onto the server's aim over whatever animation plays while the jet pours, and breath animations are authored to keep the mouth within about a metre of the point. An animation that strays further shows its error at the edge of cover: in tests with the head held on the aim, a ground breath animation still carried the mouth up to 2,1 metres from the point on a [Royal Dragon](Creatures/Royal-dragon.md) and 5,3 metres on a [Highland Dragon](Creatures/Highland-dragon.md).

One set of values serves every height. The mist keeps the dragon's own velocity and flies on past whoever stands below a pass, so the harm of a pass comes almost wholly from the liquid that lands on them, and a low pass is far deadlier than a high one. In tests a Royal Dragon passing at 40 metres a second cost an unarmoured person in its line 56 to 58 health from 6 metres up and 4 from 10 metres. This is intended, as a rule a player can read from the ground.

### 3.2 The Mist

Every server tick of the jet sweeps a cone from the mouth point along the aim, out to `ReachM × MistReachFraction`, with a capsule sweep against the world. Where the sweep is unobstructed it leaves mist volumes: spheres that live for `MistLifeS`, are advected by `SampleWithSources` from [Wind (Technical)](<Wind (Technical).md#22-who-samples-what>), and ignite and burn whatever overlaps them while they last, provided a straight line runs to it from the mouth point as it stood when that volume left it. Each volume keeps that point and traces from it, so nothing behind a wall is harmed or set alight, and nothing beside the dragon or beneath it either, unless the wind carries the mist back there in the mouth's sight. The server has no curl: flame rolling along a ceiling or licking over a wall top is drawn by clients alone (section 7.2).

### 3.3 The Liquid

The same jet throws `GlobsPerSecond` server globs, each a point projectile launched from the mouth point at `LiquidSpeedMs` along the aim plus the dragon's own velocity, falling under gravity and drifting with the wind sample, and traced each tick. A glob that strikes the world creates or grows a burning patch at the hit point, with a splash of smaller patches within a metre or two on the struck face. A glob that strikes a character or creature creates a patch attached to the body region it hit, using the region resolution of [Health and Wounds (Technical)](<Health-and-wounds (Technical).md>); one that strikes a held shield or worn cloak attaches to that item instead. A glob that lands in water is spent at once.

A glob falls on an arc and would otherwise drop behind the very wall that stopped the mist, so each remembers the mouth point it left from. One that lands where that point cannot see is spent without a patch, and a puddle and its splashes spread only over surfaces the point can see, stopping at the edge of a wall's shelter. Only liquid running downhill (section 2.3) goes beyond it.

The liquid needs no grass to hold a line. Where a [Highland Dragon](Creatures/Highland-dragon.md) lays flame across snow, rock, or wet grass that will not burn, the puddles alone are the barrier: in a test one pass left about 400 metres of them with no gap wider than 6 metres, burning for about 30 seconds.

## 4. Burning and Putting Out

### 4.1 Bodies and Items

A burning body takes at most one `Burn` damage event a second, at the rate and on the region of the hottest fire touching it; other fires add nothing. The rates are health a second on bare skin, against a healthy person's 100:

| Fire | Health a second |
|---|---|
| Dragon mist | 20 |
| Standing in a puddle of dragon liquid | 8 |
| Dragon liquid clinging to the body | 5 |
| Ordinary flames | 4 |

Harm by the second means no fire kills in its first moment. A single splash left to burn costs about 40 health, which is intended, since soaking and smothering are the answer. Worn armour takes a share, a value of each material still to be tuned: in tests leather let through about five sixths of what bare skin took in the same jet, and plate about two fifths. The burn wound grows with what one bout of fire has cost, under the rule for harm that comes by the second in [Health and Wounds (Technical)](<Health-and-wounds (Technical).md#41-harm-by-the-second>). Ordinary flames on a body go out by themselves after a few seconds, or at once when the character rolls on the ground, a movement action that drops them prone and costs stamina. A clinging patch on a body ignores rolling on grass or rock and goes out under the water and smothering rules below. A burning item loses durability every second through the rules of [Crafting](Crafting.md); dropping or unequipping it takes the patch off the body with it, and an item whose durability reaches zero is destroyed.

### 4.2 Water and Smothering

Water arrives as a dose. Ordinary fire, in a cell, a piece, a body, or an exposed flame, goes out when any dose reaches it, as rain already does under [Building System (Technical)](<Building-system (Technical).md#62-fire>). A clinging patch accumulates the dose instead:

```cpp
void FireRules::ApplyWater(FBurningPatch& P, float DoseLitres)
{
    P.WaterDose += DoseLitres;
    const float Soak = P.Fuel->SoakDosePerM2 * P.AreaM2;
    if (P.WaterDose >= Soak) { Extinguish(P); return; }
    P.FuelLeft *= 1.f - 0.5f * (P.WaterDose / Soak);   // a partial dose shortens the burn
}
```

Rain adds a dose every second to every uncovered patch, found with the roof query the building guide uses for shelter. A character whose movement state is wading at waist depth or swimming soaks every patch on their body at once. A full bucket carries enough water for a reference of one square metre, so it puts out a small patch and only weakens a large one. A water spell delivers the dose its spell file gives it, which for a quick spell is a splash.

Smothering puts a clinging patch out regardless of its dose. A character rolling on sand, loose earth, or snow smothers the patches on their body. A handful of sand, earth, or snow thrown on a patch, or a cloak or hide held down on it for two seconds, smothers a patch of up to a reference of one square metre, and the cloak or hide takes fire damage while it does.

## 5. Wind and Fire

Fire reads `SampleWithSources`, so the air a flyer throws down counts exactly as weather does.

**Spread.** Each burning cell's chance to ignite a neighbour is its fuel's `SpreadChance`, scaled by the region's dryness, by a slope factor that doubles uphill spread on a reference slope of 30 degrees and halves it downhill, and by a wind factor that grows with the component of the wind toward that neighbour and shrinks against it. Above a wind speed of a reference 8 m/s, a burning grass or brush cell also throws a spark: with a small chance per tick it ignites a cell up to 20 metres directly downwind, which is how a front jumps a narrow road.

**Fanning.** A burning cell, piece, or patch whose local wind exceeds 4 m/s burns at higher intensity and spends fuel faster, and its spread chance rises further. This is the rule that makes a dragon landing beside a burning hall a disaster.

**Mist.** Mist volumes are advected by the full wind, so a gust, a crosswind, or another flyer's downwash moves them, and they can drift back over the dragon and its rider.

**Exposed flames.** An exposed flame goes out when the local wind exceeds its threshold. Reference values:

| Flame | Goes out above |
|---|---|
| Candle, unshuttered lantern | 3 m/s |
| Torch | 12 m/s |
| Cooking fire | 14 m/s |
| Campfire, brazier | 16 m/s |

Ordinary weather rarely reaches these near the ground, where the wind is weakest; a storm gale or the standing launch of a great flyer does.

## 6. Smoke

Burning cells, pieces, and patches feed smoke volumes: a few large, soft spheres per cluster of fire rather than one per cell, each with a density from the fire beneath it. They are advected by the wind and rise, and they disperse once the local wind exceeds a reference of 6 m/s, which a dragon's downwash does and a breeze does not. A smoke volume blocks [AI Perception](https://dev.epicgames.com/documentation/unreal-engine/ai-perception-in-unreal-engine) sight through the same optical-depth march used for cloud in [Wind (Technical)](<Wind (Technical).md#63-cloud-in-play>). Clients draw smoke from the same volumes, so what blocks a creature's sight is what blocks a player's. The great columns over a large fire, visible across a valley, are drawn by clients from the fire's size and the wind aloft and have no rule of their own.

## 7. Drawing Fire

### 7.1 The Tiers

Fire is drawn in three tiers chosen by distance and by each client's frame budget, with a cap on how many fires may use the highest tier at once.

**Near.** Within about 60 metres, flames are particle systems built from flipbooks baked from offline simulations — produced in a fluid tool such as [EmberGen](https://jangafx.com/software/embergen) or Houdini — so the motion is a real fluid's without a live simulation. Particles collide with the scene through the depth buffer, the low-cost, low-accuracy option Epic describes in [Niagara's collision documentation](https://dev.epicgames.com/documentation/unreal-engine/gpu-raytracing-collisions-in-niagara-for-unreal-engine); ray-traced particle collision is Experimental, needs DirectX 12 and hardware ray tracing, and runs a frame behind, so it is used only where available and the depth buffer is the baseline. Burning patches and cells draw surface flames: decals with flow-mapped flame and char that lie on the surface's own shape, so fire on a wall follows the wall. A burning body takes a fire overlay material on its own mesh, so flame wraps the limb that is burning.

**Middle.** Out to the fire's relevance distance, flames are fewer, larger flipbook sprites with no collision, still placed from the replicated cells and patches, and surface flames become a cheaper emissive char decal.

**Far.** Beyond that, a fire is its smoke column and its glow: a light on the terrain and the column drawn from the wind.

### 7.2 The Dragon's Jet

Each client builds the jet from the replicated jet record. The mist is a dense stream of large flipbook sprites, emitted along the aim, expanding into the cone, and pushed by the wind volume of [Wind (Technical)](<Wind (Technical).md#51-the-wind-volume>), so it billows and drifts as the server's volumes do. The liquid is a ribbon for the stream and droplet particles for its edges, colliding with the depth buffer, with a splash system at each impact. Where the stream meets a surface, the client runs its own cosmetic traces along the surface and over its edge, up to `CurlM`, and spawns rolling sheet-flame flipbooks along them, which is what the player sees as fire pouring along a ceiling and spilling out of a window. Those traces affect nothing and harm nobody; the patches that appear where the fire stays are the server's.

The jet carries a shadow-casting light while it pours, under the light budget of [Art Direction (Technical)](<Art-direction (Technical).md#2-light-from-fire-and-magic>). On clients with the highest scalability setting, a single pooled [Niagara Fluids](https://dev.epicgames.com/documentation/en-us/unreal-engine/niagara-fluids-in-unreal-engine) gas simulation may run for the duration of one jet within about 30 metres of the camera, adding the roll of real fluid where the jet meets a wall. It is optional polish, off by default, behind the GPU crash warning Epic gives for the plugin, and no rule or other tier depends on it.

### 7.3 Plumes, Ash, Embers, and Haze

The great effects of a large fire are drawn by every client from the replicated fire state and the wind aloft, with no rule of their own. A cluster of burning cells above a reference size feeds a plume: the column itself, and downwind of it a haze region whose strength falls off with distance, which lowers and reddens the direct sunlight and thickens the height fog for a client inside it, and spawns falling ash. Embers are Niagara particles emitted from burning cells, patches, and the jet, lifted by a buoyancy term and carried by the wind volume. Heat haze is a refraction pass over the near tier of every fire and over the jet, and over sun-hot ground the same pass is driven by the thermal layer of the wind field, so the desert shimmers where the thermals rise. A liquid glob spent in water spawns a burst of steam at its impact point. Overlapping smoke, flame, and ash are the classic case of translucent sorting errors. The [5.9 Preview release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-preview-release-notes) introduce Adaptive Voxel-Based Order Independent Transparency, which blends overlapping translucency correctly regardless of draw order and requires translucent materials to output only their own colour. Fire and smoke materials are authored to that rule from the start, so the feature can be adopted when it ships.

### 7.4 Light in Cloud

A jet poured inside cloud, and every large fire spell, adds an entry to the cloud light array of [Wind (Technical)](<Wind (Technical).md#65-light-inside-cloud>), so the cloud glows from within where the fire is.

## 8. Network and Persistence

The replicated state is small. Each region replicates its burning and scorched cells as a sparse delta list, its patches, and its smoke volumes; a creature replicates its jet record while it breathes; and a body or item replicates a burning flag with the region or slot that burns. Mist volumes and globs are not replicated at all: clients draw the jet from its record, and only the patches and ignitions it causes are state.

Scorched cells are persisted with the region, each with its regrow day, so a burned hillside is still black after a restart and greens on schedule. Burning cells, patches, and smoke are transient: when a region server restarts during a fire, the fire is gone and the cells it had already burned stay scorched. Building fire persists under the building guide's own rules.

## 9. Design Validation Cases

Prototyping should demonstrate each of the following before the system is considered sound:

| Scenario | Expected outcome |
|---|---|
| A line of fire laid across dry grass in late summer, then the same line after rain, both with a steady wind | The dry line becomes a front running downwind and uphill, jumping a road on sparks; the wet line creeps and dies |
| A forest floor fire through a stand of trees | The trees blacken and stay standing; the cells are scorched, cannot burn again, and green after their regrow day, also across a server restart |
| A Royal Dragon pours its jet into a timber hall's open doorway | Flame is drawn filling the room and rolling out of the windows; what the mouth point sees through the door is burned and takes liquid patches that keep burning after the jet ends; a body round a corner inside is unharmed until the fire that caught spreads to it |
| The same jet against a player pressed tight behind a stone wall, one 2 metres to the side of the jet's line behind a wall 3 metres wide, and one at the lip of an overhang | The first two take no damage while flame curls over the wall top and no puddle reaches past the wall's end; the third burns |
| A person with bare skin stands in mist and a puddle at once, then steps out with liquid clinging | 20 health a second, then 5; the rates never add; the burn wound grows with the bout's total |
| Liquid fire lands on a warrior's shield and on a second warrior's cloak | The shield is dropped and the fire goes with it; the cloak is torn off; a third who keeps a burning shield takes burns until wading into a river |
| A clinging patch hit with a splash, a full bucket, and a handful of sand | The splash shortens its burn; the bucket puts out a small patch and only weakens a large one; the sand smothers it |
| A dragon lands beside a burning building with torches nearby | The torches go out, the fire flares and spreads faster; its mist drifts with the downwash |
| A smoke screen and a dragon's low pass | AI sight through the smoke is blocked until the downwash disperses it |
| Two dragons fight with fire inside a cloud bank | The cloud glows from within at each jet, as [Wind (Technical)](<Wind (Technical).md#8-design-validation-cases>) also tests |
| Thirty players watch a jet from 20 metres on a mid-range PC | The near tier holds the frame budget with its cap; the optional fluid tier stays off |

## 10. Further Reading

- [Niagara Fluids](https://dev.epicgames.com/documentation/en-us/unreal-engine/niagara-fluids-in-unreal-engine)
- [Heterogeneous Volumes](https://dev.epicgames.com/documentation/en-us/unreal-engine/heterogeneous-volumes-in-unreal-engine)
- [GPU Raytracing Collisions in Niagara](https://dev.epicgames.com/documentation/unreal-engine/gpu-raytracing-collisions-in-niagara-for-unreal-engine)
- [AI Perception](https://dev.epicgames.com/documentation/unreal-engine/ai-perception-in-unreal-engine)
- [How Far Cry 2's fire fuels and spreads, Game Developer](https://gamedeveloper.com/game-platforms/interview-how-i-far-cry-2-i-s-fire-fuels-spreads), the precedent for simplified, wind- and slope-driven spread with a cap
- [Real-time fluid simulation fire VFX: the Ignitement breakdown, Unity](https://unity.com/blog/real-time-fluid-simulation-fire-vfx-ignitement-breakdown), a camera-following 2D fluid simulation and why 3D at scale is out of reach
- [EmberGen](https://jangafx.com/software/embergen), a real-time fluid tool that exports flipbooks and VDB volumes

## Continue Reading

Continue with the [Fire specification](Fire.md) this guide implements, [Wind (Technical)](<Wind (Technical).md>) for the air that drives fire and the cloud glow, [Building System (Technical)](<Building-system (Technical).md#6-damage-fire-and-repair>) for how pieces burn, and [Health and Wounds (Technical)](<Health-and-wounds (Technical).md>) for the burns fire leaves on a body.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
