# Flight in Unreal Engine 5

A technical design and implementation research guide based on the [Flight specification](Flight.md).

## Research Baseline

This guide follows the same Unreal Engine 5.9 baseline as [Server Architecture (Technical)](<Server-architecture (Technical).md>). Engine facts were checked against Epic's 5.8 documentation on 11 October 2026, and each is linked where it is first used. The code is an implementation sketch: it shows the shape of the data and the order of the logic, and every API call needs validating against the engine version in use before it becomes production code.

Flight is built on top of the riding architecture in [Creature Riding (Technical)](<Creature-riding (Technical).md>), which owns the mount and rider model, the `FRiderIntent` input, the refusal check, stamina, mount inventory, and the movement baseline: the [Character Movement Component](https://dev.epicgames.com/documentation/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine) now, with flight as `MOVE_Custom` sub-modes, and [Mover](https://dev.epicgames.com/documentation/unreal-engine/mover-in-unreal-engine) (Experimental in 5.8) as the documented migration path behind an intent layer. This guide does not repeat that decision; it describes what the air adds.

The same migration boundary applies as in the server guide. The flight rules in this guide — launch feasibility, the energy and pull-out model, the wind field, breath, the mana reserve, and the harness — are plain functions over plain data, specified independently of Unreal actors. Unreal is the integration layer that moves the capsule, replicates the result, and draws the sky, and that layer can be replaced without changing a rule or a stored record.

Two engine gaps shape the design. Epic's 5.8 documentation describes no built-in flying navigation and no breath or oxygen system, so the game builds its own breath stat and air steering. The wind every flight step reads is the game's own server-side wind field, defined in [Wind (Technical)](<Wind (Technical).md>), because the engine's wind features are presentation systems.

---

## Table of Contents

1. [Pipeline Overview](#1-pipeline-overview)
2. [Data Model](#2-data-model)
3. [Flight Movement on the Riding Architecture](#3-flight-movement-on-the-riding-architecture)
4. [Launching and Landing](#4-launching-and-landing)
5. [The Energy Model](#5-the-energy-model)
6. [The Wind Field](#6-the-wind-field)
7. [Load, Weather, and Altitude](#7-load-weather-and-altitude)
8. [Breath](#8-breath)
9. [The Wing-Rig](#9-the-wing-rig)
10. [The Harness and Falling](#10-the-harness-and-falling)
11. [Mana-Borne Flight](#11-mana-borne-flight)
12. [Air Conflict Hooks](#12-air-conflict-hooks)
13. [Relevance, Handoff, and the View](#13-relevance-handoff-and-the-view)
14. [Persistence](#14-persistence)
15. [Design Validation Cases](#15-design-validation-cases)
16. [Further Reading](#16-further-reading)

---

## 1. Pipeline Overview

A flight tick runs the same path as a ridden step on the ground, with one extra stage. The rider's intent passes through the riding layer, which may refuse it, and the flight component turns what survives into forces in the air.

```
Client (owning)                         Server (authoritative)
---------------                         ----------------------
Rider input ─► FRiderIntent ──saved move──► UMountComponent ──refusal check (bond)──┐
     │                                         (riding doc)                          │
     │ predicts the same step                                                        ▼
     └──► UFlightComponent ◄── wind sample ── UWindFieldSubsystem ◄── weather state, terrain grids
            │   (energy model, launch,         ULeylineFieldSubsystem (mana-borne only)
            │    landing, pull-out instinct)
            ├──► stamina / mana charge ───────► mount stamina (riding) / FManaReserve (this guide)
            ├──► UBreathComponent ────────────► blackout ─► harness release ─► falling
            └──► CMC MOVE_Custom sub-mode ─────► replicated movement, corrections to client
                                                 creature's AI may override: pull-out, storm landing,
                                                 breath turn-down, raid climb (taming doc)
```

Everything that decides an outcome runs on the server. The owning client predicts its own mount's movement through the saved-move path, using the same wind field and the same energy model. Decisions that only the server can take, such as a refusal or a landing place, are announced for a move that still lies ahead, as [Creature Riding (Technical)](<Creature-riding (Technical).md#121-predicting-the-ridden-creature>) sets out, so both machines begin them together. Every other client sees a simulated proxy.

## 2. Data Model

### 2.1 Authored Assets

Each flying species carries a `UFlightDefinition`, referenced from the `Flight` field of its mount definition in the riding guide and sitting beside the creature data that [Taming and Control (Technical)](<Taming-and-control (Technical).md>) owns. Values are authored in SI units — metres, seconds, kilograms — and converted to Unreal's centimetres at the movement boundary, so designers and the rules never see engine units.

```cpp
UENUM()
enum class EFlightKind : uint8 { Winged, ManaBorne };

UENUM()
enum class ELaunchType : uint8 { Standing, RunUp };   // a drop launch is open to every winged flyer

USTRUCT()
struct FBreathProfile
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere) float CapacitySeconds = 60.f;      // at the base drain rate
    UPROPERTY(EditAnywhere) float ThinAirTolerance = 1.f;       // divides the thin-air drain; flyers far above 1
    UPROPERTY(EditAnywhere) float RefillPerSecond = 0.25f;      // fraction of capacity per second in good air
};

UCLASS()
class UFlightDefinition : public UPrimaryDataAsset
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere) EFlightKind Kind = EFlightKind::Winged;
    UPROPERTY(EditAnywhere) ELaunchType NativeLaunch = ELaunchType::RunUp;
    UPROPERTY(EditAnywhere) float EmptyMassKg = 400.f;
    UPROPERTY(EditAnywhere) float MaxTakeoffMassKg = 520.f;       // above this it refuses to launch
    UPROPERTY(EditAnywhere) float ThrustToWeightEmpty = 1.2f;     // static; >= 1 lifts from a standstill, and see section 4.1
    UPROPERTY(EditAnywhere) float TakeoffAirspeedEmpty = 14.f;    // m/s; scales with sqrt(mass ratio)
    UPROPERTY(EditAnywhere) float GroundAcceleration = 4.f;       // m/s^2 during a run-up
    UPROPERTY(EditAnywhere) float WingspanM = 12.f;
    UPROPERTY(EditAnywhere) float FoldedSpanM = 3.f;              // width of the body with the wings shut (section 5.5)
    UPROPERTY(EditAnywhere) float BodyLengthM = 6.f;
    UPROPERTY(EditAnywhere) float FoldTimeS = 0.3f;               // from spread to folded, and back
    UPROPERTY(EditAnywhere) float BestGlideRatio = 12.f;
    UPROPERTY(EditAnywhere) float StallSpeed = 9.f;
    UPROPERTY(EditAnywhere) float CuppedGlideRatio = 1.4f;        // wings cupped against the air: a descent of about 35 degrees
    UPROPERTY(EditAnywhere) float DiveTerminalSpeed = 60.f;       // wings folded
    UPROPERTY(EditAnywhere) float RollRateDegS = 60.f;
    UPROPERTY(EditAnywhere) float ComfortLoadFactor = 2.5f;       // pull-out g the wings take cleanly
    UPROPERTY(EditAnywhere) float MaxLoadFactor = 4.f;            // the instinctive, braking pull-out
    UPROPERTY(EditAnywhere) float OverloadDrag = 1.f;             // extra drag for each g above comfort, at any speed
    UPROPERTY(EditAnywhere) float WingStrainLimit = 10.f;         // reaching it wounds the wing (section 5.2)
    UPROPERTY(EditAnywhere) float FlapCostPerSecond = 3.f;        // at full wing power; costs go to the riding layer's stamina pool
    UPROPERTY(EditAnywhere) float HoverCostPerSecond = 1.f;       // added while the beat alone holds the body up
    UPROPERTY(EditAnywhere) float StandingLaunchCost = 25.f;
    UPROPERTY(EditAnywhere) float MaxTouchdownSinkMs = 2.f;       // speed into the ground, never speed along it
    UPROPERTY(EditAnywhere) float InstinctClearanceSpans = 0.5f;  // free air kept under the wings, in wingspans
    UPROPERTY(EditAnywhere) TArray<TObjectPtr<UFlightManoeuvre>> Manoeuvres;   // section 5.4
    UPROPERTY(EditAnywhere) float CeilingAltitudeM = 4500.f;      // above the world datum
    UPROPERTY(EditAnywhere) uint8 StormTolerance = 0;             // highest weather severity band it flies in
    UPROPERTY(EditAnywhere) FBreathProfile Breath;
};
```

The wing-rig is an item definition with the same aerodynamic block and none of the body fields, described in [section 9](#9-the-wing-rig). Mana-borne species add the reserve parameters of [section 11](#11-mana-borne-flight).

### 2.2 Runtime State

Flight state is short-lived and is not written to the world database; only the leviathan's reserve and anchor are, as [section 14](#14-persistence) sets out.

```cpp
enum class EFlightSubMode : uint8
{
    None,            // not flying: walking (including a run-up and a roll-out) or falling
    StandingLaunch,  // vertical climb out of a standstill on static thrust
    Powered,         // wingbeats: level, climb, cruise, sprint
    Glide,           // no wingbeat: height traded for speed and distance, wings anywhere from spread to folded
    Hover,           // held up by the beat alone
    Settle,          // final approach and flare; hands back to walking on touchdown
    Manoeuvre,       // an aerobatic programme (section 5.4)
    ManaDrift,       // mana-borne cruise and hover
    ManaSurge,       // mana-borne burst
    RigGlide         // a character on a wing-rig
};

struct FGapPlan                       // a passage through a narrow gap, section 5.5
{
    bool bCommitted = false;
    FVector MouthSI = FVector::ZeroVector;
    FVector ExitSI = FVector::ZeroVector;
    float EntrySlopeRad = 0.f;
    float Fold = 0.f;                 // the smallest WingFold that fits the width
};

struct FFlightState
{
    EFlightSubMode SubMode = EFlightSubMode::None;
    float WingFold = 0.f;             // 0 spread, 1 folded; below 0 the wings are cupped, to -1
    float LoadFactor = 1.f;           // commanded g of the curve being flown
    float WingStrain = 0.f;           // gained above the comfort factor, eases slowly; the limit wounds the wing
    int8  AvoidSide = 0;              // -1 left, +1 right: the way a turn from terrain was begun, kept until it is over
    uint8 ManoeuvreIndex = 0;         // with ManoeuvrePhase, the place in the programme being flown
    uint8 ManoeuvrePhase = 0;
    FGapPlan Gap;                     // kept from the commitment until the wings are open again
};
```

There is no sub-mode for a dive. A dive is a `Glide` with the wings folded, and every descent between a flat glide and a plunge is the same sub-mode with another value of `WingFold`.

## 3. Flight Movement on the Riding Architecture

### 3.1 Sub-Modes and Transitions

The player's controller possesses the mount, as the riding guide decides, and `UFlightComponent` sits on the mount beside `UMountComponent`. A run-up and a landing roll-out happen in the Character Movement Component's walking mode, as a gallop does, so the engine's floor finding and step-up keep working on the ground. Only once the flyer leaves the ground does the flight component switch the movement component to `MOVE_Custom` with one of the sub-modes above. Epic documents that [`MOVE_Custom`](https://dev.epicgames.com/documentation/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine) suspends the built-in movement physics and that `PhysCustom` calls `UpdateCustomMovement`, so each sub-mode is a branch of one custom physics function.

Flight reads the same [`FRiderIntent`](<Creature-riding (Technical).md#41-the-intent-record>) the ground does and defines no input record of its own.

- **Path.** `DesiredYaw` sets the heading and `PathPitch` the slope of the path, both from the view. A level band around the horizon, a few degrees wide, keeps the flyer level while its rider looks over the country, and with the view freed both hold their last value.
- **Pace.** The reins' drive sets the pace, not the gait field. Ridden on, the flyer cruises, and with the gallop held it sprints. Let go, it locks its wings and glides. The brake brings a flyer that can hover to a hover, in which it stays until it is ridden on again; one that cannot hover glides. A species that has no trot or canter on the ground, such as the [Royal Dragon](Creatures/Royal-dragon.md), therefore still cruises in the air.
- **Effort.** `Climb` is a share of the steepest climb or descent the species can fly. A rider's keys send the two extremes, everything the animal has upward and down as fast as is safe, and the creature's own AI sends any value between, so that it can settle on a height instead of hunting around it. On the ground a full effort upward asks for a launch, and in a hover a full effort downward sinks.
- **Bank.** The side keys bank the flyer. While they do, the followed heading goes with it and the view turns by the same angle, so the rider looks into the turn and flies straight on afterwards. The followed heading is the course while the flyer holds its course and the nose while it is let go; read the other way round, a crosswind would keep it turning until it flew straight downwind.

```cpp
// UFlightComponent is an ILocomotionDriver of the shared movement component, as UMountComponent is: the move asks it for its step.
bool UFlightComponent::SolveFlight(const FRiderIntent& Intent, float DeltaTime, FFlightStep& Out)
{
    const FWindSample Wind = WindField->SampleBase(GetActorLocationSI(), GetWorld()->GetTimeSeconds());

    Out = FlightRules::Advance(Species, Flight, Intent, Wind, GetFlightContext(), DeltaTime);
    Out = Instinct::Apply(Species, Flight, Out, GetInstinctInputs());       // the safe descent, terrain avoidance, narrow passes
    return true;
}

void ULocomotionMovementComponent::PhysCustom(float DeltaTime, int32 Iterations)
{
    FFlightStep Step;
    if (!FlightDriver || !FlightDriver->SolveFlight(GetCurrentRiderIntent(), DeltaTime, Step))   // intent from the saved move
    {
        return;                                      // not a flight sub-mode; climbing and the like branch elsewhere
    }

    FHitResult Hit;
    SafeMoveUpdatedComponent(Step.DeltaSI * 100.0, Step.Rotation, /*bSweep*/ true, Hit);
    FlightDriver->FinishFlightStep(Step, Hit);       // an impact (section 3.4), the next state, stamina and mana
}
```

The riding guide fixes the movement contract in its section on [the intent layer](<Creature-riding (Technical).md#22-the-intent-layer-and-the-migration-path>): on the ground its rules produce an `FMountSteeringResult`, in the air `UFlightComponent` produces the `FFlightStep` above, and the shared movement component consumes both. Game rules never call the movement component directly.

The answer to the rider comes in two parts. The body answers first: within 0,3 seconds of a change in the intent the head and neck turn to it and the wingbeat changes. The path follows. A flyer asked to climb at cruise gains height at 3 metres a second within the first second by trading speed for it, and a rested Royal Dragon then holds 6 metres a second under power. What the rider seems to want beyond the intent, a landing, a chase, a way round a tower, is the wish of [Creature Riding (Technical)](<Creature-riding (Technical).md#43-the-wish>), which reaches the flight rules as adjustments to the same path, pace, and effort. The wishes that belong to the air are an approach to a place the rider looks at while slowing, a flare over a perch too small for the speed carried, an early and gentle bend away from ground ahead, a lean toward rising air when nothing is asked, and a tired flyer's lean toward ground it could land on.

`FlightRules::Advance` is the engine-independent rule set of [section 5](#5-the-energy-model); the Unreal function only gathers inputs, applies the step with [`SafeMoveUpdatedComponent`](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UMovementComponent/SafeMoveUpdatedComponent), and reports impacts. A Mover implementation later replaces this function and the saved-move plumbing and calls the same `Advance`.

### 3.2 Prediction

The riding guide sends `FRiderIntent` through an extended saved move. Flight adds the predicted state that changes how the next step integrates: the sub-mode, the wing fold, the commanded load factor, the wing strain, the side of a turn away from terrain, the plan for a narrow pass, and the place in a manoeuvre. These travel in a subclass of [`FCharacterNetworkMoveData`](https://dev.epicgames.com/documentation/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine), filled in `ClientFillNetworkMoveData` and written in `Serialize`, with a matching `FSavedMove_Character` subclass so replays after a correction reproduce them, as Epic's networked-movement page describes.

The mount's instincts are the hard part, because the creature's AI runs on the server. The most frequent ones therefore live inside the movement rules. The safe descent, terrain avoidance, and the [narrow pass](#55-narrow-passes) in `Instinct::Apply` read only the flyer's state, a terrain-clearance trace, and safety margins derived from the bond, the animal's character, and the situation and replicated to the owning client as quantised values, so the client predicts the mount levelling out at the same height the server does. Decisions that need perception, memory, or a search of the ground — a landing place, a storm landing, a fear-driven bolt, the breath turn-down, the leviathan's raid climb — stay on the server and use the riding guide's schedule: the server announces each for a move further ahead than a full round trip, and both machines begin it in the same move. At a delay of 150 milliseconds, launches, landings, dives, and hovers then pass without a correction.

**Onlookers.** Other clients draw a flyer from replicated updates, and two rules keep it smooth. A gap in position is measured in time, not distance: whatever the flyer covers in half a second is eased out over half a second, so a late update makes it slow or hurry a little and never jump. The engine's own smoothing gives up at a fixed gap, 3,84 metres for a walking body, and a dragon gliding at 64 metres a second covers that in 60 milliseconds. The attitude is eased over the interval between the last two updates rather than chased at the species' roll rate, because a client that draws more frames than it receives updates otherwise turns the body in one frame and holds it still in the next, which shows as a stutter in every roll and loop. A handoff between servers delays an update in the same way and relies on the same two rules.

### 3.3 Steering Through the Air

The engine offers no volumetric navigation, so the creature's AI steers through the air with direct steering rather than pathfinding. Three inputs are enough for every flight the design calls for: a coarse altitude grid holding the highest terrain and static structure per tile, baked with the level, which gives a safe cruising height along a straight line; forward terrain-clearance traces using a swept shape the width of the wingspan, from the engine's [collision traces](https://dev.epicgames.com/documentation/unreal-engine/traces-in-unreal-engine---overview); and the ground [navigation mesh](https://dev.epicgames.com/documentation/unreal-engine/navigation-system-in-unreal-engine) at the destination, used only for the final approach and for walking out of a clearing after landing. A mount heading home without its rider, or a leviathan following its migration, flies the same way. Third-party volumetric navigation plugins exist but are not required.

Three rules make that steering hold up. The clearance is measured across the whole wingspan, because probes at the body and the wingtips alone let a cliff 40 metres wide pass unseen between them. A flyer that turns away from terrain keeps the side it chose, in `AvoidSide`, until the way out no longer lies behind it. A [Highland Dragon](Creatures/Highland-dragon.md) needs more than four seconds to roll from one full bank to the other, and near the end of a cliff the nearest way out changes from step to step, so a flyer that decides afresh each time rolls to and fro into the face. And a flyer that cannot clear high ground in time does not try: it turns along it and climbs until it can cross or has passed its end. At full power a Highland Dragon climbs 0,8 metres a second, so along a windward face the rising air does most of that work. Before it turns, it looks for a gap in the obstacle that its body fits through with the wings drawn in, as [section 5.5](#55-narrow-passes) describes.

Small flyers need finer senses. The altitude grid is coarse, about 10 metres to a tile, and shows neither a post nor a branch, so a flyer below about 2 metres of wingspan also traces for thin obstacles near its perches and climbs out on a heading clear of them. The free air the instinct keeps beneath a flyer is counted in wingspans, not metres, so a songbird can flit between trunks at a height where a dragon would never fly. Flyers keep apart by steering and have no body collision with each other, and small birds have none with people either.

### 3.4 Touching Things in the Air

`OnFlightImpact` has three outcomes, decided by the speed into the surface and by the state of the flyer, with 6 metres a second as the reference limit of a light touch:

- **Slide.** Below the limit the flyer slides along the surface and flies on in the same sub-mode.
- **Struck.** Above it, the blow hurts the flyer through the ordinary impact rules and takes the air from its wings. It drops, stays in its flight pose, and returns to `Powered` by itself once its wings are free and the height allows, or sooner when the rider asks for full effort upward.
- **Landed.** A surface it can stand on, met from above at a speed it can brake, is a landing.

Only a flyer that is dead or senseless leaves flight for ordinary falling, and a grave wing wound begins the forced landing of [section 4.3](#43-landing). A brush with a tower top at height therefore costs a moment and some health, never the flight.

## 4. Launching and Landing

### 4.1 Launch Feasibility

All three launch types come from one calculation. Lift grows with the square of airspeed, so the airspeed a flyer needs to leave the ground grows with the square root of its total mass, and the same load reduces its ratio of thrust to weight.

```cpp
struct FLaunchAssessment
{
    bool bFeasible = false;
    ELaunchFailure Failure = ELaunchFailure::None;   // Overloaded, Exhausted, NoStrip, NoDrop, Weather (the last two are set by the ground checks)
    bool bCanStand = false;                           // a standing launch is open to it now
    float RequiredRunM = 0.f;
    float RequiredDropM = 0.f;
};

FLaunchAssessment FlightRules::AssessLaunch(const UFlightDefinition& S, float MassKg, float HeadwindMs, float Stamina,
                                            uint8 WeatherSeverity)   // severity band at the flyer's position, section 7.2
{
    FLaunchAssessment Out;
    if (WeatherSeverity > S.StormTolerance) { Out.Failure = ELaunchFailure::Weather; return Out; }
    if (MassKg > S.MaxTakeoffMassKg) { Out.Failure = ELaunchFailure::Overloaded; return Out; }

    const float MassRatio = MassKg / S.EmptyMassKg;
    const float TakeoffAirspeed = S.TakeoffAirspeedEmpty * FMath::Sqrt(MassRatio);
    const float ThrustToWeight = S.ThrustToWeightEmpty / MassRatio;
    const float GroundSpeedNeeded = FMath::Max(0.f, TakeoffAirspeed - HeadwindMs);   // wind over the wings counts
    Out.RequiredDropM = FMath::Square(GroundSpeedNeeded) / (2.f * 9.81f) * 1.3f;    // fall plus recovery margin

    // Every launch the body allows is assessed. The choice between them comes afterwards, from cost and hurry.
    Out.bCanStand = S.NativeLaunch == ELaunchType::Standing && ThrustToWeight >= 1.f
                 && Stamina >= S.StandingLaunchCost * MassRatio;
    // Any winged flyer can run. Thrust shortens the run, so a laden standing flyer needs only a few strides.
    const float Accel = S.GroundAcceleration * FMath::Max(0.2f, ThrustToWeight);
    Out.RequiredRunM = FMath::Square(GroundSpeedNeeded) / (2.f * Accel);
    Out.bFeasible = true;                                                            // provisional; the ground decides
    return Out;
}
```

The flyer then picks among the launches the ground allows. In no hurry it takes the one that costs the least stamina; pressed, by its rider's full effort or by its own fear, it takes the quickest, which is the standing launch where it has one. A drop costs almost nothing, since the flyer falls into its glide. A run costs full wing power for as long as the run lasts, and a standing launch a fixed effort that scales with load. For a Royal Dragon a run costs about 9 stamina against 15 for the standing launch, so it drops or runs unless something hurries it, while a crow springs up at 3 against 4,2 for a run. Small birds are standing launchers in practice for that reason alone.

One rule ties the numbers of a standing launcher together: its static thrust-to-weight ratio when empty has to lie above 1 and below the ratio of its maximum take-off mass to its empty mass, or it never has to run, however heavily it is laden. The Royal Dragon, with a take-off limit 15 per cent above its empty mass, has a ratio of 1,1. Its standing launch ends at about a tenth above its empty mass, and laden to its limit it needs a few running strides.

`HeadwindMs` is read a quarter of the wingspan above the ground, where the wings are, because the wind field is still at the ground itself; read at the feet, no wind would ever shorten a run. For a Highland Dragon that height is 22 metres, and a wind of 6 metres a second at 10 metres height shortens its run from about 180 metres to 95. A tailwind counts as negative headwind and lengthens the run, which is why a run-up flyer turns into the wind before it starts. The severity band of the weather at the flyer's position is an input too: above the species' `StormTolerance` the assessment fails as weather before any other test ([section 7.2](#72-weather)).

A drop launch is feasible wherever the ground falls away ahead by `RequiredDropM` within a short distance, which an edge probe finds with a few downward traces. A heavy flyer at a ledge joins the two: a few strides down the slope, over loose stones if need be, with the wings beating close along the ground until they carry it.

When an assessment fails, flight does not refuse on its own. It hands the failure reason to the refusal evaluation in [Creature Riding (Technical)](<Creature-riding (Technical).md>), which plays the tell and the balk the same way it does for a cliff edge on the ground. An overloaded flyer therefore refuses with the same body language as an overloaded horse.

### 4.2 Strip Validation

A run-up needs a strip of length `RequiredRunM` plus a margin along the chosen heading, a wingspan wide, and the server validates it before the flyer commits. The corridor is sampled every few metres:

- a downward trace finds firm ground within a step height of the last sample, and the slope, judged over the length of the strip and the width of the open wings rather than from one sample to the next, stays under the species' limit, 15 degrees as a reference;
- the ground's physical material carries a [surface type](https://dev.epicgames.com/documentation/unreal-engine/add-a-surface-type-in-unreal-engine), and bog, deep snow, scree, and broken rock disqualify the sample;
- a box sweep the width of the wingspan and the height of a raised wing finds no trees or structures, and no rock taller than the middle of the body, since lower ones pass beneath the wings;
- `UBuildingQuerySubsystem` from [Building System (Technical)](<Building-system (Technical).md>) reports no placed pieces in the corridor, and an overlap test finds no crowd of pawns, which is what rules out a crowded camp.

Once the run begins the flyer is committed: the movement rules stop accepting a halt for the next few seconds of the run, which gives the rider and onlookers the exposed window the specification describes.

### 4.3 Landing

The rider asks to land with the same action that dismounts on the ground, aimed by the view at a place up to 200 metres away; the mount chooses the exact spot. Simply flying up to a place slowly asks for the same thing through the wish. The server samples candidates within a few wingspans of the aim point, using the [Environment Query System](https://dev.epicgames.com/documentation/unreal-engine/environment-query-system-in-unreal-engine) or the same hand-written probes as the strip check, announces the chosen spot under [section 3.2](#32-prediction), and answers the rider on every request: landing, still landing, or no ground here. Each candidate is scored:

| Test | Rejects |
|---|---|
| Ground firmness and slope | bog, deep snow, broken rock, a slope over 15 degrees judged under the open wings as a whole; rocks lower than the middle of the body may stand under the wings |
| Space for the body | anything narrower than the wingspan, overhanging branches, a crowded camp |
| Fear | a spot the creature's perception links to something it fears, through the fear evaluation the taming guide owns |
| Can it leave | for a run-up flyer, a spot from which no strip validates in any direction and no drop is in reach |
| Approach | for a run-up flyer, a heading along which the glide in, flown down its best glide, meets anything |
| Roll-out | for a run-up flyer, a strip shorter than the roll along that heading, about 110 metres into the wind and 200 across it for a Highland Dragon |
| Wind | nothing; candidates that allow an into-wind approach score higher |

**The steep approach.** A flyer that can hover does not sink onto its spot from above. It comes down on its wings, cupped against the air: `WingFold` runs below zero toward the high-drag configuration of `CuppedGlideRatio`, which gives a path of 30 to 45 degrees at low speed. A dragon can drop steeply at a place, open and cup its wings low, cancel its glide, and set its feet almost on the point it dropped at. The measure is under 15 seconds from 60 metres up to standing. The hover is left for the last metre or two and for spots too cramped for an approach. There it sinks at up to half the stall speed, 3 metres a second at most and never faster than its static thrust can stop by touchdown, slowing to 1,5 near the ground, with the body pitched about 30 degrees nose-up.

**The long approach.** A run-up flyer's landing is an approach and a roll-out, not a spot. A Highland Dragon glides fifteen to one, so from 25 metres up it comes in over more than 700 metres. The search therefore picks a heading along which both the glide in and the roll-out are clear, the flyer lines up with it from well over a kilometre out, and it holds its height until it meets the glide that was checked, since a flatter path flown early strikes what the checked one clears. It hands back to walking mode on touchdown and runs off its speed.

**The ledge.** A heavy flyer cannot roll out on a ledge, and lands on one by swooping. It comes in about 20 metres below the edge, climbs its speed away over the last 120 metres, and settles onto the spot at walking pace, into the wind that rises against the slope. The place needs level ground for the stance and room for the wings, but no strip.

**Touchdown.** `MaxTouchdownSinkMs` is a sink rate. A run-up flyer meets the ground near its stall speed, over 25 metres a second along the ground for a Highland Dragon, so only the speed into the ground says how hard the landing is. The approach sinks at the height left over the time to go, and in the flare never faster than the height over two seconds. Inside the flare it also never sinks slower than half the limit, so the flyer reaches the ground; held any earlier, that floor would bring a long approach down far short of its place.

Until the feet touch, a fresh full-effort climb held for a moment breaks the landing off, into `Powered` where the wings already carry the body and into a standing launch only from a hover. When no candidate passes, the mount gives its refusal tell and keeps flying. A forced landing — exhaustion past the tells, or a storm beyond the flyer's tolerance — drops the "can it leave" test and takes the nearest acceptable ground, which is how a careless rider ends up somewhere they did not choose. Shelter at home is the ordinary creature shelter of the building and taming guides.

## 5. The Energy Model

### 5.1 Airspeed, Height, and Energy

The rules track each flyer's height above the world datum `h` and its velocity relative to the moving air, the airspeed `v`. Ground velocity is airspeed plus the wind sample. A flyer's total energy per unit weight is `e = h + v² / 2g`, and every sub-mode is a statement about how `e` changes:

| Sub-mode | Energy | Stamina |
|---|---|---|
| Powered, level | held by wingbeats against drag | the share of full wing power in use, each second |
| Powered, climbing | rises | the same rule; full power is the dearest way to fly |
| Hover, standing launch | rises or holds on static thrust | full power and the hover's extra |
| Glide, wings spread | falls slowly; sink rate is airspeed divided by glide ratio | almost none; the flyer catches its breath |
| Glide, wings folding | nearly conserved; height becomes speed, up to the terminal speed of the fold | none; it catches its breath |
| Glide, wings cupped | falls fast; the air takes the speed | almost none |
| The curve at the bottom | falls by the drag of the turn, steeply above the comfort factor | none |
| Any, in rising air | the wind sample's vertical component adds height | recovers at about half the walking rate |

Stamina follows the power of the wingbeat, not the metres climbed. Flying against the wind, carrying a load, and turning hard then all cost more without a rule of their own, and one rule serves every flyer from a songbird to a Highland Dragon.

Thrust has two limits. While the beat alone holds the body up, in a hover, a standing launch, or a hovering descent, the flyer has its static thrust, the empty thrust-to-weight ratio scaled by load. Once it flies on its wings, thrust is limited by power over airspeed. The second limit applied to a hover would sink a crow holding its place in a breeze, because the wind over its wings already counts as airspeed.

Starting values for the Royal Dragon give the scale. Its pool is about 1 030 and level flapping at cruise costs about 240 a kilometre in still air, so a full pool carries it about 4 kilometres, or raises it about 1 000 metres. Over the ground, a kilometre upwind costs about two and a half times one downwind in the default wind of 6 metres a second. Everything beyond that distance comes from descents, rising air, and rest. Small birds need pools out of proportion to their size: a crow circling at about 2 stamina a second wants 300, not a person's 100, to stay up for over a minute and still choose where it lands.

Exhaustion aloft means the riding layer's stamina pool is empty: an exhausted flyer cannot climb or hold level flight, but it still turns, glides, dives, and lands, and it begins the forced landing of [section 4.3](#43-landing), trading height for distance in a glide to the nearest acceptable ground.

Headwind costs more because a flyer holds its airspeed: at the same wingbeat it covers less ground, so the cost per kilometre over the ground rises even though the cost per second barely changes. That falls out of the model without a special case. The riding layer's stamina pool takes the charges, and the cosmetic tells — the rhythm of the wingbeats, laboured breathing, sinking between strokes — are driven on clients from the replicated stamina fraction, by the flight solve of [Procedural Animation (Technical)](<Procedural-animation (Technical).md#4-the-flight-solve>), which shapes the wings, spine, and tail from this model's values and the wind field of section 6.

### 5.2 The Dive-to-Glide Curve

Every way down is one continuous range. The rules choose `WingFold` in each step from the slope the rider asks for, the airspeed, and the height, so a flyer passes from a flat glide to a plunge and back within one descent, and a look that wanders by a few degrees changes the wings and not the smoothness of the path. Speed gained on the way down is never braked away unless the flyer is landing.

Coming out of a descent is a turn in the vertical plane. At airspeed `v` and load factor `n` its radius is `r = v² / (g (n − 1))`. Gravity keeps adding speed until the path is level, and the radius grows with the square of that speed, so the height a curve costs has to be computed from the speed it will reach. From an entry at airspeed `v` and an angle `γ` below the horizon, with drag left out, that gives

```
H = (v² / 2g) · (exp(2 (1 − cos γ) / (n − 1)) − 1)
```

Drag only makes the true loss smaller, so the figure is a safe upper bound. A light flyer loses little more than the plain `r (1 − cos γ)`. A heavy one loses far more: a Highland Dragon with a comfort factor of 1,8, entering at 56 metres a second and 60 degrees, reaches 76 on the steep part of the curve and loses 329 metres where the plain formula gives 200, and a Royal Dragon at 2,5 loses 100 where it gives 82. Faster dives and heavier loads therefore need more room, exactly as the specification says.

The rider shapes the curve by how fast they raise the look, and the movement rules grade the result:

- **Clean.** At or below `ComfortLoadFactor` the turn costs only ordinary drag, and the flyer comes out level with most of its speed, well above best glide speed. The glide then spends that surplus speed before it starts spending height.
- **Too sharp.** A look torn upward asks for up to `MaxLoadFactor`. Above the comfort factor `OverloadDrag` takes energy in proportion to the excess, at every speed. The extra term is needed because induced drag alone barely shows in a fast dive, where a short hard curve loses no more than a long gentle one. `WingStrain` gains 1 a second for each g above comfort and eases at 0,1 a second.
- **Too early.** The physics turns the speed back into height the flyer already had, which costs nothing but gains nothing.

When `WingStrain` reaches `WingStrainLimit`, the flyer takes a wound in the wing through [Health and Wounds (Technical)](<Health-and-wounds (Technical).md>). Until it has been treated and has rested, its full power is lower, it flies no curve above the comfort factor except to save its life, and its stamina drains faster. A grave wound begins a forced landing.

Crosswind and gust samples apply sideways during a descent, so a dive near cliffs drifts off its line, and turbulence widens the room the next section demands.

### 5.3 The Safe Descent

In every step `Instinct::Apply` traces the ground, the trees, and the water along the path, computes the height `H` of the curve that would bring the flyer level from here at its comfort factor, and multiplies it by the bond-derived margin. The flyer goes down only as steeply and for as long as that leaves room beneath it, and begins the curve by itself when the room is used up. Nothing is ever refused for being too low, because the depth of a descent follows from the height: from 25 metres it is a shallow swoop and from 300 a plunge. A Royal Dragon at 60 metres and 25 metres a second can fall at 45 degrees, begin its curve at about 35 metres, and come out near 8 metres at 35 to 40 metres a second. Over open ground a ridden dragon may fly as low as its wings leave room for, 8 metres or less, following the ground and lifting over what comes.

A weak bond gives a large margin and an early, high curve, a strong bond a margin close to 1 and a low, late one. The margin never reaches 1, so no flyer dives into the ground whatever its rider asks. When a gust, a turn, or something in the way leaves less room than the comfort curve needs, the flyer hauls round at `MaxLoadFactor`, which is always the over-sharp kind, so it lives and loses its glide. A turbulence term from the wind sample adds to the required height near cliffs.

**The stoop.** A wild flyer's stoop is the same range flown to its end, and it is planned whole before the wings fold, because folded wings give no lift to steer with. The creature's AI works out where a dive begun at this moment would bottom out, wind included, and begins it only when that point is the prey, the ground along the line stays below the height of the pass for 400 metres beyond it, and the pull-out is already accounted for. It breaks off a stoop whose run-out closes. The run-in is long, about 800 metres of circle for a Royal Dragon and three turning radii of straight flight for a Highland Dragon, since a body that is still banking when it dives curves wide of its mark. Planned that way a Royal Dragon passes within 10 metres of a standing deer from any side, and a Highland Dragon can stoop from as low as 120 metres. A creature keeps following prey it has chosen even when it has climbed beyond the range at which it could have noticed it.

### 5.4 Manoeuvres

Aerobatics are data. A `UFlightManoeuvre` is a list of phases, each with a roll mode, a load factor, a wing fold, and a condition that ends it, and the `Manoeuvre` sub-mode flies the list inside the predicted move. Every winged species carries the whole set: the barrel roll, the loop, the half-loop with a half-roll at its top, the split-S that reverses out of the bottom, and the wingover.

- **Programmes belong to the species.** A programme that suits a crow costs a dragon hundreds of metres, because at 60 degrees of roll a second, or 20, a phase at 1 g lasts long enough to sink far. Each species therefore has its own versions, with the roll phases timed to its `RollRateDegS` and the load factor carrying the body through them. Flown on a crow's programme, a Royal Dragon loses about 160 metres in a barrel roll and 170 in a wingover, and a Highland Dragon 300 in a wingover, which is the scale its own versions have to improve on.
- **A dry run comes first.** Before the first phase the rules fly the whole programme ahead on plain data, through to level flight again and not merely to its last phase, and compare the lowest point and the highest speed with the room and the species' limits. If it does not fit, a wild flyer does not begin it and a ridden one refuses with its tell.
- **Who asks.** A creature's AI requests a manoeuvre with a weight for its size and mood: small flyers often and freely, large ones to shake off a pursuer, to reverse onto one, or once in a while for no reason but the joy of it. A rider requests one through the intent, and the bond decides how readily the mount obliges.
- **The view.** The seat follows through the comfort filter of [Creature Riding (Technical)](<Creature-riding (Technical).md#13-presentation-in-first-person>), which can hold the horizon and scale the roll.

### 5.5 Narrow Passes

A gap narrower than the wingspan is flown as a `Glide` with the wings drawn in, on a plan made before the flyer commits, as a stoop is. `Instinct::Apply` makes the plan inside the predicted move. It needs only the flyer's state, sweeps against the terrain and structures, and two replicated values, so the owning client reaches the same decision as the server.

**Finding the gap.** When the sweep of the spread wings along the path is blocked, a second sweep is made with the body alone, `FoldedSpanM` wide and as high as the body with its rider. It is tried on the path and on a few lines to either side that the flyer can still reach. If one comes through, the passage runs from where the spread sweep is first blocked to where it is free again. If none does, or no free air appears within the look-ahead, there is no gap, and the avoidance of [section 3.3](#33-steering-through-the-air) turns the flyer away.

**Judging it.** The rules fly the passage ahead on plain data, with the dry run that [manoeuvres](#54-manoeuvres) use. The wings close over `FoldTimeS` before the mouth and stay closed for the length of the passage plus `BodyLengthM`, then open over the same time. While they are closed the flyer follows a falling arc with the drag of the fold, and the sweep follows that arc and not the straight line. A few entries are tried, from a slight rise to a steep descent, with a dive ahead of the mouth when there is height for one and with the smallest `WingFold` that fits the width. An entry passes when all of these hold:

- the body clears both sides, the floor, and any roof along the arc, with the margin added;
- the height `H` of the curve in [section 5.2](#52-the-dive-to-glide-curve), taken from the speed and angle at the exit and multiplied by the bond margin of [section 5.3](#53-the-safe-descent), is free below the point where the wings are open again;
- there is room beyond the exit to turn or climb away from whatever stands there.

The cheapest entry that passes is flown. These figures for a Royal Dragon in a passage 30 metres long, reckoned from the energy model with a fold time of 0,4 seconds and not yet flown, show how speed and height replace each other:

| Entry | Height at the exit against the mouth | Further height to come level |
|---|---|---|
| 25 m/s, level | 34 metres lower | 26 metres |
| 35 m/s, level | 21 metres lower | 12 metres |
| 45 m/s, level | 15 metres lower | 8 metres |
| 45 m/s, rising at 10 degrees | about the same, after an arc 4 metres high | 2 metres |

A [Highland Dragon](Creatures/Highland-dragon.md), with a longer body, a fold time of about a second, and a comfort factor of 1,8, needs nearly 100 metres of height for the same passage at 45 metres a second in level entry.

**Committing or turning away.** The last moment to decide lies one evasive turn before the mouth: the distance flown while the flyer rolls into its bank at `RollRateDegS`, plus the radius of a turn at `ComfortLoadFactor`. The look-ahead is always longer than that. Without a passing entry by then the flyer turns away and keeps its side in `AvoidSide`. With one it stores the plan in `FFlightState::Gap` and holds to it, so it does not waver at the mouth. It goes on checking the plan until the wings begin to close and turns away if the gap is no longer free. After that there is no way back, and anything that enters the passage is met as an [impact](#34-touching-things-in-the-air).

**Character and situation.** Two values decide whether a flyer takes a gap that it could clear, and the creature's AI sets both. The first is the margin on the width and the arc. The animal's own character gives its resting value, narrow for a bold flyer and wide for a cautious one, being hunted or in pursuit narrows it further, and for a ridden flyer the bond scales it. It is replicated to the owning client as a quantised value beside the margin of the safe descent, and like that one it never reaches zero. The second is the appeal of the passage, weighed against the cost of flying over or around. The time it saves counts for more with an impatient animal, and a thrill-seeker adds a value for the passage itself, so it goes through with no need at all and now and then heads for a gap that is not on its way. It is replicated in the same way. A wild flyer's AI steers for such a gap as it would for any other goal. Under a rider, a look into the gap is reason enough to take it, and the margin alone decides; a ridden flyer seeks a gap of its own accord only as one of the small liberties of [Flight](Flight.md#reading-the-rider-in-the-air), under the same limits.

## 6. The Wind Field

`UWindFieldSubsystem`, its layers, and how clients draw it are defined in [Wind (Technical)](<Wind (Technical).md#2-the-wind-field>). Flight reads the base field only, through `SampleBase`, so a flyer's own downwash never acts on it and the owning client's prediction never depends on another creature's wake ([Wind (Technical)](<Wind (Technical).md#22-who-samples-what>)). The base field already includes the turbulence of convective and storm cloud.

Every flight step samples the field once at the flyer's position; the wing-rig does the same. Crosswind drift follows from airspeed-plus-wind integration without extra rules. While the rider is steering, the mount's heading-hold crabs into the wind to keep its track, at the small cost of flying partly sideways; when the rider stops correcting, the mount holds its heading rather than its track and drifts. A leviathan treats the horizontal wind as force on a sail, as [section 11](#11-mana-borne-flight) describes. In return, flight supplies the wind system with each flyer's sub-mode, mass, wingspan, and airspeed, from which the downwash and wakes of [Wind (Technical)](<Wind (Technical).md#3-local-sources-from-flyers>) are derived.

## 7. Load, Weather, and Altitude

### 7.1 Load

A flyer's mass is its body plus everything the riding layer's tack-based inventory says it carries, rider included, plus any ice its wings have gathered in cloud ([Wind (Technical)](<Wind (Technical).md#63-cloud-in-play>)). Flight reads the total and uses it in four places: launch feasibility and run length ([section 4.1](#41-launch-feasibility)), the power that flight takes, the usable load factor of a curve, and stall speed, which also scales with the square root of the mass ratio. No separate cargo limit exists for flyers; light saddlebags are simply all a winged flyer can carry and still launch, and an overloaded flyer refuses through the launch check. A mana-borne flyer reads the mass of its deck instead, as [section 11.2](#112-the-mana-reserve) describes.

### 7.2 Weather

The weather state at the flyer's position carries a severity band. A winged flyer will not launch into weather above its `StormTolerance`, and the launch assessment reports the failure as weather for the refusal tell. Aloft, when severity crosses the flyer's tolerance, the creature's AI takes over and makes a forced landing at the nearest acceptable ground. Lightning, hail, and turbulence are not modelled separately for flight; they are what the severity band means, and the turbulence term in the wind field makes flying in rising weather visibly harder before it becomes impossible. Fog is a rendering and audio condition with no flight rule.

### 7.3 Altitude and Cold

Altitude feeds the exposure rules of [Survival](Survival.md#temperature-and-exposure). The flight component supplies two inputs to the survival temperature calculation: an altitude lapse that cools the air as height above the world datum grows, and the wind chill of the flyer's airspeed acting on a rider who is sitting still. Clothing and preparation then work as they do on a high pass. The species' `CeilingAltitudeM` is a hard limit in the movement rules: climb authority fades to nothing as the flyer nears it. The [Floating Islands](Biomes/Floating-islands.md) hang between about 500 metres and 3 kilometres above the land, so a flyer's ceiling and its climb from a full pool together decide which of them it can reach.

## 8. Breath

### 8.1 One Stat, Two Media

Breath is shared with [Survival](Survival.md#breath), and `UBreathComponent` implements it for every character and creature, underwater and in thin air alike. It is a server stat, replicated to the owning connection only, because the HUD shows it only to the player whose breath is draining.

```cpp
struct FBreathState
{
    float Fraction = 1.f;           // 1 = full
    bool bUnconscious = false;
};

// Each breathing aid carries the one medium it works in, so the two kinds of gear never mix.
struct FBreathModifiers
{
    float WaterFactor = 1.f;          // water-breathing gear, such as Mermaid-scale pieces; used only when submerged
    float ThinAirGearFactor = 1.f;    // the worn breathing mask; used only above the thin-air line
    float ThinAirDraughtFactor = 1.f; // an active alchemical draught, a timed effect; used only above the line
};

constexpr float MaxThinAirRelief = 3.f;   // reference value: the most any stack can slow the thin-air drain

float BreathRules::DrainPerSecond(const FBreathProfile& P, const FAirContext& Air, const FBreathModifiers& Mod)
{
    if (Air.bSubmerged)
    {
        return 1.f / (P.CapacitySeconds * Mod.WaterFactor);
    }
    const float Above = Air.AltitudeM - Air.ThinAirAltitudeM;     // the one world-level thin-air height
    if (Above <= 0.f)
    {
        return -P.RefillPerSecond;                                 // good air: refills
    }
    const float Severity = 1.f + Above / Air.ThinAirScaleM;        // faster the higher the climb
    const float Relief = FMath::Min(Mod.ThinAirGearFactor * Mod.ThinAirDraughtFactor, MaxThinAirRelief);
    return Severity / (P.CapacitySeconds * P.ThinAirTolerance * Relief);
}
```

Submersion comes from the swimming state the movement component already tracks in water. Thin air begins at one world-level altitude above the highest peaks and the floating islands, and drains faster with height. The altitude is a single world setting, `ThinAirAltitudeM`, 3 500 metres by default, with an override per server through [Server Settings](Server-settings.md). A server's value is clamped to stay above the highest terrain and the highest floating island, so no ground ever stands in thin air and nobody can black out on a ledge where they would never wake. No per-region threshold exists. Flying species carry a `ThinAirTolerance` far above a character's, which makes the rider fail first without any special rule.

The mask and the draught reach the stat as `FBreathModifiers`, read from the character's worn gear and active effects whenever either changes. The two thin-air factors multiply, so they stack, and the product is capped at `MaxThinAirRelief`. The cap is what keeps the ceiling: above the line the drain stays positive whatever is worn, so the aids lengthen the time a rider lasts and never turn the drain into a refill, and neither moves `ThinAirAltitudeM` or a species' `CeilingAltitudeM`. A gear item or draught declares its medium, and a factor outside its medium is ignored, so water-breathing gear does nothing in thin air. The warnings in the Survival specification — loud breathing, heartbeat, dulled sound, draining colour, closing vision — are staged client effects driven from the replicated fraction. The thin air that only shortens a climber's stamina on the high passes is a stamina modifier in the survival layer, not breath.

### 8.2 Blackout and Waking

At zero the character or creature becomes unconscious. A rider who blacks out triggers the harness release of [section 10](#10-the-harness-and-falling) and falls. While falling, the drain function returns a refill once the body drops below the thin-air altitude, and consciousness returns when breath passes a wake threshold, so a rider who fell from high enough comes to with a few seconds of fall left. How many is set by the height of the line above the ground below: a body falls at about 40 metres a second and wakes within some 35 metres of crossing it, so 300 metres over a peak leaves about six seconds to open a wing-rig, and a valley far longer. The same rules apply to a creature.

The mount's own breath decides when it turns down. The creature's AI reads its breath fraction against a turn-down threshold derived from the bond: a strong bond lowers the threshold toward a floor, but the floor is fixed above zero, so a bond delays the turn and never prevents it. The floor is set per species so that the way down from its ceiling ends awake, about 30 per cent of its breath for the Royal and the Highland Dragon. The turn-down is a dive, which the rider feels as the mount taking over: gliding down to the line takes a Royal Dragon about ten minutes that it has no breath for, and diving under half a minute. The one exception is a mount in panic fleeing upward, whose fear state in the creature's AI suppresses the turn-down; that mount can black out, and an unconscious flyer leaves `MOVE_Custom` for ordinary falling and falls like any heavy body.

## 9. The Wing-Rig

A wing-rig is flown by the player character's own movement component, not a mount, in the `RigGlide` sub-mode. Opening it requires the rig equipped, both hands free, height above ground above a minimum, and a carried mass under the rig's limit. While it is open the character's weapon and spell abilities are blocked by a state tag, which is how the specification's "no weapon or spell aloft" is enforced.

The rig occupies an equipment place of its own, so it is worn beside a pack, and it refuses to open when the load exceeds half of what the body can carry.

It flies on the glide branch of the energy model, pitched by its flyer's view. A level view spends any surplus speed on a flat stretch and then rests in the best glide, 14 metres a second and four metres forward for every metre of height, so a flyer who does nothing still comes down safely. Looking down dives, to about 27 metres a second after three seconds, and pulling up afterwards gives part of that back, about 13 metres of height. The differences from a creature's glide are these:

- **No energy of its own.** The rig has no powered mode, and the upward part of the wind sample is cut to zero for it, so rising air neither lifts it nor holds it up. Wind changes its ground speed only. Every flight ends lower than it began.
- **The stall.** Below 9 metres a second, or when the pull is harder than the frame's lift allows at that speed, the rig stalls and keeps a quarter of its lift until it is back at 12 metres a second. That costs about 4 metres of height, and just above the ground it is a hard landing. With more lift left, a rig held at the stall would sink so slowly that stalling became the safest way down.
- **Opening costs height.** The fall has to be curved out: about 12 metres from a fall of 17 metres a second, 20 from 25, and 45 from 40. The least height at which a rig may be opened is therefore a last chance and not a safe one. A second press of jump in the air opens it, as its own action does.
- **Landing.** The touchdown is judged on the speed into the ground, as a creature's is. A flare that ends the sink lands softly, and the forward speed is run out on the feet. Along the ground there is a limit of its own, about 20 metres a second, above which the excess counts as a fall, so a dive cannot be ended on a level skim. Trees and water are resolved by the ordinary collision and swimming rules.
- **Effort.** Holding the frame costs about eight tenths of a per cent of the full stamina pool every second, so a rested character of ordinary build holds a glide for about two minutes. A flyer whose stamina runs out can no longer hold the frame, and the glide steepens into a fall under the ordinary falling rules until the pool has recovered enough to hold it again.

The figures are defaults that a server may override. Rain reduces the turn rate while the skin is wet, storm turbulence amplifies gusts beyond what a rig can hold, and the rig takes wear per minute aloft and per hard landing through the durability rules of [Crafting](Crafting.md). A rider unbuckling from a flyer with a rig on their back enters `RigGlide` with the flyer's airspeed.

## 10. The Harness and Falling

The flight saddle's harness is a small state machine on the rider's seat in the mount component.

| State | Entered by | Effect |
|---|---|---|
| Buckled | mounting a flyer | no manoeuvre unseats a conscious rider |
| Unbuckled | a deliberate, held input aloft | the rider leaves the seat and falls, or opens a rig |
| Released | the rider blacks out, the flyer dies, the harness fails, or a blow wins the [seat test](<Creature-riding (Technical).md#83-unhorsing>) | the rider leaves the seat unconscious or unprepared and falls |

Harness failure is tack failure: the harness is part of the flight saddle and wears under the riding layer's tack rules. On release the server detaches the rider from the seat socket, re-enables the rider's own movement in falling mode with the flyer's velocity, and bumps the membership version of the mount-and-rider transfer group as [Server Architecture (Technical)](<Server-architecture (Technical).md#72-preparation-cutover-and-group-state>) requires. A conscious rider with a rig can open it while height remains. Impact damage follows the ordinary fall rules, and a rider who dies leaves a corpse where they land under [Death and Loss](Death-and-loss.md). A flyer that dies aloft falls with its packs, which stay on the carcass for looting at the crash site. A flyer that has lost its rider, and does not catch them by [section 10.2](#102-the-catch), hands over to the riding guide's rider-lost behaviour, which decides by bond whether it stays near the body or heads home.

### 10.1 Logging Out and Disconnecting Aloft

A logout request is a server transaction, and it is refused whenever the character's flight state is anything but on the ground: the rider is seated on a flyer whose sub-mode is not `None`, or the character is in `RigGlide`, is falling after leaving a flyer, or is carried in its claws. The refusal is returned to the client as a notice, and the request is accepted only once the character is standing, in the walking or falling mode of the ground rules. A connection that drops instead is a disconnect, which the server cannot refuse. When the owning connection of a flying mount is lost, the server hands the mount to its AI controller with a forced-landing order, which runs the landing of [section 4.3](#43-landing) with the "can it leave" test dropped, and the buckled harness keeps the rider aboard. On touchdown the mount takes the standing command of an unsheltered mount, the rider is dismounted beside it by the dismount path of the riding guide, and the character becomes the sleeping body of [Death and Loss](Death-and-loss.md#logging-out). A rider who disconnects while falling is treated as unconscious, so a flyer that can make the catch takes them in its claws, and one already in the claws is carried on and set down as before. A disconnected wing-rig glider keeps `RigGlide` on its last heading with a level view, so it settles into the best glide and lands under the ordinary impact rules before the same sleeping state begins. An anchored leviathan's deck counts as a base for this rule: a character based on the deck of an anchored leviathan is not in flight and may log out as on any base.

### 10.2 The Catch

A living rider who leaves the seat aloft, `Unbuckled` or `Released`, becomes a target for their own flyer, as [Caught in the Air](Flight.md#caught-in-the-air) describes. The server runs the test when the seat is left and again while the fall lasts. It passes for a winged flyer whose species [cleverness](<Taming-and-control (Technical).md#21-species-data>) is at the level `Brilliant` and whose bond stands above the `Devoted` threshold of the [taming guide](<Taming-and-control (Technical).md#21-species-data>). The flyer must also be conscious, have no wound in the wing, not be fighting another creature, and hold breath and stamina enough for the pull-out and the climb away, since the dive itself costs it nothing.

- **The plan.** The dive is planned whole, as the stoop of [section 5.3](#53-the-safe-descent) is. The server predicts the rider's fall under the ordinary falling rules, wind included, and searches for the earliest point at which the flyer can be beneath the rider with the height of its own pull-out, at `MaxLoadFactor` and with the rider's mass aboard, still in hand. It prefers a point where the two fall at the same speed, and accepts one with a closing speed when the height leaves no room to match. Where there is no such point the flyer does not dive. Where one exists it cries out, folds its wings, and flies the plan, and it breaks off if the point closes: the way is blocked, a blow or a wound slows it, or the rider opens a rig.
- **The grasp.** The catch is open while the saddle is within the rider's reach and the pull-out still fits below. Where the speeds match, the flyer holds station beneath the rider for as long as that lasts; where they do not, the saddle passes through reach once. A conscious rider completes the catch with the mount action of the [riding guide](<Creature-riding (Technical).md#32-mounting-and-dismounting>), and nothing seats them without it. The client predicts the grasp, and the server grants it when its own positions, wound back by the rider's latency, had the saddle in reach. A press outside the window is spent, and a short recovery keeps a rider from hammering the key. When the window closes unused the flyer pulls out, and it flies a new plan if one still exists.
- **The blow.** The closing speed at the moment of the grasp is judged by the ordinary impact rules, so a catch at matched speed costs nothing, a hasty one hurts, and a very poor one can kill.
- **The seat.** A rider whose grasp lands goes back to the seat through the mounting path and is `Buckled` again.
- **The claws.** An unconscious rider is taken in the claws, attached to a socket on the hind feet. The flyer carries them to the nearest place that passes [section 4.3](#43-landing), hovers or slows just above it, lets them down, and lands beside them. A rider who wakes on the way stays in the claws until then. One who wakes while still falling can reach for the saddle like anyone else.
- **The network.** The meeting point is chosen by the server and announced ahead to both bodies' owners, since the rider's client predicts its own fall. The rider left the transfer group with the seat and joins it again at the catch, in the saddle or in the claws.

## 11. Mana-Borne Flight

### 11.1 Movement

The [Flying Leviathan](Creatures/Flying-leviathan.md) uses only `ManaDrift` and `ManaSurge`. Neither has launch, landing, stall, or dive branches; lift is not a function of airspeed, so the leviathan can hover at zero airspeed. Its turn rate and acceleration are low and its momentum large, so a pilot's heading intent produces a wide, ship-like turn. The surge is the bestiary entry's short burst, available while the reserve allows. The pilot steers from the steering station that the riding guide defines for [colossal mounts](<Creature-riding (Technical).md#33-colossal-mounts>), so the station's intent feeds the same drift and surge branches. Players walk on the deck as on any moving base: the Character Movement Component's based movement keeps a character standing on a moving actor and carries the base in its replicated movement. Deck occupants and the built base join the leviathan's transfer group across a region handoff, with the base's pieces and stored contents in its membership list, as the server guide's [structure persistence](<Server-architecture (Technical).md#85-structure-persistence>) sets out.

### 11.2 The Mana Reserve

```cpp
struct FManaReserve
{
    float Current = 0.f;
    float Capacity = 0.f;            // grows with the creature; see the bestiary entry
};

float ManaRules::DrainPerSecond(const UManaFlyerData& S, const FManaFlightInputs& In)
{
    return In.ClimbRateMs * S.CostPerClimbMetre
         + (In.bSurging ? S.SurgeCostPerSecond : 0.f)
         + In.HeldCrosswindMs * S.HoldLineCostPerMs           // only while holding a line against the wind
         + In.DeckMassTonnes * S.CostPerTonneSecond;          // every tonne aboard, every second it flies
}

float ManaRules::RefillPerSecond(const UManaFlyerData& S, float LeylineIntensity)
{
    return S.BaseRefill + LeylineIntensity * S.LeylineRefill;     // mana-poor country refills only slowly
}
```

The unhurried drift itself costs nothing; everything beyond it draws on the reserve. The deck's mass is the carried weight of the creature-borne base, which [Building System (Technical)](<Building-system (Technical).md>) keeps as `FBaseRecord::CarriedWeightKg` — every piece plus the contents of its containers. Flight reads it through `UBuildingQuerySubsystem::GetCarriedWeightKg(BaseId)` and refreshes its cached value whenever `OnCarriedWeightChanged(BaseId, NewWeightKg)` fires. The building system counts kilograms; the drain term takes tonnes, so `DeckMassTonnes = GetCarriedWeightKg(BaseId) / 1000.f`, the only place the conversion happens. Every wall built changes the drain without the flight layer knowing about pieces. `ULeylineFieldSubsystem` samples leyline intensity at a position from the world's leyline network, a set of splines whose strength falls off with distance and which shift over time; the same sampler drives the leviathan's migration steering, which follows the strongest flows.

The reserve sets what the leviathan can do. Its ceiling is a function of the reserve fraction, highest when full and above any winged flyer's. A drained leviathan cannot climb or surge and sinks to a low drift height above terrain set in its species data; an adult's lift has a floor and never fails. A calf's lift depends on the floating islands' mana field instead of its own crystals, so outside the islands' biome volume it has no lift and dies, as the bestiary entry describes; its AI keeps it inside. The reserve is replicated as a quantised fraction that drives the crystals' emissive brightness, the pulse rate, and the pitch of the song, which is how a pilot reads it without a gauge.

### 11.3 Wind, Weather, and Thin Air

The horizontal wind acts on the leviathan as force on a large sail area, so a strong headwind can hold it nearly still over the ground. Holding a line against a crosswind is an active choice that spends mana through the hold-line term; otherwise it drifts. In severe weather it either climbs above the storm band, at the climb cost, or rides it out, which applies a storm drain and sends rolling motion through the deck that its occupants feel as unsteady footing. Its breath profile carries a very large `ThinAirTolerance`, so everyone aboard blacks out long before it does. A passenger who blacks out stays based on the deck and collapses there. A pilot who blacks out stops supplying intent, and the creature's AI resumes its own drift.

### 11.4 Anchoring While the Keeper Is Away

Before logging out, the keeper anchors the leviathan at a point on a leyline. The anchor is a persisted record — leviathan id, anchor point, keeper, and anchor time — and the leviathan circles the point while its reserve refills. The keeper is the bond's owner; any member of the owner's guild may board and pilot the anchored leviathan under the guild test of [Taming and Control (Technical)](<Taming-and-control (Technical).md#65-guild-sharing-and-non-transferable-bonds>), and the bond never passes to another guild. Away from players it is not simulated: like a settlement resident in the [Settlement Generation guide](<Settlement-generation (Technical).md>), its position is derived on demand from the anchor and the clock, and it becomes a full actor when a player comes into relevance range. Flight reports the anchored state to `UBondComponent`, and whether the bond holds is the taming layer's elapsed-time catch-up over the deck troughs. Once the troughs run dry and the bond frays far enough, the taming layer writes the slip time onto the anchor record, and from then on the derived position follows the leviathan's migration from that moment, carrying its base.

### 11.5 The Raid Climb

The bestiary entry sets the rule that when the threat is on its own back, running cannot shake it and the leviathan climbs ([Flying Leviathan](Creatures/Flying-leviathan.md)). The deck condition is therefore the trigger: when the leviathan is harmed by someone standing on its own deck, the creature's AI enters a defensive climb: flight climbs at the best rate the reserve allows toward its current ceiling and holds there while the threat lasts. Anyone aboard runs out of breath and collapses on the deck, later than a character who wears a breathing mask or has drunk a draught ([section 8.1](#81-one-stat-two-media)). The climb holds only while a threat exists, and the AI computes the threat set each tick from characters aboard who are conscious and have harmed the creature within a short window; an unconscious body is never in the set. When the set has been empty for `RaidHoldSeconds`, a reference value of 60 seconds, the AI ends the climb and descends toward its drift height, the drain function returns a refill below the thin-air line, and the raiders wake aboard once their breath passes the wake threshold. Looting the deck does not trigger the climb; only harming the creature does.

### 11.6 Boarding and Leaving

A leviathan drifts at heights no ladder reaches, and the design adds no boarding mechanism of its own. Each way aboard is ordinary movement onto the deck, handled by systems that already exist:

- **Climbing across.** From high ground that the leviathan drifts past, a character climbs or jumps across the gap. Landing on the deck's collision, the Character Movement Component finds the floor and its based movement takes over, exactly as for any character stepping onto a moving platform.
- **Flying over.** A rider on their own mount lands on the deck under the landing validation of [section 4.3](#43-landing), which accepts the deck's building surfaces as in [section 12](#12-air-conflict-hooks), and the mount then stands on the deck as a based actor.
- **Gliding down.** A character on a wing-rig ([section 9](#9-the-wing-rig)) steers onto the deck and touches down as it would on any ground, under the landing rule of [section 9](#9-the-wing-rig).

Leaving mirrors this. A character walks off the deck edge and falls, opens a wing-rig while height remains, or mounts a flyer waiting on the deck and takes off from it. The only flight-specific rule is that the leviathan's own velocity carries over to anyone who leaves, as it does for a rider unbuckling from a winged flyer. Whether leaving and joining the deck changes a character's transfer-group membership is part of the pending backlog item named in [section 11.1](#111-movement).

## 12. Air Conflict Hooks

Flight supplies data to combat systems rather than resolving fights itself.

- **Dive strike.** At impact the flight component passes the flyer's speed and mass to the riding guide's mounted-combat hook, which resolves it as a charge. The flyer leaves the strike at the bottom of its curve, usually slow and low.
- **Dive tells.** The replicated wing fold and airspeed drive the roar of air over folded wings, loudest ahead of the flyer, so a target hears it coming. The growing shadow is ordinary lighting.
- **Dropped objects.** An item released from the saddle or the deck becomes a projectile with the flyer's velocity. No throw counter exists: items carry mass, and a winged flyer's launch limit already holds it to a few heavy objects per flight.
- **Air assault.** Landing validation accepts building surfaces — wall tops, yards — when a ground trace lands on the structure and `HasClearance` on `UBuildingQuerySubsystem` confirms room for the body, so a flyer can set riders down inside a base. Defences against flyers are ordinary building pieces in the building guide.
- **Safe cities.** The guarded area of a safe city in [Conflict and PvP](Conflict-and-pvp.md#safe-cities-and-the-reach-of-the-guard) is tested as a vertical column over its ground footprint, so its law reaches the sky.
- **Dragon's breath.** A [Royal Dragon](Creatures/Royal-dragon.md)'s fire is a creature ability owned by the creature's AI and combat, aimed by its rider's attack intent like any mount's attack.

## 13. Relevance, Handoff, and the View

**Relevance.** Flyers use the flying-movement factor of the adaptive cull distance in [Server Architecture (Technical)](<Server-architecture (Technical).md#54-adaptive-velocity-aware-cull-distance>), which implements [Dynamic Culling and Render Distance](Dynamic-culling-and-render-distance.md). The leviathan takes the world-boss baseline radius; a gliding character takes the flying factor while its rig is open. A flyer also carries an [AI Perception](https://dev.epicgames.com/documentation/unreal-engine/ai-perception-in-unreal-engine) stimulus source, so the [Birds](Creatures/Birds.md) below register it and lift, marking its track.

**Handoff.** Rider and mount cross a region boundary as one transfer group, and a fast dive or a fall is admitted under the swept-bounds rules for flight and forced displacement in the server guide's section on unavailable destinations. A rider who unbuckles leaves the group before the next handoff check.

**The view.** Nothing in the flight layer adds a marker, label, or map to the HUD. Flight uses the engine's [first-person rendering](https://dev.epicgames.com/documentation/unreal-engine/first-person-rendering) like the rest of the game. The motion comfort options of [Accessibility](Accessibility.md) are implemented once, as a client-side filter on the seat's transform, in [Creature Riding (Technical)](<Creature-riding (Technical).md#13-presentation-in-first-person>), and they apply to a flyer's seat without change.

## 14. Persistence

Few flight-related facts are written to the world database. The leviathan's mana reserve and its anchor record are persisted with the creature, so a restart reproduces an anchored leviathan in its circle with its reserve. Wing-rig and harness wear are item durability, stored with the item. A wing wound is stored with the creature like any other wound. Everything else — sub-mode, airspeed, wing fold, strain, breath — is transient and travels only in the movement state of a region handoff or a crash-recovery snapshot, as the server guide's payload already covers.

## 15. Design Validation Cases

Prototyping should demonstrate each of the following before the system is considered sound:

| Scenario | Expected outcome |
|---|---|
| A Royal Dragon with an empty saddle, then loaded to near its take-off limit | It springs from a standstill when empty; laden, it takes a few running strides; past its limit it refuses with its refusal tell |
| A run-up flyer launching in a forest clearing, then on an open meadow into and with the wind | The clearing fails strip validation and the mount balks; on the meadow the run is measurably shorter into the wind |
| A run-up flyer asked to land in a clearing it could not leave | The mount refuses the spot; exhausted, it lands there anyway |
| The same dive pulled out cleanly, too sharply, and left to instinct | The clean pull-out enters a long glide; the other two come out slower at every entry speed and add wing strain |
| A weakly and a strongly bonded flyer in an identical dive | The weak bond pulls out higher, neither reaches the ground, and the owning client predicts both without a correction |
| A round trip under a steady prevailing wind; a sunlit Mesa ridge by day and by night | The downwind leg costs clearly less stamina; the ridge holds a flyer up by day and lets it sink at night |
| A rider who climbs past their breath tells on a strongly bonded mount | A mount able to make the catch dives after the rider at once. Without one, the rider falls and wakes in thicker air in time to open a rig if the fall is long enough, and the mount turns down before its own breath runs out |
| A rider looks down by 10, 20, 45, and 80 degrees from every height between 15 and 400 metres | The flyer goes down at once, without a refusal or a step in the path or the wing fold, and comes out level above its clearance |
| A Royal Dragon brushes a tower top at 5 metres a second into the surface, then strikes it at 8, both at 150 metres | It slides and flies on; then it is hurt, drops, and catches itself well above the ground, and the rider never leaves the saddle |
| A tired dragon asked to land from 60 metres, by a word and by flying up to a ledge | It stands within 15 seconds, and the rider is told that the landing has begun |
| A rider with a strong bond to a rested Royal Dragon leaps at 600 metres, then at 60 | It draws level under the first, and climbs away with the rider in the seat once they reach for the saddle in time; it does not dive for the second |
| The same rider presses too early, or not at all | They stay out of the saddle; the flyer pulls out and tries again only while a new plan fits the height left |
| A rider faints in thin air on the same dragon | It carries them down in its claws and lands at the nearest place that will take it |
| A flyer drives its wings past the strain limit | It takes a wing wound, climbs weaker and refuses hard curves until treated, and a grave wound brings it down |
| A Royal Dragon asked for a barrel roll at 400 metres and again at 60 | It flies the first and ends level; it refuses the second with its tell |
| A flyer turning away from a cliff near its end, at two speeds and every bank | It keeps the side it chose and never meets the face |
| A Royal Dragon led at a cleft 12 metres wide and 30 long: at 45 metres a second, at cruise with 100 metres of depth below, and at cruise low over the floor | It shoots through the first with its wings shut; it dives through the second and comes out faster; it turns away from the third early and gently |
| The same cleft for a bold, an impatient, and a cautious wild dragon, none of them in danger, then for the cautious one while it is hunted, and a cleft narrower than the folded body for all | The bold one goes through for its own sake, the impatient one when it is the shorter way, and the cautious one goes over until it is hunted; none tries the narrower cleft |
| A gliding dragon watched by a client whose updates arrive up to 200 milliseconds late | It slows and hurries a little, and never jumps or stutters in a roll |
| A wing-rig in strong ridge lift | It cannot hold its height or rise; only its ground speed changes |
| A wing-rig flown level at 14 metres a second, dived and pulled up, and landed with and without a flare | The first holds four to one; the second regains part of its height; the flared landing is soft, the other hurts |
| A leviathan with a light deck and with a heavy fortress | The heavy one drains its reserve at cruise, surges for less time, and reaches a lower ceiling |
| A rider asks to log out at cruising height, then loses their connection there | The logout is refused with a notice; the disconnect brings a forced landing, and the rider ends asleep beside an unsheltered mount |
| Raiders knocked senseless on a climbing leviathan, with and without a conscious one among them | With none conscious the hold timer runs out, the leviathan descends, and they wake aboard; a conscious raider who keeps harming it holds the climb |
| A rider in a mask who has drunk a draught, against an unprepared rider, climbing together | The prepared rider lasts longer above the line; neither changes the line or the ceiling, and the drain never turns into a refill |
| An anchored leviathan whose troughs run dry during a week away, and one across a server restart | The first is found along its migration path from the slip time with its base aboard; the second reappears circling its anchor with the same reserve |

## 16. Further Reading

- [Understanding Networked Movement in the Character Movement Component](https://dev.epicgames.com/documentation/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine)
- [Comparing Mover and the Character Movement Component](https://dev.epicgames.com/documentation/unreal-engine/comparing-mover-and-character-movement-component-in-unreal-engine)
- [Mover in Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/mover-in-unreal-engine)
- [UMovementComponent::SafeMoveUpdatedComponent](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UMovementComponent/SafeMoveUpdatedComponent)
- [Traces in Unreal Engine — Overview](https://dev.epicgames.com/documentation/unreal-engine/traces-in-unreal-engine---overview)
- [Physical Materials in Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/physical-materials-in-unreal-engine)
- [Environment Query System](https://dev.epicgames.com/documentation/unreal-engine/environment-query-system-in-unreal-engine)
- [AI Perception](https://dev.epicgames.com/documentation/unreal-engine/ai-perception-in-unreal-engine)
- [Navigation System](https://dev.epicgames.com/documentation/unreal-engine/navigation-system-in-unreal-engine)
- [First Person Rendering](https://dev.epicgames.com/documentation/unreal-engine/first-person-rendering)
- [Unreal Engine 5.8 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes)

## Continue Reading

Continue with the [Flight specification](Flight.md) this guide implements and [Creature Riding (Technical)](<Creature-riding (Technical).md>) for the mount architecture it builds on. [Wind (Technical)](<Wind (Technical).md>) owns the wind field every flight step samples. [Taming and Control (Technical)](<Taming-and-control (Technical).md>) owns the bond and the creature's AI that flight defers to, [Procedural Animation (Technical)](<Procedural-animation (Technical).md>) owns the pose a flyer takes from this model, [Building System (Technical)](<Building-system (Technical).md>) owns the leviathan's deck and the spatial queries landing uses, and [Server Architecture (Technical)](<Server-architecture (Technical).md>) owns relevance, transfer groups, and persistence.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
