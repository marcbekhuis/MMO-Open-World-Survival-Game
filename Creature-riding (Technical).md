# Creature Riding in Unreal Engine 5

A technical design and implementation research guide based on the [Creature Riding specification](Creature-riding.md).

## Research Baseline

This guide follows the same Unreal Engine 5.9 baseline as [Server Architecture (Technical)](<Server-architecture (Technical).md>). Engine facts were checked against Epic's 5.8 documentation on 11 October 2026, and each is linked where it is first used. Epic publishes no sample, guide, or API for mounts and riders, so the mount-and-rider arrangement below is this project's own design built from documented parts. The code is an implementation sketch: it shows the shape of the data and the order of the logic, and every API call needs validating against the engine version in use before it becomes production code.

The same migration boundary applies as in the server guide. Everything the specification decides — a mount's bond-gated willingness, its fear, its gaits and stamina, what its tack lets it carry, what it does when its rider dies, and the terms of a hired horse — is plain data and plain rules, specified independently of Unreal actors. Unreal is the integration layer: it reads the rider's input, moves the creature's body, animates it, and replicates the result. That layer can be replaced, including the movement component itself as section 2 describes, without changing a stored mount or a single rule.

Four companion guides share this architecture. [Movement (Technical)](<Movement (Technical).md>) owns the walking body every mount is built on: its gaits, stamina, momentum, ground, and noise. [Taming and Control (Technical)](<Taming-and-control (Technical).md>) owns the bond, the creature's needs, and the creature's AI, which this guide calls whenever the mount has to judge or act for itself. [Flight (Technical)](<Flight (Technical).md>) builds flying on the movement baseline and intent layer set out here. [Building System (Technical)](<Building-system (Technical).md>) owns the saddle structures and decks of colossal mounts and the shelters a mount returns to.

---

## Table of Contents

