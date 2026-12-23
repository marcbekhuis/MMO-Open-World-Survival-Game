# Procedural Animation in Unreal Engine 5

A technical design and implementation research guide based on the [Procedural Animation specification](Procedural-animation.md).

## Research Baseline

This guide follows the same Unreal Engine 5.9 baseline as [Server Architecture (Technical)](<Server-architecture (Technical).md>) and [Movement (Technical)](<Movement (Technical).md>). Engine facts were checked on 2 December 2026 against the 5.8 engine headers and plugin descriptors and against Epic's documentation; the statuses of section 9 and the tick and level-of-detail facts of sections 6 and 8 were rechecked on 11 December 2026 against the 5.9.0 headers and plugin descriptors, and [section 9](#9-engine-features-and-their-status) lists each feature with the status the engine itself declares. The code is an implementation sketch: it shows the shape of the data and the order of the logic, and every call needs validating against the engine version in use before it becomes production code.

The migration boundary is the one the other guides set. What a pose needs to know, the ground under each support, the alignment of the body, and the flight values that shape a wing, is plain data computed by pure functions. Unreal is the integration layer that traces the world, runs the solvers, and skins the mesh. That matters more here than elsewhere, because two of the engine features best suited to this work are not production-ready in 5.9, and the rules must survive replacing them.