1. [Pipeline Overview](#1-pipeline-overview)
2. [Movement Baseline: Character Movement Now, Mover Later](#2-movement-baseline-character-movement-now-mover-later)
3. [Mount and Rider Architecture](#3-mount-and-rider-architecture)
4. [Rider Intent and Creature Execution](#4-rider-intent-and-creature-execution)
5. [Gaits, Stamina, and Ground](#5-gaits-stamina-and-ground)
6. [Fear, Refusal, and Tells](#6-fear-refusal-and-tells)
7. [Tack, Load, and Care](#7-tack-load-and-care)
8. [Mounted Combat Hooks](#8-mounted-combat-hooks)
9. [When the Rider Falls or Leaves](#9-when-the-rider-falls-or-leaves)
10. [Hired Horses](#10-hired-horses)
11. [Calling and Leaving a Mount](#11-calling-and-leaving-a-mount)
12. [Networking, Prediction, and Persistence](#12-networking-prediction-and-persistence)
13. [Presentation in First Person](#13-presentation-in-first-person)
14. [Design Validation Cases](#14-design-validation-cases)
15. [Further Reading](#15-further-reading)

---

## 1. Pipeline Overview

Riding splits into what the rider asks for and what the creature does about it. The rider's client turns input into a small intent record, the server decides whether the creature is willing, and the creature's own movement logic turns a willing intent into footsteps.

```
Rider's client                        Server (authoritative)                        Everyone
--------------                        ----------------------                        --------
Enhanced Input ─► FRiderIntent ──┬──► UMountComponent
 (Riding context)  (heading, reins,│      bond band ◄── UBondComponent
                    actions)       │      fear      ◄── awareness component (Taming 7.3)
                                   │      refusal check ── unwilling ─► tell, then refuse or bolt
                                   │           │
                                   │      mount rule state (gait cap, drift, override) ── announced ahead
                                   ▼           ▼
          Predicted move: steering solve + ULocomotionMovementComponent (walking) ─► simulated proxies,
          (the same function runs on client and server)                          ghosts in neighbour regions
```

One division of authority carries the design. What the creature decides from its own judgement — fear, refusal, bolting, the want it drifts toward — is decided only on the server and reaches the rider's client as replicated state, announced for a moment that still lies ahead (section 12.1). What follows deterministically from the intent and the ground — heading, gait speed, footing around a rock — runs inside the predicted move on both machines, so the reins answer at once.

## 2. Movement Baseline: Character Movement Now, Mover Later

This section is the project's movement decision. [Flight (Technical)](<Flight (Technical).md>) builds on it rather than restating it.

### 2.1 The Decision

Creatures and riders move with the [Character Movement Component](https://dev.epicgames.com/documentation/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine) (CMC). Mounted gaits run in the ordinary walking mode, with speed, acceleration, and turn rate set from the mount's state on each move. Flight runs as `MOVE_Custom` sub-modes, whose physics the CMC hands entirely to the game through `PhysCustom`, with any extra predicted state carried in custom saved-move data.

Epic's [comparison of Mover and the Character Movement Component](https://dev.epicgames.com/documentation/unreal-engine/comparing-mover-and-character-movement-component-in-unreal-engine) calls the CMC battle-hardened and [Mover](https://dev.epicgames.com/documentation/unreal-engine/mover-in-unreal-engine) yet untested, and Mover remains Experimental in 5.9, rechecked on 11 December 2026, with Epic advising caution when shipping it. The CMC is the documented, proven path for client prediction, server correction, and replay, and the rest of the server design already assumes it. For a game whose first promise in the saddle is responsive control of a living animal over a network, that decides the baseline.

### 2.2 The Intent Layer and the Migration Path

Mover suits this game in the long run. Its movement modes are modular and can be added from plugins at runtime, its layered moves persist across mode changes, and its plugin already ships walking, falling, swimming, and several flying modes, with navigation-driven movement through `UNavMoverComponent` ([Mover features and concepts](https://dev.epicgames.com/documentation/unreal-engine/mover-features-and-concepts-in-unreal-engine), [Mover API](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/Mover)). Mover is therefore the documented migration path, and the code is arranged so that switching touches only the integration layer.

The boundary is the intent layer. Game rules never call the CMC. They read and write the rider's `FRiderIntent`, the mount's rule state held by `UMountComponent`, and a steering solve that turns the two into a desired velocity and facing for the step. The body is moved by the shared `ULocomotionMovementComponent` of [Movement (Technical)](<Movement (Technical).md>), the CMC subclass every walking body uses, so a mount's gaits, stamina, momentum, ground, and noise are the same model a player's and a wild creature's are. Riding needs no movement component of its own: a subclass would have to be chosen when the creature is made, long before anyone knows whether it will be ridden. Instead the shared component asks a driver, once in each move, what the body makes of the reins. `UMountComponent` is that driver on the ground, and `UFlightComponent` and the action slot plug in the same way. The component exposes the rider's current intent through `GetCurrentRiderIntent()`. On the ground the driver returns an `FMountSteeringResult`; in the air `UFlightComponent` produces the [flight guide's](<Flight (Technical).md>) `FFlightStep`. The shared component consumes both, and no game rule calls the CMC directly. Under Mover the same solve would feed a Mover input producer instead, and because Mover has no built-in input handling and no directly writable velocity, the component that consumes the result is exactly the part that changes.

```cpp
// The only contract between riding rules and the movement backend.
struct FMountSteeringResult
{
    FVector DesiredVelocity = FVector::ZeroVector;   // cm/s, world space
    float   DesiredYaw = 0.f;                        // degrees
    float   MaxAcceleration = 0.f;                   // from gait, load, and bond response
    uint8   CustomSubMode = 0;                       // 0 = ground; flight sub-modes owned by UFlightComponent
};

// Asked by the shared movement component during each move, on both machines.
class ILocomotionDriver
{
public:
    virtual FMountSteeringResult SolveMove(const FLocomotionState& Body, const FMountFloorInfo& Floor) const = 0;
    virtual bool SolveFlight(const FRiderIntent& Intent, float DeltaTime, FFlightStep& Out) { return false; }   // UFlightComponent only
    virtual void FinishFlightStep(const FFlightStep& Step, const FHitResult& Hit) {}
};
```

The switch is worth revisiting once Mover leaves Experimental and its networked rollback is proven at this game's entity counts. Flight is the likeliest trigger, because Mover's modular modes map naturally onto launch types and glide states.

## 3. Mount and Rider Architecture

### 3.1 Two Pawns, One Controller

A mount is a character in its own right: an `ACharacter` subclass with its own skeleton, capsule, and the shared movement component (section 2.2), carrying a `UMountComponent` for riding rules and a `UBondComponent` for its bond. The rider is the player's ordinary character. While riding, the player's controller possesses the mount through [`AController::Possess`](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/AController/Possess), which runs only on the server, so one controller drives one predicted movement component. The rider is attached to the mount's seat socket with its own movement disabled, and it keeps its health, inventory, equipment, hit detection, and animation: it is still the body that fights, aims, and dies.

Possessing the mount rather than relaying input through the rider is a judgement, not a documented engine pattern. It keeps prediction on a single movement component instead of reconciling two predicted bodies locked together. Its cost is that the creature's AI controller is unpossessed for the ride, so the creature's behaviour must keep running without owning the pawn: while mounted it runs in a ridden mode that takes the rider's intent as its goal, and on dismount the server re-possesses the pawn with the creature's AI controller. How that AI is hosted so it survives the change of controller is owned by [Taming and Control (Technical)](<Taming-and-control (Technical).md>).

```cpp
UCLASS()
class UMountDefinition : public UPrimaryDataAsset
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere) bool bRideable = true;                     // false for companions
    UPROPERTY(EditAnywhere) FName SeatSocket = "Seat";
    UPROPERTY(EditAnywhere) FGameplayTag TackFit;                       // Tack.Fit.Horse, Tack.Fit.Buffalo, ...
    UPROPERTY(EditAnywhere) float StrengthKg = 400.f;                   // load it bears before overload; see below for flyers. A Large Buffalo is set to a horse's value times the reference road factor (7.4), the load of a one-horse cart
    UPROPERTY(EditAnywhere) float WadingDepthCm = 120.f;                // deeper water triggers the refusal check
    UPROPERTY(EditAnywhere) EMountJump Jump = EMountJump::None;         // section 5.5
    UPROPERTY(EditAnywhere) TObjectPtr<ULocomotionProfile> Locomotion;  // section 5; the shared body model
    UPROPERTY(EditAnywhere) uint8 GrazeGait = 1;                        // the gait at which it can graze: the walk
    UPROPERTY(EditAnywhere) TObjectPtr<UMountTemperament> Temperament;  // section 6
    UPROPERTY(EditAnywhere) TObjectPtr<UFlightDefinition> Flight;       // null on the ground; see the flight guide
};
```

For flyers, `StrengthKg` governs what the mount carries on the ground, while the flight guide's `MaxTakeoffMassKg` governs what it can lift.

### 3.2 Mounting and Dismounting

Mounting is a server-validated transaction. The server checks that the creature is rideable — companions such as the [Wolf](Creatures/Wolf.md) and the [Four-Armed Monkey](Creatures/Four-armed-monkey.md) are not — that there is headroom over the seat for the rider, that it wears a bridle, that the rider is within reach, and that the bond accepts this rider: the owner, a member of the owner's guild, or the current hirer of a hired horse. The guild test is the taming guide's `CanUseCreature` ([section 6.5](<Taming-and-control (Technical).md#65-guild-sharing-and-non-transferable-bonds>)), resolved at the moment of mounting, so a character with no guild passes only for their own bonds and a bond never changes hands outside a guild. It then attaches the rider at the seat socket using [skeletal mesh sockets](https://dev.epicgames.com/documentation/unreal-engine/skeletal-mesh-sockets-in-unreal-engine), disables the rider's movement, switches possession, and registers the pair as a transfer group (section 12.4).

Dismounting reverses the order. The server finds a clear standing spot beside the mount, detaches the rider, restores its movement in walking or falling mode, re-possesses it, and hands the mount back to its AI under the last command it was given (section 11). Unhorsing (section 8.3) uses the same path without the search for a calm spot: the rider leaves with the mount's velocity plus an outward impulse and takes the fall.

### 3.3 Colossal Mounts

A [Titan Turtle](Creatures/Titan-turtle.md) or a [Flying Leviathan](Creatures/Flying-leviathan.md) is steered rather than ridden. A steering station in its saddle structure or deck, such as the chains that haul a turtle's head round, is an interactable that, while held, makes the holder's controller possess the creature exactly as in 3.1. Everyone else aboard walks on the structure as an ordinary character on a moving base, which the CMC already replicates through `ReplicatedBasedMovement`; Epic notes that replicated root motion bypasses the base, which matters for crew animations that use it. The structure, its piece budget, and its weight are owned by [Building System (Technical)](<Building-system (Technical).md>); riding reads that weight only as load, through `UBuildingQuerySubsystem::GetCarriedWeightKg(BaseId)` and the `OnCarriedWeightChanged(BaseId, NewWeightKg)` delegate that refreshes it.

## 4. Rider Intent and Creature Execution

### 4.1 The Intent Record

`FRiderIntent` is everything a rider can ask. It is small enough to travel in every saved move, and flight reads the same record rather than defining its own.

```cpp
UENUM()
enum class EGait : uint8 { Halt, Walk, Trot, Canter, Gallop };

UENUM(meta = (Bitflags))
enum class ERiderAction : uint8
{
    None   = 0,
    Attack = 1 << 0,   // the mount attacks with its own body (section 8.2)
    Charge = 1 << 1,   // couched weapon, commit to a run at the target
    Calm   = 1 << 2,   // held: settle a frightened or uneasy mount
    Brake  = 1 << 3,   // held: rein in; from a halt, back up; in the air, come to a hover
    Land   = 1 << 4,   // ask the flyer to come down where the rider looks
    Manoeuvre = 1 << 5,// ask the flyer for an aerobatic manoeuvre
    Jump   = 1 << 6,   // ask for a jump now, up to the mount's full effort (section 5.5)
    Breathe = 1 << 7,  // held: a mount with a breath pours it where the rider looks (section 8.2)
};

USTRUCT()
struct FRiderIntent
{
    GENERATED_BODY()

    uint16 DesiredYaw = 0;        // quantised heading from the view, 65536 steps per turn
    int8   PathPitch = 0;         // slope of path the view asks for, whole degrees, -90..90; read in the air only
    EGait  Gait = EGait::Walk;    // requested pace on the ground; the mount may cap it
    bool   bRideOn = false;       // the reins drive; released, the mount slows or glides
    int8   Climb = 0;             // -100..100, share of the species' strongest climb or descent
    int8   Side = 0;              // side keys: sidestep on the ground, bank in the air
    uint8  HelpShare = 255;       // the rider's mount-help setting, quantised; full by default
    uint8  Actions = 0;           // ERiderAction bits; held or edge-triggered per move
    uint8  ManoeuvreIndex = 0;    // which aerobatic manoeuvre; read with ERiderAction::Manoeuvre
};
```

The view steers. While the rider holds or has tapped the free-look key, `DesiredYaw` keeps the mount's last heading; on release the view eases back to it over 0,3 seconds and steers again only once it is there, so looking round never turns the mount. `bRideOn` carries the drive in both media. On the ground the mount rides on in the requested gait, and released it slows to a halt with part of its braking, while `Brake` uses all of it. In the air, ridden on it cruises, with the gallop it sprints, and let go it locks its wings and glides, so the pace there comes from the drive and not from a gait the species may not have. `PathPitch` sets the slope of the path, with a level band round the horizon that the flight component applies. A rider's climb and descent keys send only the two extremes and nought in `Climb`, and a creature flying itself sends anything between, so that it can settle on a height instead of hunting round it. There is no dive as an action. When the side keys bank a flyer the heading follows the mount, and the view goes round with it by the same angle, so the rider looks into the turn and flies straight on afterwards; with the view freed the keys steer while the rider looks about. The heading followed is the course over the ground while the flyer is ridden on and holding it, and the nose when it is let go, or a crosswind would keep it turning until it flew straight downwind.

[Enhanced Input](https://dev.epicgames.com/documentation/unreal-engine/enhanced-input-in-unreal-engine) handles the change of controls. On mounting, the client adds a Riding mapping context through `UEnhancedInputLocalPlayerSubsystem::AddMappingContext` and removes the on-foot movement context; dismounting reverses it, and a flyer adds its flight context on top. Epic documents that when several contexts map the same Input Action, the context with the highest priority is used and the others are ignored; the riding and flight contexts are still authored not to overlap, and the exact rules for input consumed by more than one action are a prototyping item. Combat input stays on the rider's own context, because the rider holds the weapon.

### 4.2 The Steering Solve

The steering solve is where the creature decides how to put its feet down. It runs inside every predicted move on both client and server, so it must be a pure function of the intent, the mount's replicated rule state, and world geometry both machines share.

```cpp
FMountSteeringResult SolveSteering(const FRiderIntent& Intent, const FMountRuleState& Rules,
                                   const FLocomotionState& BodyState, const FMountFloorInfo& Floor,
                                   const FMountProbe& Probe, const UMountDefinition& Def)
{
    if (Rules.Override != EMountOverride::None)            // bolt, refusal stop, wheel away
    {
        return SolveOverride(Rules, Floor, Probe, Def);    // the rider's intent is ignored outright
    }

    // Gait, load, ground, slope, and stamina limits come from the shared body model.
    const EGait Asked = Intent.bRideOn ? FMath::Min(Intent.Gait, Rules.GaitCap) : EGait::Halt;
    const FLocomotionIntent Body{ static_cast<uint8>(Asked), false };
    const FLocomotionStep Step = SolveLocomotion(Body, BodyState, Rules.Conditions, Floor.Ground,
                                                 *Def.Locomotion, GroundTable());

    float Yaw = DequantiseYaw(Intent.DesiredYaw);
    Yaw = BlendYaw(Yaw, Rules.DriftYaw, Rules.DriftWeight);  // a fraying bond drifts toward its own wants
    Yaw = AvoidSmallObstacles(Yaw, Probe);                   // stumps, sleeping dogs, rocks
    Yaw = GoRoundFire(Yaw, Probe, Rules.Courage);            // at the distance courage sets (6.2)
    Yaw = FollowEdge(Yaw, Probe);                            // a shallow approach runs along the drop

    float Speed = KeepToFirmGround(Step.MaxSpeedCmS, Probe); // checks at bog edges and soft ground
    Speed = StopAtWalls(Speed, Probe);                       // lethal drops and beams count as walls

    FMountSteeringResult Out;
    Out.DesiredYaw = Yaw;
    Out.DesiredVelocity = FRotator(0.f, Yaw, 0.f).Vector() * Speed;
    Out.MaxAcceleration = Step.AccelerationCmS2 * Rules.ResponseFactor;   // a weak bond answers late
    return Out;
}
```

Bond strength reaches the solve through values the server sets from the bond band. `ResponseFactor` scales acceleration and turn rate, so a fraying bond answers the reins late without adding any network delay. The mount turns toward `DesiredYaw` under the shared turn model of [section 4.1 of the movement guide](<Movement (Technical).md#41-turning>), with its species' turn-in-place rate, radius, and speed factor, so a galloping horse runs wide and a rider cannot haul it round on the spot. `DriftYaw` and `DriftWeight` bend the heading toward what the creature wants at that moment — pasture, home, or away from what it fears — so a mount drifts before it ever disobeys. The probe is a forward sweep against static geometry and nearby blocking actors. Static geometry agrees on both machines; a moving obstacle may cause a small correction, which is acceptable. It sweeps at the height of mount and rider together, so the mount stops before a beam that would strike its rider and goes round a tree whose boughs would. The collision capsule is left alone, because its size is not sent to other players and the feet, the wounds, and the blows are all measured from its centre. The wish of section 4.3 and the sidestep of `Side` enter the same solve.

The tell and the refusal belong to the server's check in section 6, which then sets an override that the following moves on both machines obey. The steering is the last line behind it: a drop that would kill the mount is a wall to the solve, on both machines and in the same move, so a lost packet or a slow server cannot cost the animal its life.

### 4.3 The Wish

Between the rider's orders and the mount's instincts lies the wish, what [A Mind Under the Saddle](Creature-riding.md#a-mind-under-the-saddle) describes: the mount's guess at what its rider is about. It is a pure function of the view, the reins, the mount's own state, and what is near, and it returns the likely wish and how sure the mount is of it.

```cpp
struct FRiderWish
{
    ERiderWish Kind = ERiderWish::None;   // the next step, a ford, a landing, a chase
    FVector    Target = FVector::ZeroVector;
    float      Sureness = 0.f;            // 0..1
};

FRiderWish ReadWish(const FRiderIntent& Intent, const FMountRuleState& Rules,
                    const FLocomotionState& Body, const FMountSurroundings& Near);
```

A weak wish shows only in the body, in the turn of the head and the set of the ears. A stronger one shapes the path. A look the other way ends it at once, because the function reads the present view and keeps no commitment of its own. The species' cleverness, held with the rest of its [species data](<Taming-and-control (Technical).md#21-species-data>), sets which wishes a creature can recognise at all, from the next step to a whole purpose, and how many seconds ahead it looks. The bond sets how early it acts and how much it does, and the rider's `HelpShare` scales that down further. `HelpShare` is a client value carried with the intent, so both machines agree on it, and it touches neither a refusal nor the instinct to survive.

The wish runs inside the predicted move, so everything it reads from the server sits in the replicated rule state. What only the server can choose, such as a [landing place](<Flight (Technical).md#43-landing>), is chosen there and announced ahead of time (section 12.1). A tired flyer seeking ground is a wish of its own, raised by its stamina rather than by its rider: it turns its head to likely ground and leans toward the best of it near their way, and the rider's request to land settles it.

A whim is the wish of a mount that has been asked for nothing. When the read wish has stayed `None` for a while, the server may choose a small detour that suits the species and the place: a low pass over water, the far side of a crag, the soft verge of a road. It chooses only for a creature whose cleverness level is above `Dull`, with its stamina high, its fear at rest, no threat known, and no landing under way. The chosen path, its start, and its end sit in the replicated rule state and are announced ahead of time as a landing place is, so both machines fly the same one, and the way back to the old heading is part of it. Which detours an animal favours, and how often it takes one, is a small set of weights rolled once for each creature and stored with it, so two dragons differ. Any change in the intent, a look away from the present line included, ends it within the same step, and `HelpShare` scales how often it happens, down to never.

## 5. Gaits, Stamina, and Ground

### 5.1 The Gait Table

A mount's gaits are the rows of its species' `ULocomotionProfile`, the shared body model of [Movement (Technical)](<Movement (Technical).md#2-the-locomotion-profile>): a halt as a zero-speed recovering row, then walk, trot, and canter as travelling rows and the gallop as the burst row, so `EGait` indexes the rows directly. The values are tuning; what the specification fixes is their relationship — the walk quiet and recovering, the trot cheap, the canter a day's travelling pace, the gallop fast, loud, and expensive. The one riding-only gait property, the gait at which a mount can graze, lives on `UMountDefinition` as `GrazeGait`.

### 5.2 Stamina and the Long Day

A mount's stamina is the shared pool of [section 5 of the movement guide](<Movement (Technical).md#5-stamina>): it drains and recovers by the second with the gait, and at zero the mount is winded, held to its recovering gaits until the pool passes the recovery threshold. Because the pool is predicted state, it is simulated in the client's saved moves and corrected by the server through the shared component (section 12.1). Fatigue is the riding layer's own second pool. It builds slowly across a day in the saddle from each gait's `FatiguePerSecond`, a physical weariness of the mount's own that has no counterpart in a character's session fatigue under [Survival](Survival.md#fatigue-and-rest), and the riding layer writes it into the body model's `CeilingFraction`, which lowers the stamina ceiling until the mount has rested; that is why a mount ridden from dawn to dusk starts the next day short of its best. The mount stamina indicator in [UI and HUD](UI-and-HUD.md) reads the same local value and appears only below a pressing threshold.

### 5.3 Ground

Ground is read through the shared ground table of [section 9.1 of the movement guide](<Movement (Technical).md#91-ground>), which maps each surface type to a speed factor, a roughness, a noise factor, and a role cap for every walking body. Riding adds two things. Water depth comes from the [water body](https://dev.epicgames.com/documentation/unreal-engine/water-system-in-unreal-engine) under the mount and is compared against its wading depth. And on ground beyond its comfortable gait the mount slows itself unless pressed; if pressed, the shared server-side stumble roll applies, and for a mount a stumble can also throw the rider (section 8.3) or injure a leg (section 7.3). The roll is server-only and the stagger reaches the owning client as a replicated event, so a fall is never predicted that did not happen.

### 5.4 Noise

Each gait reports its loudness through the shared noise reporting of [section 9.3 of the movement guide](<Movement (Technical).md#93-noise>), which the AI Hearing sense of creatures and NPCs picks up, so a column at the canter is heard well before it is seen. Ground tremor is separate from airborne sound: a gallop also posts a vibration event to a server-side tremor register that burrowing listeners such as the [Sandworm](Creatures/Sandworm.md) query. How that creature responds belongs to its AI in the taming guide; riding only reports the rhythm.

### 5.5 Jumping

What [Jumping](Creature-riding.md#jumping) promises is one value on the species and one measurement in the move.

```cpp
UENUM()
enum class EMountJump : uint8
{
    None,        // goes round or stops
    StepOnly,    // a log or a ledge, never a fence: the Large Buffalo
    Full,        // the horse
    WingHop      // a gap or a ditch, crossed with a beat of the wings: a dragon on the ground
};
```

The forward probe of section 4.2 measures the obstacle's height, its width, and the ground beyond it, as the traversal sweep of [Movement (Technical)](<Movement (Technical).md>) does for a person. What the mount can clear is a pure function of its gait, its load ratio, and its stamina, all of which both machines hold, so the jump is predicted like any other move. An obstacle well within that measure is taken without being asked. `ERiderAction::Jump` raises the limit to the mount's full effort and picks the moment. A mount in draught harness is treated as `None`, which is what stops a carriage at a ditch or a fence.

The refusals belong to the check of section 6.2. An obstacle beyond the measure is refused whatever the bond. A landing the mount cannot see raises the required courage, so a strong bond carries it over and a weak bond or fear stops it sooner.

## 6. Fear, Refusal, and Tells

### 6.1 Temperament and Fear

Each species has a temperament asset: its baseline courage, the fear level at which a weakly bonded mount bolts, and a flag, `bBoltsRegardlessOfBand`, that lets a timid profile bolt at that fear level whatever its bond band. A hired horse uses a timid profile with the flag set (section 10), because its `Stable` bond has a fixed strength above the weak band and would otherwise never bolt.

Each mount also carries a `Steadiness` value between 0 and 1, saved with its record (section 12.5). It starts low and rises each time the creature comes through a fight, struck, charging, or close to the fighting, so it is earned by exposure like spell familiarity. Steadiness raises the fear level at which a mount bolts and shortens and lessens a panic when the rider dies (section 9.1); the hired horse's profile gives it almost none.

Fear itself is not owned here. It is a value between 0 and 1 on the creature's awareness component, which [Taming and Control (Technical) section 7.3](<Taming-and-control (Technical).md#73-perception-and-fear>) defines together with its stimuli (the scent of a large predator, fire, blood, lightning, loud or bright spells) and the custom senses that detect them. A creature is frightened by the same things whether it is ridden, grazing, or flying, so the awareness component keeps running in the saddle and riding only reads its fear value. Riding contributes two modifiers to it: the rider's `Calm` action and horsemanship, which make fear settle faster, and the mount's familiarity with a kind of spell, a small per-mount counter that rises with exposure and is saved with the mount, which reduces how much a spell's loudness frightens it, so a war mount that has stood beside battle-mages for a season barely flinches.

What riding owns is what fear does to the ride. As fear rises, the server lowers `ResponseFactor` and turns `DriftYaw` away from the source, so a frightened mount grows harder to steer, and the tells of section 6.3 give the rider warning. Above the bolt threshold, a mount whose bond band is weak, or whose temperament sets `bBoltsRegardlessOfBand`, takes the bolt override. The clock that runs down to the bolt stands still for as long as the fear is falling, so a rider who begins to calm at the first sign is not too late. `Calm` takes off half of the full fear range in a second, which outweighs a campfire or a pack of wolves but not a dragon.

### 6.2 The Refusal Check

The server runs the refusal check whenever the intent or the situation changes, and periodically otherwise. It turns the danger of what is being asked — a drop ahead deeper than the species will step down, water past its wading depth, a charge at something whose strength rating far exceeds its own, a line of braced spears, a jump that is too much for it or whose landing it cannot see (section 5.5) — into a required courage, and compares it with the courage available, which is the temperament's baseline scaled by the bond and reduced by fear. The bond's representation is owned by the taming guide; riding reads only the normalised strength and the band through the [bond component's interface](<Taming-and-control (Technical).md#23-the-bond-component>), and this holds for a hired horse as for any creature.

```cpp
EMountWillingness UMountComponent::EvaluateWillingness(const FDangerAssessment& Danger) const
{
    const float Bond      = Bonds->GetNormalisedStrength();   // FBondRecord via UBondComponent, 0..1
    const float Fear      = Awareness->GetFear();             // owned by the awareness component, 0..1
    float Available       = Temperament->BaseCourage * BondCourageCurve.Eval(Bond) * (1.f - Fear);
    if (bCalmHeld && !Danger.bAbsolute)                        // never into flames or over an edge
    {
        Available += CalmCourageShare * Temperament->BaseCourage * BondCourageCurve.Eval(1.f);
    }
    const float Margin    = Available - Danger.RequiredCourage;

    if (Margin >= TellBand) { return EMountWillingness::Willing; }
    if (Margin >= 0.f)      { return EMountWillingness::Uneasy; }    // tells, still obeys
    return EMountWillingness::Refusing;                              // tells first, refuses if pressed
}
```

`CalmCourageShare` is a fifth, the courage a steady hand lends a bonded mount while `Calm` is held. A horse with a bond of 0,7 then passes a campfire at 2 metres where by itself it keeps almost 4. The calming itself always shows, through the rider's hand on the neck, the ears, and the head, whether or not there is fear to lower.

A fire is an obstacle to a ridden mount rather than a boundary. The courage it asks grows evenly from nothing at the rim of its light to more than any animal has beside the flames, and the steering bends the mount round it at the distance where that demand meets the courage available, keeping its gait and speed. It refuses only the way into the flames or a way with no room to pass. A ridden horse passes a campfire at 6,3 metres with a bond of 0,3, at 3,7 metres with 0,7, and at 1,7 metres with a full bond. The same scale sets the fear the fire causes in a ridden mount, in place of the two radii of [Taming and Control (Technical) section 7.3](<Taming-and-control (Technical).md#73-perception-and-fear>), or the horse would be frightened at a distance it had just accepted. Wild creatures keep their distance from the light as before.

Horsemanship has no term in this calculation, because the specification is explicit that skill never overrides the animal. It acts in five other places: seat depth when a throw is tested (8.3), the rate at which `Calm` lowers fear, how early the tell begins (a practised rider widens `TellBand`, so the first ear flick comes sooner while the refusal point stays where the bond puts it), aim spread at speed (8.1), and the consistency of a charge (8.2).

### 6.3 From Tell to Refusal

A refusal is a small state machine whose first state is the tell. When the check returns `Uneasy` or `Refusing`, the server replicates a tell cue — ears back, head up, a sidestep, a self-imposed slowing — and opens a tell window. Within it the rider can ease off, which withdraws the dangerous intent; calm the mount, which lowers fear and may restore willingness; or press on. If the rider presses on and the check still says `Refusing` when the window closes, the server applies a refusal override chosen by species and situation. The outcome is deterministic: neither the check nor the choice carries a chance band, so the same press in the same place always gets the same answer, and the only variable is whether the rider reads the tell in time. A rear tests the rider's seat.

| Situation at a drop | Answer of a horse |
|---|---|
| Leaning on the edge at up to 45 degrees | No refusal: it keeps its gait and runs along the edge, 2,5 metres from it |
| Straight at the drop at a gallop | A hard stop that begins about 10 metres before the drop and ends 3 metres short |
| Chased | It turns to the side with more room and follows the edge without losing much speed |

A hard stop sheds speed faster than the reins can ask. The tell has to look far ahead. A horse at the gallop covers 13 metres a second, and the warning, the notice of the server's decision (section 12.1), and the stop add up, so the check must see an edge several tens of metres before the mount reaches it. Two rules close the gaps. A mount that has only its stopping distance left refuses at once, without a tell, and a mount standing at an edge holds its place even when the rider lets the reins go. Without them a start from a standstill near the edge, or a series of short presses, takes a horse over it.

```
Willing ──danger rises──► Tell (window open) ──eased off or calmed──► Willing
                               │
                               └──pressed on, still Refusing──► Refuse override ──► Willing once the danger is gone
Fear past the bolt threshold on a weak band, or on a timid temperament ──► Bolt override ──► settles, or flees
```

The tell window is the rider's moment to choose, and it is followed by an override announced ahead (section 12.1), so the client is not surprised by a refusal it could not predict. Bolting replaces the rider's intent with the creature's flight from the source of its fear; whether the rider stays aboard is a seat test, and a mount that throws its rider runs on alone.

## 7. Tack, Load, and Care

### 7.1 Tack

A mount's equipment is a fixed set of two tack slots, bridle and saddle. Each tack item carries a fit tag that must match the mount's `TackFit`, so a horse's saddle does not go on a buffalo. The bridle is required to ride at all. The saddle slot holds one item of a family defined in [Saddles and Carriages](Saddles-and-carriages.md), so a mount wears one kind of saddle at a time:

```cpp
UENUM()
enum class ESaddleKind : uint8 { Riding, Goods, Armour, Flight, DraughtHarness };

UENUM()
enum class EArmourTier : uint8 { None, HeavyLeather, SteelPlate };

UCLASS()
class USaddleDefinition : public UPrimaryDataAsset
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere) ESaddleKind Kind = ESaddleKind::Riding;
    UPROPERTY(EditAnywhere) FGameplayTag Fit;                       // must equal UMountDefinition::TackFit
    UPROPERTY(EditAnywhere) float SeatValue = 0.f;                  // resists the throw force of section 8.3; 0 where no one sits
    UPROPERTY(EditAnywhere) bool  bAllowsCharge = false;            // the deep seat a couched charge needs (section 8.2)
    UPROPERTY(EditAnywhere) EArmourTier Tier = EArmourTier::None;   // Armour only
    UPROPERTY(EditAnywhere) TObjectPtr<UProtectionProfile> Protection;  // coverage and per-damage-type values, as for worn armour
    UPROPERTY(EditAnywhere) float WeightKg = 0.f;                   // counts as load (section 7.2)
    UPROPERTY(EditAnywhere) float SpeedFactor = 1.f;                // multiplies the gait ceiling; below 1 for armour
    UPROPERTY(EditAnywhere) float StaminaDrainFactor = 1.f;         // above 1 for armour
    UPROPERTY(EditAnywhere) float NoiseFactor = 1.f;                // feeds the shared noise report of section 5.4
    UPROPERTY(EditAnywhere) TArray<FContainerSpec> Containers;      // bags or boxes; slot counts are authored per fit tag
    UPROPERTY(EditAnywhere) float MaxDurability = 100.f;
};
```

A riding saddle gives seat and comfort over a long day and carries only light saddlebags. A goods saddle gives almost no seat and supplies the frames for the bags and boxes that are the mount's main carrying capacity. An armour saddle gives the deep seat that charges and mounted fighting require, and its barding covers the mount in the protection of its tier, at a speed, stamina, and noise penalty set on the item. A flight saddle with harness takes the saddle slot on a flyer, carries light saddlebags like the riding saddle's, and keeps a conscious, braced rider aboard in the air, as the [flight guide](<Flight (Technical).md>) specifies. A draught harness replaces the saddle on a mount that draws a carriage; it seats no rider and has no containers of its own, and section 7.4 covers what it pulls. A drag chain hooked to the same harness makes a felled trunk the towed body: it moves at the walk only, its load is the trunk's full mass against `StrengthKg` with no road factor, and it slides downhill on its own weight. Tack weights and slot counts are in [Containers and Transport](Items/Containers-and-transport.md#tack). Colossal mounts take a saddle structure instead, owned by the building guide. Tack, the flight saddle included, has durability and wears with use and weather like any gear from [Crafting](Crafting.md), and a broken bridle, harness, or container frame takes away what it provided until it is mended.

### 7.2 Load

Carried mass is the sum of the tack, the contents of the saddle's containers, and the rider with everything the rider carries; for a colossal mount it includes the carried weight of its structure, read with `GetCarriedWeightKg` and kept current by `OnCarriedWeightChanged` (section 3.3). The load ratio against `StrengthKg` is the `LoadFraction` of the shared body model, which turns it into a slower pace, a heavier stamina drain, and, once overloaded, a gait cap that forbids running, as [section 9.2 of the movement guide](<Movement (Technical).md#92-load>) sets out. This is the gear-driven rule of [Inventory](Inventory.md) applied to animals. Pack containers are ordinary inventory containers attached to the mount rather than the rider, so the packs go wherever the mount goes, which section 9 depends on.

### 7.3 Food, Injury, and Healing

A mount's diet and its food meter, `Satiety` on the taming guide's `FTamedCreatureRecord`, are owned by the taming guide, which makes it the only food meter. Riding adds the two ways it eats on the move: at the walk over ground tagged as grazing it refills `Satiety`, and elsewhere the rider feeds it from their stores or its packs.

Injuries are records on the mount — a wound with a severity, or a lame leg — that come from fights, falls, and stumbles. Lameness caps the gait below the gallop, an untreated wound worsens on a timer, crafted remedies treat it, and rest heals it, fastest while the creature is sheltered as the taming guide's shelter evaluation reports. A mount whose health reaches zero is dead for good.

### 7.4 Carriages and Teams

A carriage is a vehicle actor with its own hold container, defined by a `UCarriageDefinition` (kind: storage, passenger, or weaponised; body mass; hold slots; seat count; armour tier for a weaponised body; the team size it needs) and hitched to a team of mounts in draught harness. The driver's controller possesses the lead animal exactly as in section 3.1, and the other animals follow it through a shared steering result, so one predicted movement component still drives the rig. The carriage body is moved as a trailing actor behind the lead animal's pivot with its own turn-arc constraint, which is what makes the rig turn wide and stop late, and its occupants are based on it as characters on a moving base. The rig's mass is the body, the hold, the passengers, and the team's harness, and the load ratio is taken against the summed `StrengthKg` of the team, multiplied by a road factor read from the ground table of section 5.3: a reference value of 3,0 on road and firm grass, where wheels carry the load, falling to 1 on soft ground such as forest floor, scrub, sand and shallow snow, which also slow the rig badly. The reference factor is a starting value, and it is what makes a one-horse cart carry what a Large Buffalo's goods saddle does while a team of two or more carries more. The surfaces on which carriage movement is forbidden are the same as in [Saddles and Carriages](Saddles-and-carriages.md#roads-terrain-and-bridges): mud, deep snow, bog, scree, rock and broken ground, and slopes beyond the carriage's `MaxGradeDegrees`. A ford is crossed at a walk while the water is within the shallow wading limit of the whole team, and water deeper than that is refused by the refusal check (section 6.2). Passenger seats recover stamina through the shared body model and, in an enclosed body, shelter their occupants from the weather input of the survival temperature calculation.

```cpp
UENUM()
enum class ECarriageKind : uint8 { Storage, Passenger, Weaponised };

UCLASS()
class UCarriageDefinition : public UPrimaryDataAsset
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere) ECarriageKind Kind = ECarriageKind::Storage;
    UPROPERTY(EditAnywhere) float BodyMassKg = 600.f;
    UPROPERTY(EditAnywhere) FContainerSpec Hold;                      // the lootable cargo container
    UPROPERTY(EditAnywhere) uint8 PassengerSeats = 0;
    UPROPERTY(EditAnywhere) EArmourTier BodyArmour = EArmourTier::None; // Weaponised only
    UPROPERTY(EditAnywhere) uint8 TeamSize = 1;
    UPROPERTY(EditAnywhere) float MaxGradeDegrees = 10.f;             // below a mount's own slope limit
    UPROPERTY(EditAnywhere) float TurnArcLengthM = 8.f;               // the rig's minimum turn arc
};
```

Every animal in the team passes the guild test of section 3.2 against the driver, so a team of mixed owners is simply the guild's animals, and one that fails it cannot be harnessed. The refusal check of section 6 runs for every animal in the team, and the team takes the worst result, so one timid animal gives the tell for all of them and the override applies to the whole team; the press-on outcome is as deterministic here as for a single mount. A bolting team keeps the bolt override with the carriage behind it, and when the driver dies the strongest bond band in the team chooses between holding and homing as section 9.1 describes for a single mount. The hold is an ordinary inventory container on the carriage, so it is lootable by anyone who reaches it. A carriage whose team is gone persists as a plain actor; any character with a team and a harness that fits can hitch to it. Destroying a carriage spills its hold into a lootable pile, as the building guide does for a placeable whose host falls. Hired horses are never given a draught harness. The rig's laden mass, the sum above, is all riding supplies when a carriage crosses a player-built bridge; what a span tolerates is the building guide's to decide.

## 8. Mounted Combat Hooks

Weapons, hit resolution, and damage belong to [Combat](Skills/Combat.md). Riding supplies what combat needs from the saddle and handles what combat does to a rider.

### 8.1 Weapons from the Saddle

The attached rider attacks with their own weapon, and combat receives the seat's facing and the mount's velocity as the attack's frame. Bows and crossbows receive an aim spread from the current gait, smallest at a halt or a walk and growing with speed, reduced by horsemanship. A spell cast from the saddle reports its loudness to the mount's fear.

### 8.2 The Charge and the Mount's Own Attack

A charge is an explicit state. When the rider sets `Charge` with a couched weapon in a saddle whose `bAllowsCharge` is set, which means an armour saddle, the server runs the refusal check against the target, and a willing mount arms the charge. It resolves on the first contact at speed, giving combat an impact derived from the combined mass of mount and rider and their closing velocity, then disarms; it re-arms only after the mount has wheeled away and reached charging speed again. Horsemanship narrows the spread of that impact, which is what a cleaner charge means.

`Attack` asks the creature to fight with its own body. Riding passes the intent and the target under the rider's aim to the creature's AI, which chooses and performs the species' attack — a horse's kick, a buffalo's trample, a dragon fighting as itself — as the taming guide defines it, behind the same refusal check. `Breathe` asks a dragon for its fire under the same check. The breath stays the server's and keeps the inhale, the reach, and the recovery it has in the wild, but it is aimed along the rider's view, freed or not, and a look beyond what the neck can turn holds the jet at the nearest limit. The rider is spared by it as the dragon is, for as long as they sit on its back. Both buttons are shared with the rider's own weapon: the primary one sends `Attack` and the secondary one `Breathe` only while the rider holds no weapon.

### 8.3 Unhorsing

Every event that can throw a rider runs one seat test: a heavy blow to the rider, a hit to the mount, a rear, a bad stumble, a bolt, a hard stop at the gallop. The event supplies a throw force, and the seat resists with the saddle's seat value plus horsemanship. If the throw wins, the server dismounts the rider through the unhorsing path in 3.2 and the fall is resolved by the normal falling rules. The thrown rider keeps the mount's speed, and a rearing mount finishes its rear before it runs. The riderless mount reverts to its AI, still carrying its fear.

A bare back is measured as a seat of its own, and it is what makes a saddle worth having. A rear counts for a little more than a bare back holds and always throws the rider. So do a blow that would push them at more than 2,5 metres a second, a stumble at more than 10 metres a second, and a wound that costs the mount more than a quarter of its health. The start of a bolt does not.

## 9. When the Rider Falls or Leaves

### 9.1 Rider Death

When a mounted rider dies, the server detaches the corpse, which follows [Death and Loss](Death-and-loss.md), and resolves the mount's response from its temperament, its `Steadiness`, and its bond band. The mount either keeps its nerve or panics, and a steady mount of a courageous kind seldom panics at all. A mount that keeps its nerve keeps its packs and, with a strong bond, chooses, by the creature's nature as its AI defines it, between guarding the body, treating anyone who comes to loot it as a threat, and making its own way home to its shelter. Homing requires a destination: the AI asks the taming guide's shelter evaluation for a shelter of the owner's that meets the creature's needs, and when none qualifies the mount takes the guard behaviour for the whole recovery window of the corpse and, when the window closes, falls back to standing where it is as an unsheltered mount under its last command, subject to the decay of [section 9.3](#93-a-mount-left-in-the-world). A mount that panics takes the bolt override for a panic length set by its temperament and `Steadiness`, and a weak band is then released to wild behaviour. During the panic the server rolls a shed chance at a fixed interval. Each success detaches one pack container and drops it at the mount's position at that moment as a lootable container, so the cargo is strung out along the flight and never lands all at once at the body; a long panic can shed every pack and a short one none. The reference defaults are a panic of about 10 seconds for a steady mount to about 60 for a green one, one shed chance every 10 seconds, and an even chance of a shed at each, server defaults like the other balancing values in [Server Settings](Server-settings.md#official-and-community-servers). Whoever kills or catches the creature may open the packs it still carries, which grants no claim on the creature, whose ownership stays as [section 9.2](#92-ownership-after-loss) has it. A hired horse takes the same path with almost no `Steadiness`, and once calm walks home to its stable, which holds whatever it still carries for the hirer. When a mount dies, the server spawns a carcass container holding its tack and packs under the same full-loot rule as a player corpse.

### 9.2 Ownership After Loss

A rider's death never transfers ownership. The mount's `FBondRecord` keeps its original owner and decays as neglect would, so the owner can find the animal and win it back, while anyone else must start a new bond from nothing. Both paths are owned by [Taming and Control (Technical)](<Taming-and-control (Technical).md>).

### 9.3 A Mount Left in the World

A mount left unsheltered at logout stays in the world as a persistent entity that must survive restarts and region transfers while its owner is away, the same kind of entity as the sleeping character of [Death and Loss](Death-and-loss.md#logging-out). Such an entity is owned by the server of the region it stands in, saved with that region, and carried through transfers and crash recovery like a sleeping character, under the server guide's [contract for sleeping characters](<Server-architecture (Technical).md#76-long-distance-transfers-login-and-sleeping-characters>). The elapsed-time bond decay of an unsheltered mount is applied by the taming guide; riding saves only the mount's position, and its last standing command persists as the taming guide's `ECreatureActivity`.

## 10. Hired Horses

A hired horse is a real tamed creature whose bond belongs to its stable's settlement. The bond is a `Stable` bond of the taming guide, a data case rather than a fourth taming method, and its strength is the species' `StableBondStrength`, fixed and never decaying. The hire record therefore carries no strength field. Its hire is a plain record, saved with the horse and indexed by hirer, so the stable network can tell which horses are out and with whom without loading an actor.

```cpp
struct FMountHireRecord
{
    FGuid  MountId;
    FGuid  HomeSettlementId;       // the settlement whose stable trained it; the Stable bond's owner id
    FName  Realm;                  // returns are accepted at any stable of this realm
    FGuid  HirerCharacterId;
    int64  Deposit = 0;            // in the economy's smallest currency unit
    int64  Fee = 0;
    double HiredAtUtc = 0.0;           // server UTC seconds, the real clock bonds use
    double PaidUntilUtc = 0.0;         // end of the paid span in real seconds; each extension adds to it
    float  ConditionAtHire = 1.f;      // wear is charged against this on return
    bool   bReportedStolen = false;
};
```

The hire is a fixed span paid in advance, so `PaidUntilUtc` is the only clock the record needs. Hire runs on server UTC seconds, the real clock of the bond records in [Taming and Control (Technical)](<Taming-and-control (Technical).md#22-runtime-records>), and never on in-game time, so a span of days is real days. The span is the fee's: a stable's hand-in point also offers an extension, a server transaction that charges the fee for another span, adds it to `PaidUntilUtc`, and works at any stable of the horse's realm, so a long journey is renewed along the road. A reference grace period of 24 real hours follows the paid span, a server default like the other balancing values in [Server Settings](Server-settings.md#official-and-community-servers). The hire is sound until `PaidUntilUtc` plus the grace has passed.

The mounting check accepts the current hirer against the stable's bond, and the willingness check reads the bond's strength through the bond interface as for any creature. The horse's timid temperament lowers its courage and its bolt threshold and sets `bBoltsRegardlessOfBand` (6.1), which is all that "timid in a crisis" needs: the bolt rule is gated on temperament as well as band, so the fixed strength of a `Stable` bond cannot keep a hired horse from bolting at its first serious fright.

A return is a server transaction at a stable's hand-in point. The server confirms that the stable belongs to the horse's realm — an independent frontier settlement, outlaw town, or bandit camp has no realm stable and turns the horse away — compares the horse's condition with `ConditionAtHire`, refunds the deposit less the wear charge, closes the record, and adds the horse to that stable's roster. A horse still out when the paid span and the grace period have both passed, counted in real time, is flagged as stolen and a theft event against the hirer goes to the stable's settlement through the [Reputation System](Reputation-system.md). The hire record names the hirer and the stablemaster who made it, so the event carries that stablemaster as its witness and needs no one to have seen the horse taken. If the hirer dies, the horse takes the panic path of section 9.1 with almost no `Steadiness`, so it usually sheds most of its packs, and once calm it walks to its home stable whatever its bond. The stable closes the record keeping its share of the deposit and holds what the horse still carries for the hirer.

## 11. Calling and Leaving a Mount

A dismounted mount runs its AI under the rider's last command — stand, wait, or follow at a distance — which persists as the taming guide's `ECreatureActivity` (Resting or Following). The whistle is a server request with the specification's three gates: the mount must be within earshot, a tuning radius around the whistler with a reference value of 250 metres; its bond band must be high enough to answer; and a path must exist, tested with a navigation query from the mount to the whistler. Only a found path brings the mount, so an animal penned behind stable walls or a kilometre away stays where it is.

The whistle's path query runs against the navigation mesh for the mount's body size class. Which classes exist, how each maps to a navmesh agent, and the decision for colossal creatures are owned by [Taming and Control (Technical) section 7.5](<Taming-and-control (Technical).md#75-navigation-by-body-size>). Flyers' pathing belongs to the flight guide.

## 12. Networking, Prediction, and Persistence

### 12.1 Predicting the Ridden Creature

The owning client predicts the mount through the saved moves of the shared movement component, following Epic's [networked movement guide](https://dev.epicgames.com/documentation/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine). Each move carries the `FRiderIntent` in a subclass of `FCharacterNetworkMoveData`, filled and serialised through its overrides and registered with `SetNetworkMoveDataContainer`. The predicted state that must agree — stamina, fatigue, the winded flag, the current gait — lives in a subclass of `FSavedMove_Character` so it is saved and replayed with each move, and an extended move response returns it with every correction. The saved move, move data, and response are the shared ones of [section 7 of the movement guide](<Movement (Technical).md#7-players-prediction-and-correction>), which carry the driver's part, the rider's intent and the mount's fatigue, alongside the body model's state.

Server-decided rule state — gait caps from injury, load, and ground, `ResponseFactor`, drift, fear, the tell cue, and any override — is not predicted. A stamp of when the server took a decision is no use, because the rider's machine has already run on without it, and every decision would cost a correction. The server therefore schedules each one for a move time that still lies ahead, and both machines begin it at that move.

```cpp
USTRUCT()
struct FScheduledDecision
{
    GENERATED_BODY()

    double ApplyAtMoveTime = 0.0;    // still ahead of the client when the notice arrives
    uint8  Kind = 0;                 // override, drift, gait cap, response, landing
    FVector_NetQuantize Target;      // source to flee, edge to follow, landing spot
    float  Value = 0.f;              // cap, factor, or weight
};
```

The lead, counted from the last move the server has processed, has to exceed a full round trip. At a simulated delay of 150 milliseconds, a true round trip of 176 to 194, refusals at a cliff edge reached the rider 100 to 190 milliseconds before they began and caused no correction; with no notice, each arrived 150 to 180 milliseconds late and was corrected. Overrides, drift, slower answers, and [landings](<Flight (Technical).md#43-landing>) all use the same schedule. Because the client replays saved moves after a correction, every value the solve reads must be in the saved move or tied to a move time; a value read from "now" would replay wrongly. A refusal with only the stopping distance left skips the tell and not the notice; the steering's own wall covers the moments in between.

### 12.2 Other Players and Relevance

Other clients see the mount as a simulated proxy with the CMC's smoothing and the rider as an attached actor whose attachment replicates with it. The tell cue, gait, fear, and stamina band replicate to everyone in range, because onlookers read a mount's ears and breathing as its rider does. Update rates follow [section 4.3 of the server guide](<Server-architecture (Technical).md#43-tick-rate--net-update-frequency>), with a ridden mount treated as player-driven. The mount is the relevance root for the pair, and a galloping mount is the standard ground case of [Dynamic Culling and Render Distance](Dynamic-culling-and-render-distance.md), implemented by the speed-scaled cull distance of [section 5.4 of the server guide](<Server-architecture (Technical).md#54-adaptive-velocity-aware-cull-distance>).

### 12.3 Ghosts

Near a region edge the mount and rider appear in the neighbouring region as ghosts under the [ghost entity protocol](<Server-architecture (Technical).md#61-ghost-entity-protocol>). The tell cue and gait flags extend the server guide's ghost `StateFlags`, so a mount seen across the boundary still reads correctly.

### 12.4 The Transfer Group

The mount, its rider, its tack, and its pack contents form one transfer group under [section 7.2 of the server guide](<Server-architecture (Technical).md#72-preparation-cutover-and-group-state>), with the mount as the movement root and the seat attachment recorded in the membership list. Riding supplies the group; it does not implement transfer. Mounting, dismounting, unhorsing, and rider death each change the membership version, so a handoff prepared before such an event is revalidated before it commits. Whether a colossal mount's group also includes its structure and everyone standing on it is pending the backlog item "Connected structures and mobile bases" in the [Design Backlog](Design-backlog.md); until that is settled, only the mount, its rider, and its tack and packs are specified as members.

### 12.5 Persistence

A mount's durable state is a plain record keyed by a stable id, never an actor reference, stored in the [world state database](<Server-architecture (Technical).md#3-master-server-implementation>) and updated through the [delta stream](<Server-architecture (Technical).md#81-delta-state-updates>).

```cpp
struct FMountRecord
{
    FGuid  MountId;
    FPrimaryAssetId Species;                  // UMountDefinition and the creature's data
    TArray<FGuid> TackItemIds;                // by tack slot
    TArray<FGuid> PackContainerIds;
    float  Stamina = 1.f;
    float  Fatigue = 0.f;
    TArray<FMountInjury> Injuries;
    TArray<float> SpellFamiliarity;           // by spell category
    float  Steadiness = 0.f;                  // rises with every fight survived; kept for life
    FVector3d Location;                       // large-world coordinates
    // Ownership is the bond's (FBondRecord), food is Satiety and the standing command is
    // ECreatureActivity, all on the taming guide's FTamedCreatureRecord under the same id.
    TOptional<FMountHireRecord> Hire;
};
```

Fear, the tell state, and overrides are left out on purpose: they are momentary, and a mount loaded from storage starts calm.

## 13. Presentation in First Person

The rider learns about the mount from what sits in front of them, so the head, ears, and neck are driven by replicated rule state as additive animation layers: the tell cue moves the ears and lifts the head, fear tightens the neck, and the stamina band sets the breathing loop and its loudness. A stumble, a rear, or a gait change reaches the view as a camera impulse scaled by the event, always within the motion comfort options of [Accessibility](Accessibility.md); Epic documents no camera-comfort settings, so those options are the game's own.

The poses are designed for the rider's eyes before anyone else's. A neck raised far draws the head in under the eyes, where it hides the ears and tells nothing, so the neck rises by less than 20 degrees and the nose stays down. The ears carry the message: up at ease, forward when something is about, folded back with unease, gone behind the mane in a refusal, and flat out to the sides in panic.

The rider uses Unreal's [first-person rendering](https://dev.epicgames.com/documentation/unreal-engine/first-person-rendering): the rider's arms and weapon use the First Person primitive type with the camera's First Person Field of View and First Person Scale, and the World Space Representation is the body others see in the saddle. Its advanced features, such as self-shadowing and the shadows of the world-space body, need first-person pixels marked in the GBuffer and do not work with the mobile or forward renderers, which makes a deferred PC renderer a requirement of the riding view.

Quadruped locomotion has no Epic reference. [Motion Matching](https://dev.epicgames.com/documentation/unreal-engine/motion-matching-in-unreal-engine) supports trajectory prediction, which suits gait changes driven by the steering solve, but parts of it remain Experimental and it says nothing about quadrupeds, so gait animation is a prototyping item. Foot placement and the alignment of a four-legged body to the ground under it, which tilts the seat on a slope, are specified in [Procedural Animation (Technical)](<Procedural-animation (Technical).md#3-the-ground-solve>).

## 14. Design Validation Cases

| Scenario | Expected outcome |
|---|---|
| A rider on 150 ms latency canters a well-bonded horse through forest. | Turns and gait changes answer immediately, with no visible corrections on static terrain. |
| The same rider gallops at a cliff edge and presses on. | The tell plays first; the announced stop follows without a correction. |
| A horse is galloped to exhaustion, then a correction is forced. | It drops to a walk and cannot be pushed faster until stamina recovers, identically on client and server. |
| A well-bonded and a weakly bonded war horse are each sent at a shield wall. | The first charges; the second tells and, if pressed, refuses. |
| A clever, rested mount is asked for nothing over a lake, then the rider looks to one side halfway through its detour. | It dips toward the water and would return to its heading; the look ends the detour at once, without a correction on the owning client. |
| Lightning strikes beside a weakly bonded mount. | It bolts, rider input is ignored on both machines, and a thrown rider lands in falling mode. |
| A green pack horse and a seasoned war horse each lose their rider in the same fight. | The green horse panics for longer and sheds packs along its flight; the war horse seldom panics and keeps its packs. |
| A rider dies while a region handoff is being prepared. | The membership version changes, the transfer revalidates, and mount and corpse each end with exactly one owner and the packs intact. |
| A player whistles for a mount penned in a walled stable 200 metres away. | No path is found and the mount stays; with the gate open, it comes. |
| A hired horse is handed in at another stable of its realm, then one is offered at an outlaw town. | The first refunds the deposit less wear; the second is refused. |
| A crew walks the deck of a turning Titan Turtle while one player holds the chains. | Crew movement stays smooth relative to the deck; only the steering player possesses the turtle. |
| A rider presses past the tell at a cliff edge on the same horse several times over. | The refusal follows every time the window closes; no press succeeds by chance. |
| A hire expires while the horse is a day from any stable, is extended at the next, then is kept past the paid span and grace. | The extension adds to the paid span without a return; only the final case flags theft. |
| A strongly bonded mount's rider dies while the owner has no qualifying shelter. | The mount guards the body until the recovery window closes, then stands as an unsheltered mount. |
| A rider canters past a campfire on horses bonded at 0,3, 0,7, and 1,0, then holds `Calm` on the second. | Each bends round without slowing, nearer as the bond grows; `Calm` takes the second closer, never into the flames. |
| A horse follows a ridge with the view turned slightly toward the drop. | It runs along the edge at its gait, with no refusal. |
| A horse is ridden at a low fence, then at one beyond its measure at the gallop. | It takes the first by itself, without a correction; at the second its ears and stride warn, and if pressed it stops hard and the seat test decides whether the rider stays on. |
| A strongly and a weakly bonded horse are ridden at a jump whose landing is hidden. | The first goes over; the second refuses. |
| A buffalo meets a log and then a fence, and a team in harness a ditch. | The buffalo steps over the log and stops at the fence; the team stops at the ditch. |
| A rider with the mount's help turned down presses a horse at a cliff. | The horse guesses less for them and refuses exactly as before. |
| A four-horse storage carriage is driven onto a road, then bog, with one timid horse in the team. | The load is drawn at a road factor on the road and at 1 on bog, where it stops; the timid horse's tell is the whole team's, and the press-on refusal stops all four. |
| A hired horse is frightened past its bolt threshold on its fixed `Stable` bond. | It bolts, because its timid temperament sets `bBoltsRegardlessOfBand`; a hired horse never fails to bolt for want of a weak band. |
| A guildmate of a mount's owner seats it, a former member tries to, and a stranger offers to buy it. | The first mounts, the second is refused, and no transaction moves the bond. |
| A one-horse cart and a Large Buffalo's goods saddle are loaded to their limits on a road, then the buffalo crosses scree. | They carry the same load on the road; the buffalo goes on over the scree, where the cart is closed to it. |

## 15. Further Reading

- [Understanding Networked Movement in the Character Movement Component](https://dev.epicgames.com/documentation/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine)
- [Comparing Mover and the Character Movement Component](https://dev.epicgames.com/documentation/unreal-engine/comparing-mover-and-character-movement-component-in-unreal-engine)
- [Mover in Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/mover-in-unreal-engine)
- [Mover Features and Concepts](https://dev.epicgames.com/documentation/unreal-engine/mover-features-and-concepts-in-unreal-engine)
- [AController::Possess API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/AController/Possess)
- [Skeletal Mesh Sockets](https://dev.epicgames.com/documentation/unreal-engine/skeletal-mesh-sockets-in-unreal-engine)
- [Enhanced Input](https://dev.epicgames.com/documentation/unreal-engine/enhanced-input-in-unreal-engine)
- [AI Perception](https://dev.epicgames.com/documentation/unreal-engine/ai-perception-in-unreal-engine)
- [Physical Materials](https://dev.epicgames.com/documentation/unreal-engine/physical-materials-in-unreal-engine)
- [Water System](https://dev.epicgames.com/documentation/unreal-engine/water-system-in-unreal-engine)
- [Navigation System](https://dev.epicgames.com/documentation/unreal-engine/navigation-system-in-unreal-engine)
- [First Person Rendering](https://dev.epicgames.com/documentation/unreal-engine/first-person-rendering)
- [Motion Matching](https://dev.epicgames.com/documentation/unreal-engine/motion-matching-in-unreal-engine)
- [Unreal Engine 5.8 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes)

## Continue Reading

Continue with the [Creature Riding specification](Creature-riding.md) this guide implements, [Saddles and Carriages](Saddles-and-carriages.md) for the tack and vehicles of section 7, [Movement (Technical)](<Movement (Technical).md>) for the shared walking body a mount is built on, [Flight (Technical)](<Flight (Technical).md>) for the flight modes built on this movement baseline, [Taming and Control (Technical)](<Taming-and-control (Technical).md>) for the bond, needs, and AI that riding calls into, [Building System (Technical)](<Building-system (Technical).md>) for saddle structures, decks, and shelters, and [Server Architecture (Technical)](<Server-architecture (Technical).md>) for the replication, ghosts, and transfer groups it relies on.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