Procedural animation is presentation. It reads the movement state of [Movement (Technical)](<Movement (Technical).md>), the flight state of [Flight (Technical)](<Flight (Technical).md>), and the wind field of [Wind (Technical)](<Wind (Technical).md>), and it never writes to any of them. No rule in any other guide depends on a solved bone. The single value another guide reads from this one is the tilt of a four-legged body on a slope, which the server computes so that hit volumes lie where the body is drawn ([section 6](#6-servers-and-hit-volumes)).

---

## Table of Contents

1. [Pipeline Overview](#1-pipeline-overview)
2. [Data Model](#2-data-model)
3. [The Ground Solve](#3-the-ground-solve)
4. [The Flight Solve](#4-the-flight-solve)
5. [Hands, Reins, Heads, and Blows](#5-hands-reins-heads-and-blows)
6. [Servers and Hit Volumes](#6-servers-and-hit-volumes)
7. [First-Person Presentation](#7-first-person-presentation)
8. [Cost and Level of Detail](#8-cost-and-level-of-detail)
9. [Engine Features and Their Status](#9-engine-features-and-their-status)
10. [Open Implementation Questions](#10-open-implementation-questions)
11. [Design Validation Cases](#11-design-validation-cases)
12. [Further Reading](#12-further-reading)

---

## 1. Pipeline Overview

Every rendered body runs the same four stages on the client that draws it. The authored pose comes first, then the alignment of the whole body, then the limb solve, then secondary motion.

```text
 Replicated state (already sent)              Local, per client
 -------------------------------              -----------------
 actor transform, velocity ─────────┐
 FLocomotionView (movement guide) ──┤         ground traces (support points)
 flight sub-mode and attitude ──────┼──► FPoseInputs ◄── UWindFieldSubsystem sample
 behaviour state, action (taming) ──┘              │
                                                   ▼
   1. Authored pose      gait clips or Motion Matching, attack and tell clips,
                         wing stroke sampled by phase (section 4.2)
   2. Body alignment     pitch, roll, and height of the body from its support
                         class (section 3.2); spine curve along the path aloft (section 4.4)
   3. Limb solve         feet, wrists, hands, wingtips to their targets:
                         Foot Placement, Leg IK, or Control Rig with Full Body IK
   4. Secondary motion   tail, membrane, and ear lag; gust response
                                                   │
                                                   ▼
                         skinned mesh, seat socket, first-person camera anchor
```

The inputs are state the movement and flight guides already replicate, a flyer's sub-mode and attitude among them, so this guide adds nothing to the replicated payload. Two clients compute the pose separately and do not produce identical bones; they produce the same stance from the same inputs, which is what the specification asks for.

## 2. Data Model

Each species and each playable body carries a `UBodyAlignmentProfile` beside its `ULocomotionProfile`. It names the support class, lists the supports, and holds the fractions by which the body follows the ground. Values are authored in SI units and converted at the boundary, as in the flight guide.

```cpp
UENUM()
enum class ESupportClass : uint8
{
    Upright,        // two legs: spine stays vertical, hips follow the lower foot
    Beam,           // four legs, or hind legs and wing wrists: spine pitches between girdles
    Platform,       // six or eight legs: body parallel to the surface, procedural stepping
    Chain,          // no legs: segments follow the path along the surface
    None            // swimmers and bodies carried only by flight
};

USTRUCT()
struct FSupportPoint
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere) FName EndBone;             // foot, hoof, or wrist claw
    UPROPERTY(EditAnywhere) int32 NumBonesInLimb = 2;
    UPROPERTY(EditAnywhere) uint8 Girdle = 0;          // 0 fore, 1 hind; platforms use a step group
    UPROPERTY(EditAnywhere) float ReachUpM = 0.30f;    // ground this far above the authored step is found
    UPROPERTY(EditAnywhere) float ReachDownM = 0.40f;  // ground further below is left alone; the foot hangs
};

UCLASS()
class UBodyAlignmentProfile : public UPrimaryDataAsset
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere) ESupportClass SupportClass = ESupportClass::Upright;
    UPROPERTY(EditAnywhere) TArray<FSupportPoint> Supports;
    UPROPERTY(EditAnywhere) float PitchFollow = 0.f;        // 0 keeps level, 1 lies along the slope
    UPROPERTY(EditAnywhere) float RollFollow = 0.f;
    UPROPERTY(EditAnywhere) float LeanIntoClimbDeg = 4.f;   // Upright only, at the walkable limit
    UPROPERTY(EditAnywhere) float HeadLevelling = 1.f;      // how far the neck undoes the body's tilt
    UPROPERTY(EditAnywhere) float AlignHalfLifeS = 0.12f;   // smoothing of the body's tilt
    UPROPERTY(EditAnywhere) float BodyLengthM = 1.2f;       // shoulder to hip, or nose to tail for a Chain
};

struct FBodyAlignment
{
    FQuat  Tilt = FQuat::Identity;   // body space relative to the actor's upright
    float  HeightOffsetM = 0.f;      // hips or body lowered toward the lowest support
};
```

Starting values for the follow fractions come straight from the specification's table.

| Support class | `PitchFollow` | `RollFollow` | `HeadLevelling` | Notes |
|---|---|---|---|---|
| Upright | 0 | 0 | 1 | The trunk leans `LeanIntoClimbDeg` at the 40-degree walkable limit, scaled linearly below it |
| Beam | 1,0 | 0,35 | 1 | Fore and hind girdles take their own heights; legs take the rest of a side slope |
| Platform | 1,0 | 1,0 | 0 | The actor itself is turned to the surface by movement (section 3.4) |
| Chain | per segment | per segment | 0 | Each segment takes the surface under it |

## 3. The Ground Solve

### 3.1 Traces

Each support traces the world once per evaluated frame with a sphere the size of the foot, on a dedicated collision channel that includes landscape, static meshes, building pieces, and walkable creatures and excludes characters. The trace starts `ReachUpM` above the authored foot position and ends `ReachDownM` below it, and returns a height and a surface normal. A support whose trace finds nothing reports no ground, and its limb keeps the authored pose. Traces are the main cost of the system, and [section 8](#8-cost-and-level-of-detail) bounds them.

### 3.2 Body Alignment

Alignment is a pure function from the support hits to an `FBodyAlignment`, evaluated before any limb is solved.

```cpp
// Engine-independent. Hits are in the actor's upright frame, metres.
FBodyAlignment SolveBodyAlignment(const UBodyAlignmentProfile& P, TConstArrayView<FSupportHit> Hits,
                                  float SlopeDeg, float WalkableLimitDeg)
{
    FBodyAlignment Out;
    switch (P.SupportClass)
    {
    case ESupportClass::Upright:
        // The spine stays vertical; the hips drop until the higher foot can still reach.
        Out.HeightOffsetM = LowestHit(Hits) - HighestReachSlack(Hits);
        Out.Tilt = PitchTowardSlope(P.LeanIntoClimbDeg * FMath::Clamp(SlopeDeg / WalkableLimitDeg, -1.f, 1.f));
        break;

    case ESupportClass::Beam:
    {
        // Mean height of each girdle gives the pitch of the back; left against right gives the roll.
        const float Fore = MeanHeight(Hits, /*Girdle*/ 0), Hind = MeanHeight(Hits, 1);
        const float Pitch = FMath::Atan2(Fore - Hind, P.BodyLengthM) * P.PitchFollow;
        const float Roll  = SideSlope(Hits) * P.RollFollow;
        Out.Tilt = FQuat(FRotator(FMath::RadiansToDegrees(Pitch), 0.f, FMath::RadiansToDegrees(Roll)));
        Out.HeightOffsetM = FMath::Min(Fore, Hind) * 0.5f;
        break;
    }
    case ESupportClass::Platform:
        // Least-squares plane through every planted foot; the body lies parallel to it.
        Out.Tilt = FQuat::FindBetweenNormals(FVector::UpVector, FitPlaneNormal(Hits));
        Out.HeightOffsetM = PlaneHeightAtBody(Hits);
        break;

    default: break;   // Chain is solved per segment (section 3.5); None has no ground.
    }
    return Out;
}
```

The result is smoothed with a critically damped spring of half-life `AlignHalfLifeS`, so a single stone does not jolt a body, and the neck chain rotates against the tilt by `HeadLevelling` to hold the gaze. On a mount the seat socket rides the aligned back, so the rider's body and view tilt with the saddle; the comfort filter the riding guide applies to the seat's transform softens that tilt without changing it for anyone else.

### 3.3 Feet

Bodies whose gait is authored, the Upright and Beam classes, keep their clips and have the feet corrected. The engine's [Foot Placement](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimationWarpingRuntime/FAnimNode_FootPlacement) node, `FAnimNode_FootPlacement` in the Animation Warping plugin, does this for any number of legs: it takes an array of leg definitions with a limb bone count each, pelvis settings, and plant settings whose lock type keeps a planted foot from sliding. In the 5.8 header the node's struct is marked Experimental although the plugin is not, so it is the first choice with a fallback: the long-standing `FAnimNode_LegIK` driven by this guide's own traces and a foot lock kept in the animation instance. Either way the foot is rotated to the hit normal, and a stride whose target lies beyond the limb's length is shortened by pulling the target toward the hip.

A wyvern-bodied creature on the ground is a Beam whose fore supports are its wing wrists. The wrist claw is the end bone, and the folded wing above it is posed by the clip, so the solver needs only to treat the wing's arm bones as a limb. Limbs with more than two bones, such as a digitigrade hind leg or a wing arm, are solved in a [Control Rig](https://dev.epicgames.com/documentation/unreal-engine/control-rig-in-unreal-engine) with the [Full Body IK](https://dev.epicgames.com/documentation/unreal-engine/control-rig-full-body-ik-in-unreal-engine) solver, `FRigUnit_PBIK`, which accepts any hierarchy with one effector per support.

A limp is an input, not a clip. The wound state of [Health and Wounds (Technical)](<Health-and-wounds (Technical).md>) reaches the pose as a per-limb weight between 0 and 1 that shortens that support's stance phase and shifts the hips away from it.

### 3.4 Platforms: Stepping on Any Surface

A body on six or eight legs has no authored walk laid over the ground. Each foot holds its foothold until the body has moved more than a step length past it, then swings to a new one traced ahead along the body's velocity, and the feet are grouped so that alternate sets step in turn. The engine's Locomotor rig unit, `FRigUnit_Locomotor`, implements this stepping model for a list of feet and foot sets, with sphere-cast ground collision, foot pitch and roll to the slope, and a pelvis that pitches and rolls with the ground by a signed fraction, negative for bipeds and positive for quadrupeds. It sits under the engine's experimental plugins in 5.8 and is flagged both Beta and Experimental, so the stepping rule above is specified here independently and the Locomotor is one implementation of it. Its output foot transforms drive Full Body IK either way.

Walking a wall or a cave roof is a movement question before it is an animation one. The Character Movement Component accepts a per-character gravity direction through `SetGravityDirection`, so a platform body's movement turns its own floor toward the surface it holds and the animation layer aligns the body to the plane of its feet exactly as on flat ground. When a clinging body may leave the floor for a wall, which surfaces its claws hold, and how it loses its grip are movement rules, set out under clinging in [Movement (Technical)](<Movement (Technical).md#61-movement-modes>).

### 3.5 Chains and Grasping Limbs

A limbless body keeps a short history of the path its head has taken along the surface, and each segment is placed on that path at its own distance behind the head and rotated to the surface normal there, which is what makes a [Sandworm](Creatures/Sandworm.md)'s plates follow one another over a dune. The engine's Spline IK node, `FAnimNode_SplineIK`, bends a bone chain along a curve and suits both this and the long spine of a flyer in [section 4.4](#44-the-body-along-the-curve). A [Slime](Creatures/Slime.md) has no skeleton worth solving; it conforms through its material and mesh deformation, outside this guide. Grasping limbs, a [Kraken](Creatures/Kraken.md)'s arm on a rail or a [Four-Armed Monkey](Creatures/Four-armed-monkey.md)'s hand on a branch, are chains or limbs whose effector target is a traced contact point instead of the ground.

## 4. The Flight Solve

### 4.1 Inputs

A flyer's pose is a function of values the flight rules already produce. On the owning client they are read from the predicted `FFlightState`; on every other client they are rebuilt from what replicates.

```cpp
struct FFlightPoseInputs
{
    EFlightSubMode SubMode;      // replicated by the flight guide
    FQuat Attitude;              // heading, pitch, and bank from the flight step; replicated, never derived here
    float WingFold;              // -1 cupped, 0 spread, 1 folded; replicated by the flight guide
    float AirspeedMS;            // |velocity - wind sample|
    float ClimbRateMS;
    float TurnRateRadS;          // from the change of velocity heading
    float LoadFactor;            // from the curvature of the velocity, or FFlightState on the owner
    float EffortFraction;        // 0..1 share of the species' peak power this step demands
    uint8 StaminaBand;           // 0 empty .. 3 full, from FLocomotionView
    FWindSample WindBody;        // UWindFieldSubsystem at the body
    FWindSample WindLeftTip;     // and at each wingtip, half a wingspan out
    FWindSample WindRightTip;
};
```

The attitude is rule state, not pose. The flight rules produce the body's rotation in every step, as the `Step.Rotation` of [Flight (Technical)](<Flight (Technical).md#31-sub-modes-and-transitions>), because bank and pitch decide lift and turn, and it reaches onlookers with the body. It is carried as a quaternion end to end, since a vertical dive passes through the angles where pitch and roll as separate numbers are singular. Velocity replicates with the actor, and the wind field is deterministic from replicated weather state and cooked terrain, as the flight guide establishes, so an onlooker's client derives airspeed, turn rate, load factor, and the wind at each wingtip locally. `EffortFraction` follows from the energy model's table: it is highest in a climb, steady in level flight, and zero in a glide of any steepness.

### 4.2 Wingbeats

The wing stroke is authored once per species as a clip of a single downstroke and upstroke, and it is sampled by a phase the solve advances, never played against the clock. This is the approach [Melee Combat (Technical)](<Melee-combat (Technical).md>) takes to a weapon swing, with `FAnimNode_SequenceEvaluator` evaluating the clip at an explicit time. The phase rate and the stroke depth both rise with `EffortFraction` between a species' cruise and peak values, so a climb is flown with deep, fast strokes and a cruise with shallow ones. A headwind changes neither, because the airspeed is unchanged, which reproduces the specification's flyer beating as fast as ever over ground that crawls. As `StaminaBand` falls, noise is added to the phase rate and a sag is added to the body's height at the top of each upstroke; the sag is a pose offset of a few tenths of a metre on a large flyer and does not touch the flight path.

### 4.3 Wing Shape

Between strokes, and through the whole of a glide, a dive, or the curve at its bottom, the wing is shaped by four scalars: sweep (0 spread, 1 folded), dihedral (the upward flex of the wing under load), tip washout, and camber. Sweep follows the `WingFold` of the flight rules directly, so every descent from a flat glide to a plunge is one continuous pose. Below zero the fold becomes camber: the wings rise and cup against the air, the legs come down, and the tail spreads, which is the shape of a steep landing approach. Dihedral is proportional to `LoadFactor`; above the species' `ComfortLoadFactor` the excess bends the tips further and feeds an oscillation into the membrane's secondary motion, so the over-sharp pull-out the flight rules grade as costly is the one that visibly shudders. The scalars place wrist and wingtip effectors that Full Body IK solves against the wing's arm and finger bones.

### 4.4 The Body Along the Curve

The body bends along its flight path. The path's curvature is `TurnRateRadS / AirspeedMS`, and a body of length `L` flying an arc of that curvature subtends an angle of curvature times `L`. The spine and tail chain is bent through that angle, clamped to the species' flexibility, with the head end leading the turn by a fraction of a second and the tail lagging it. Bank, pitch, and heading are not solved here. They are the `Attitude` of section 4.1, which the flight rules own, and the pose applies it to the body as it stands; a bank derived on the client from the turn rate would disagree with the rules whenever a flyer slips, crabs, or rolls further than a level turn needs. The solve adds only what lies within the body: the curve of the spine along the arc, the head leading it, and a counter-rotation of the neck that holds the head closer to level than the banked chest. Through a dive and a pull-out the chain bends in the vertical plane by the same curvature rule, with the load factor giving the curvature. In a crosswind the flight rules already crab the heading into the wind, so the body's angle to its track needs nothing from this guide.

### 4.5 Wind

A gust is a difference in the air across the body. The solve samples the wind at each wingtip and compares the vertical components: the wing in stronger lift takes more dihedral, the body rolls a few degrees away from it, and a corrective half-stroke is queued on that side. The sample's `Turbulence` scales a continuous low-amplitude noise on the wingtips and tail, so broken air near cliffs keeps them working and smooth air aloft leaves them still. A positive `Vertical` at the body, a thermal or ridge lift, spreads the wings to zero sweep and raises dihedral. All three use the game's own wind field. The engine's Dynamic Wind plugin in 5.8 describes itself as extremely experimental support for Nanite foliage and is not a source of wind for creatures.

### 4.6 Launch, Landing, and Secondary Motion

A run-up launch and a landing roll-out happen in walking mode, as the flight guide decides, so the ground solve is already running and the flight solve blends in with the weight the wings carry: the fraction of the body's weight borne by lift lightens the support weights until the feet stop reaching. In a hover, and in the last metres of a `Settle`, the body stands about 30 degrees nose-up when it is slow and turns more slowly than in flight, so that it reads as an animal braking and not as one floating. In `Settle` the hind supports trace toward the chosen landing surface and their effectors are driven to the hits before touchdown, which is what makes a flyer reach for a ledge or a wall top.

Tail, membrane, and ear lag are simulated after the solve. The production-ready route is the animation graph's [Rigid Body](https://dev.epicgames.com/documentation/unreal-engine/animation-blueprint-rigid-body-in-unreal-engine) node on the creature's physics asset, with the wind sample applied as an external force. Control Rig Physics is Beta in 5.9 and Control Rig Dynamics, a lighter particle solver for cosmetic motion, is Experimental; both are candidates once they settle, and neither is assumed.

The [Flying Leviathan](Creatures/Flying-leviathan.md) uses the same body curve and none of the wing-load terms. Its fluke stroke is phase-sampled from the surge and drift sub-modes, its pectoral fins are aimed by the turn rate, and its mana reserve reaches the pose only through the crystal glow, which is a material parameter.

## 5. Hands, Reins, Heads, and Blows

Hands use the same limb solve with authored targets. A mantle or climb drives the hands to the measured edge, as the movement guide's traversal section already specifies with IK or [Motion Warping](https://dev.epicgames.com/documentation/unreal-engine/motion-warping-in-unreal-engine). A two-handed weapon carries a socket for the off hand, and the off hand is solved to it after the swing's pose is sampled. A rider's hands are solved to rein sockets on the mount's bridle and the feet to stirrup sockets on the saddle, in the rider's own animation graph, since the rider keeps its animation while attached to the seat. The head and neck turn through the engine's Look At node from the `HeadYaw` of `FLocomotionView` and the replicated view pitch.

A blow is drawn as a force on a physics layer over the solved pose. Control Rig Physics, Beta and enabled by default in 5.9 ([section 9](#9-engine-features-and-their-status)), composites a physics rig over existing animation without a separate layered rig, and the 5.8 notes add forces applied directly within it and animated over time, which is the shape a hit takes. Each hit that clients receive for its sound and blood carries the contact point, the direction, and the energy of the server's damage event in [Health and Wounds (Technical)](<Health-and-wounds (Technical).md#3-from-hit-to-injury>); the client applies an impulse of that energy, scaled by the body's mass, at the body of the struck region and lets the physics layer return to the pose over a few tenths of a second. A stagger or knockdown from [Melee Combat (Technical)](<Melee-combat (Technical).md>) plays its authored reaction with the same impulse layered on it. The layer is cosmetic: the server's hit volumes of section 6 never see it, and its displacement is capped well inside the hit tolerance.

## 6. Servers and Hit Volumes

A dedicated server evaluates none of this. The taming and wounds guides already place every server-side hit test in actor or body space because a server does not refresh the bones of a mesh nobody renders, and the 5.9.0 source agrees, as the 5.8 source did: a character's mesh defaults to `EVisibilityBasedAnimTickOption::AlwaysTickPose`, which advances the graph and skips the bone refresh when nothing renders. Servers go further and set `OnlyTickMontagesWhenNotRendered` on every body, under which the engine's own comment says the Animation Blueprint graph is not updated, so the cost of every solver in this guide falls on clients alone.

The one value the server does compute is the body's tilt, because hit volumes tilt with the body. A Beam body drawn pitched along a slope while its capsules stayed level would put a wolf's drawn shoulders outside them on a steep bank, and a blow that was fair on the attacker's screen would miss. The server therefore runs the same `SolveBodyAlignment` for every Beam body, with a cheaper set of hits: one trace under the centre of each girdle gives the pitch, and the floor normal the movement component already holds gives the side slope, so the cost is two traces where a client spends one per foot. The result passes through the same spring as on clients and is applied between the actor's transform and the body-space capsules of [Health and Wounds (Technical)](<Health-and-wounds (Technical).md#2-body-plans-and-regions>):

```cpp
// Server. World-space capsule = actor transform * tilt about the body origin * body-space capsule.
FTransform UBodyAlignmentComponent::GetHitVolumeSpace() const
{
    const FTransform Tilt(Alignment.Tilt, FVector(0, 0, Alignment.HeightOffsetM * 100.0));
    return Tilt * GetOwner()->GetActorTransform();
}
```

The tilt is evaluated at 10 Hz and interpolated, only for a Beam body that is awake and has another character within 30 metres, both starting values; a dormant creature and one alone on a hillside cost nothing. Each sample is stored with the position in the hit-volume history that [Melee Combat (Technical)](<Melee-combat (Technical).md#6-hit-detection>) rewinds, so a strike is tested against the body as it lay at the attacker's view time. A rider's capsules take their mount's tilt about the mount's body origin, since the rider sits on the tilted back. A creature's attack shapes use the same space: the sphere or box that [Taming and Control (Technical)](<Taming-and-control (Technical).md>) places in front of the body is placed through `GetHitVolumeSpace`, so a wolf lunging down a bank bites down the bank, where its jaws are drawn. The other classes need nothing: an Upright body's capsules stay vertical with its spine, its few degrees of lean falling inside the hit tolerance, and a Platform body is turned to its surface as an actor by movement, which its capsules already follow.

## 7. First-Person Presentation

The local player's body runs the full solve at all times, since it is the one body always in view. The camera is anchored to the head, and the hip offset of the ground solve would otherwise step the view on every stair. The camera's height therefore follows the head through its own spring with a longer half-life than the body's, about 0,2 seconds as a starting value, and takes none of the head's roll from the solve. The filter lives in the camera layer with the head bob and landing dip of the movement guide, so the comfort options of [Accessibility](Accessibility.md) scale it and the body other players see is unaffected. First-person rendering of the near arms and held items is unchanged from the movement guide.

## 8. Cost and Level of Detail

The solve is tiered by distance and by screen size, whichever is stricter, and each tier is a set of nodes switched off by their LOD threshold: both skeletal control nodes and the Control Rig node carry a `LODThreshold` property in 5.9 above which they do not run.

| Tier | Starting range | Runs | Trace cost per body |
|---|---|---|---|
| Full | Within 40 metres, and the local player always | Alignment, every limb, wing effectors, secondary motion | One per support, every frame |
| Aligned | 40 to 150 metres | Alignment and flight shape; limbs play the authored pose | One per support at 10 Hz, interpolated |
| Silhouette | Beyond 150 metres | Alignment from the slope under the actor alone; the flight attitude, sweep, and body curve aloft | None; uses the movement component's floor normal |

The ranges are starting values to be measured. Colossal bodies scale them by body length, so a [Titan Turtle](Creatures/Titan-turtle.md)'s feet are still placed at a distance where a wolf's are not. Above the tiers, Epic's [Animation Budget Allocator](https://dev.epicgames.com/documentation/unreal-engine/animation-budget-allocator-in-unreal-engine) caps total animation time per frame by throttling the update rate of budgeted skeletal mesh components, which is the backstop when a fight fills the screen. Bodies off screen stop evaluating through the visibility tick option. Flocks of [Birds](Creatures/Birds.md) are too many and too small for skeletal evaluation at all; their far representation is a vertex-animated mesh whose bank and flap rate are material parameters set from the same flight inputs. The engine's AnimToTexture plugin produces such meshes and is Experimental in 5.8, so the bird pipeline is a prototyping item.

## 9. Engine Features and Their Status

Status is what the 5.9.0 plugin descriptor or header declares, read on 11 December 2026; every row is unchanged from the 5.8 reading of 2 December 2026.

| Feature | Status in 5.9 | Use here |
|---|---|---|
| Control Rig | Production, enabled by default | Host for limb solves beyond two bones and for wing effectors |
| Full Body IK (`FRigUnit_PBIK`) | Plugin carries no Beta or Experimental flag but ships in the engine's experimental plugin folder | Wing arms, digitigrade legs, platform bodies |
| Foot Placement (`FAnimNode_FootPlacement`) | Animation Warping plugin is production; this node's struct is marked Experimental | Feet of Upright and Beam bodies; `FAnimNode_LegIK` is the fallback |
| Stride, Orientation, and Slope Warping | Production (Animation Warping) | Fitting authored gaits to the locomotion solve's speed and facing |
| Leg IK, Two Bone IK, Spline IK, Look At, Rigid Body | Production (engine animation graph) | Fallback foot solve, hands, chains, heads, secondary motion |
| Locomotor (`FRigUnit_Locomotor`) | Experimental folder, flagged Beta and Experimental | One implementation of platform stepping; not relied on |
| Control Rig Physics | Beta, enabled by default | Hit reactions ([section 5](#5-hands-reins-heads-and-blows)); candidate for membrane and tail motion |
| Control Rig Dynamics | Experimental | Candidate for cheap cosmetic motion at scale |
| Motion Warping | Beta | Hands to edges, as the movement guide uses it |
| IK Rig and IK Retargeter | Production | Sharing authored clips between related skeletons, such as the forms of one species |
| Animation Budget Allocator | Production plugin, off by default | Frame-time cap on animation |
| AnimToTexture | Experimental | Far representation of bird flocks |
| Unreal Animation Framework | Experimental | Not used; the graphs here are Animation Blueprints |

Epic publishes no reference for quadruped foot placement, for a wing driven by a flight model, or for wind-driven creature animation, so sections 3.2, 4, and 4.5 are this game's own design on top of the engine's solvers.

## 10. Open Implementation Questions

How closely the server's two-trace tilt of [section 6](#6-servers-and-hit-volumes) matches the per-foot tilt a client draws is the first thing to measure, on a bank edge and on rubble, where the two differ most; the difference has to stay inside the hit tolerance, or the server takes one trace per foot for bodies in a fight. The next is the Foot Placement node: it must be shown to plant four and more legs without sliding at this game's gaits before the Leg IK fallback is dropped, and its Experimental mark means it is re-checked at every engine upgrade. Platform bodies on walls depend on the clinging mode of the movement guide, whose path finding across a turned floor is still open there, and forum reports of Locomotor-driven spiders tilting on uneven ground are untested here. The follow fractions, reaches, half-lives, and tier ranges in this guide are computed from the specification's wording and untried by hand. The cost of the Full tier is unmeasured, and the first measurement to take is a wolf pack fighting a mounted party at close range, with every body inside the 40-metre tier at once.

## 11. Design Validation Cases

| Case | Expected result |
|---|---|
| A player walks up a stair of 0,20-metre rises, then stands with one foot on a step. | Each foot lands on a tread without sliding; standing, the hips sink toward the lower foot and the spine stays vertical. The first-person view rises smoothly with no step per tread. |
| A player stands across a 30-degree slope. | The downhill leg is straighter, the uphill knee bent, the shoulders level. |
| A wolf trots over a bank 0,5 metres high. | Its back pitches nose-up as the forelegs climb and levels as the hind legs follow; its head stays level throughout. |
| A horse stands across a 20-degree slope with a rider. | The body rolls about 7 degrees, 0,35 of the slope; the downhill legs lengthen; the saddle and the rider's view tilt with it, less with the comfort filter on. |
| A wolf drops its tail and shoulders for a lunge on scree. | The tell plays in full; only the feet differ from the same tell on a road. |
| A Royal Dragon walks across broken rock. | Hind feet and both wing wrists plant on the rock; no fifth or sixth limb appears, and the folded membrane stays along each forelimb. |
| A Swamp Spider walks from a cave floor up a wall and onto the roof. | The body stays parallel to the surface throughout; each foot holds its foothold between steps; no foot passes through the rock at the corner. |
| A foot's authored position hangs 0,6 metres above the ground beyond a ledge, with a reach of 0,4. | The foot is left in its authored pose; the leg is not stretched. |
| A character with a fractured left leg walks on level ground. | The left stance is shorter and the hips shift right, without a dedicated limp clip. |
| A flyer cruises level into a 15 metre-a-second headwind, then with it. | Wingbeat rate and depth are the same on both legs; only ground speed differs. |
| A flyer climbs, then glides, on a full and then a nearly empty stamina pool. | Strokes deepen and quicken in the climb and stop in the glide; on the low pool they are uneven and the body sags between them. |
| The same dive pulled out cleanly and too sharply. | The clean pull-out ends with the wings locked and still; the sharp one bends the tips and shudders the membrane. |
| A Highland Dragon flies a sustained turn. | The body is banked and visibly curved nose to tail along the arc, and the head turns into it first. |
| A flyer holds a vertical dive, then banks hard out of the pull-out, watched by a second client. | The onlooker's body matches the owner's attitude throughout, with no flip as the dive passes vertical; the pose adds spine curve and head lead and never a bank of its own. |
| A flyer glides past a cliff edge where ridge lift reaches one wingtip first. | That wing lifts, the body rolls away a few degrees, and a corrective stroke follows on that side. |
| A standing flyer settles onto a wall top. | The hind feet reach for and close on the wall top before the weight comes down. |
| Two clients watch the same wolf on a slope at 20 metres and at 200. | Both show the same stance at each distance; at 200 metres the body lies along the slope with no per-foot placement. |
| A dedicated server runs a fight with thirty creatures. | No animation graph evaluates on the server; hit tests land as the wounds and taming guides specify. |
| A player strikes at the drawn shoulders of a horse standing nose-up on a 30-degree bank, at 150 ms latency. | The server's capsules are pitched with the body and the blow lands on the shoulder; with the tilt disabled the same blow passes above the level capsules. |
| A fighter is struck by a heavy mace mid-swing, then a deer by an arrow. | The fighter's torso rocks back while the swing continues; the deer flinches hard; neither displacement moves a server hit volume. |
| A wolf sleeps alone on a hillside with no character within 30 metres, then a player approaches. | The server runs no alignment traces for it until the player comes within range, and the tilt is in the rewind history before the first strike can reach. |

## 12. Further Reading

- [Control Rig](https://dev.epicgames.com/documentation/unreal-engine/control-rig-in-unreal-engine)
- [Control Rig Full Body IK](https://dev.epicgames.com/documentation/unreal-engine/control-rig-full-body-ik-in-unreal-engine)
- [FAnimNode_FootPlacement API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimationWarpingRuntime/FAnimNode_FootPlacement)
- [FRigUnit_Locomotor API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/Locomotor/FRigUnit_Locomotor)
- [Pose Warping](https://dev.epicgames.com/documentation/unreal-engine/pose-warping-in-unreal-engine)
- [IK Rig](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-ik-rig)
- [IK Rig Animation Retargeting](https://dev.epicgames.com/documentation/unreal-engine/ik-rig-animation-retargeting-in-unreal-engine)
- [Animation Blueprint Rigid Body](https://dev.epicgames.com/documentation/unreal-engine/animation-blueprint-rigid-body-in-unreal-engine)
- [Animation Budget Allocator](https://dev.epicgames.com/documentation/unreal-engine/animation-budget-allocator-in-unreal-engine)
- [EVisibilityBasedAnimTickOption API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/EVisibilityBasedAnimTickOption)
- [Motion Warping](https://dev.epicgames.com/documentation/unreal-engine/motion-warping-in-unreal-engine)
- [Motion Matching](https://dev.epicgames.com/documentation/unreal-engine/motion-matching-in-unreal-engine)
- [Unreal Engine 5.8 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes)
- [Animating and Rigging the Robot in Valley of the Ancient](https://www.unrealengine.com/en-US/tech-blog/animating-and-rigging-the-robot-in-valley-of-the-ancient), Epic's account of a procedurally stepped multi-legged rig
- [IK Rig: Procedural Pose Animation](https://gdcvault.com/play/1022984/IK-Rig-Procedural-Pose), Alexander Bereznyak's GDC 2016 talk on generating IK targets from rules at runtime

## Continue Reading

Continue with the [Procedural Animation specification](Procedural-animation.md) this guide implements, [Movement (Technical)](<Movement (Technical).md>) for the body state and view struct the ground solve reads, [Flight (Technical)](<Flight (Technical).md>) for the flight state and wind field the flight solve reads, [Creature Riding (Technical)](<Creature-riding (Technical).md>) for the seat and the rider's view, and [Health and Wounds (Technical)](<Health-and-wounds (Technical).md>) for the hit volumes the server keeps.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
