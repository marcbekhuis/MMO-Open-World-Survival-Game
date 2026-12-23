# Building System in Unreal Engine 5

A technical design and implementation research guide based on the [Building System specification](Building-system.md).

## Research Baseline

This guide follows the same Unreal Engine 5.9 baseline as [Server Architecture (Technical)](<Server-architecture (Technical).md>). Engine facts were checked against Epic's 5.8 documentation on 11 October 2026, and each is linked where it is first used. The code is an implementation sketch: it shows the shape of the data and the order of the logic, and every API call needs validating against the engine version in use before it becomes production code.

The same migration boundary applies as in the server guide. A base — its pieces, their joints, health, and stability, its upkeep store, and its upkeep — is plain data specified independently of Unreal actors, and the rules that act on it never ask an actor for the truth. Unreal is the integration layer that renders the pieces, provides their collision, replicates the records, and rebuilds navigation, and it can be replaced without changing a stored world.

Unreal has no structural-integrity system to build on. [Chaos Geometry Collections](https://dev.epicgames.com/documentation/unreal-engine/physics-in-unreal-engine) carry a cluster connection graph and damage thresholds, but they model fracture physics, not load carried from the ground through a structure, so the stability graph in [section 5](#5-stability-and-collapse) is the game's own.

---

## Table of Contents

1. [Pipeline Overview](#1-pipeline-overview)
2. [Data Model](#2-data-model)
3. [Snap Points and Placement](#3-snap-points-and-placement)
4. [Clean Joints](#4-clean-joints)
5. [Stability and Collapse](#5-stability-and-collapse)
6. [Damage, Fire, and Repair](#6-damage-fire-and-repair)
7. [Upkeep, Exclusion, and Decay](#7-upkeep-exclusion-and-decay)
8. [Spatial Queries for Other Systems](#8-spatial-queries-for-other-systems)
9. [Bases on Creatures](#9-bases-on-creatures)
10. [Rendering, Replication, and Persistence](#10-rendering-replication-and-persistence)
11. [Outskirts Plots](#11-outskirts-plots)
12. [Design Validation Cases](#12-design-validation-cases)
13. [Further Reading](#13-further-reading)

---

## 1. Pipeline Overview

Every change to a base follows one path. The client only ever proposes; the server decides, records, and tells everyone what changed.

```
Client (builder)                   Server (authoritative)                        Clients in range
----------------                   ----------------------                        ----------------
Piece item in hand
Snap candidates lit  ─► Placement ─► Validate: rights, ring, snap,       ─► FPieceRecord ─► FBuildingPiece ─► Rebuild ISM instances,
Preview stability       request      overlap, stability > 0, ceiling,     (persisted       (fast array      resolve joint variants,
(predicted)             (ids, not    item consumed                         delta row)       entry)           recolour hammer view
                        transforms)        │
                                           ├─► Stability: local recalculation (section 5)
                                           ├─► Exclusion ring and upkeep ledger (section 7)
                                           ├─► Navigation: mark base bounds dirty (section 10.4)
                                           ├─► OnBuildingChanged(base, bounds) ─► Taming shelter re-check
                                           └─► OnCarriedWeightChanged(base, kg) ─► riding gait and flight mana draw (section 9)
```

Damage, repair, removal, finish changes, upkeep decay, and collapse enter the same pipeline at the server column. Nothing about a piece's identity or condition lives only in an actor: if every building actor in a region were destroyed, the base would be assembled again from its records exactly as it stood.

## 2. Data Model

### 2.1 Materials

A material is a [`UPrimaryDataAsset`](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UPrimaryDataAsset) loaded through the [Asset Manager](https://dev.epicgames.com/documentation/unreal-engine/asset-management-in-unreal-engine), and every property the specification lists for materials is a field on it. The family is open: adding fired brick or mana-laced stone is a new asset, not a code change. Materials, biomes, and snap types are [Gameplay Tags](https://dev.epicgames.com/documentation/unreal-engine/using-gameplay-tags-in-unreal-engine), whose hierarchy lets one entry name a whole family at once.

```cpp
UENUM()
enum class EStructureDamage : uint8 { Cutting, Crushing, Fire, Explosive, Earth, Count };

UCLASS()
class UBuildingMaterial : public UPrimaryDataAsset
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere) FGameplayTag Material;                 // Material.Timber.Rough, Material.Stone.Dressed
    UPROPERTY(EditAnywhere) float HealthScale = 1.f;               // multiplies a piece's base health
    UPROPERTY(EditAnywhere) uint16 VerticalLoss = 20;              // stability units lost per stacked joint (of 1000)
    UPROPERTY(EditAnywhere) uint16 LateralLoss = 250;              // stability units lost per sideways joint
    UPROPERTY(EditAnywhere) float Resistance[(uint8)EStructureDamage::Count] = {1, 1, 1, 1, 1}; // damage multipliers
    UPROPERTY(EditAnywhere) float Insulation = 0.f;                // 0..1, used by shelter and exposure queries
    UPROPERTY(EditAnywhere) bool bFlammable = false;               // burns and passes fire to flammable neighbours
    UPROPERTY(EditAnywhere) float WeatherRate = 1.f;               // health lost per day when unprotected
    UPROPERTY(EditAnywhere) TMap<FGameplayTag, float> BiomeExposure; // Biome.Jungle -> 3.0 for untreated timber
    UPROPERTY(EditAnywhere) TArray<FItemQuantity> UpkeepPerPiece;  // daily materials per structural piece, before the size and holding factors
};
```

The two loss values are what make stone and timber behave differently. Dressed stone has a small vertical loss and a large lateral one, so it rises tall and spans poorly; timber has a larger vertical loss and a smaller lateral one, so it spans further but cannot rise as high; reinforced stone is low on both. The reference tuning is dressed stone at 20 vertical and 350 lateral, rough timber at 60 and 250. Losses are integers on a scale of 1000 so that the stability arithmetic in [section 5](#5-stability-and-collapse) is exact and identical on every machine.

### 2.2 Piece Definitions

A piece definition describes one placeable thing, structural or not. Its snap points are authored in the editor as [`UStaticMeshSocket`](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UStaticMeshSocket)s on the piece's mesh, whose `Tag` field names the snap type, and an editor step bakes them into the definition so the rules never have to load a mesh to know where a piece can join.

```cpp
UENUM()
enum class EPieceFamily : uint8
{
    Foundation, WallFoundation, Pillar, Wall, FloorCeiling, Roof, Stairs, FrameBeam,
    Fitting,        // window frames, glass, shutters, sills, bars, door and gate leaves, hatches, trims, spiked wall-tops: hosted, no stability
    Placeable,      // stations, chests, beds, hearths, troughs, furniture, decoration: free placement
    UpkeepStore,    // the one store a base keeps, on its foundations (section 7)
    Siege,          // ladders, grappling lines, rams, siege engines placed by outsiders
    CreatureFoundation
};

UENUM()
enum class EFittingKind : uint8
{
    None, Frame, Glass, Shutter, Bars, DoorLeaf, GateLeaf, Hatch, Sill, Trim,
    SpikedTop       // seats on the top edge of a wall; blocks nothing, wounds and slows whoever crosses it (section 6.5)
};

// What a fitting stops, per state. The three channels are the three answers the specification gives: a body
// walking or climbing through, a projectile, and a melee thrust or swing reaching through the opening.
USTRUCT()
struct FFittingBlocks
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere) bool bBody = true;
    UPROPERTY(EditAnywhere) bool bProjectile = true;
    UPROPERTY(EditAnywhere) bool bMeleeReach = true;
};

UENUM()
enum class EJointKind : uint8 { Vertical, Lateral };

USTRUCT()
struct FSnapPoint
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere) FTransform Local;                 // baked from the mesh socket
    UPROPERTY(EditAnywhere) FGameplayTag Type;                // Snap.Wall.Bottom, Snap.Pillar.Face.FlushLeft
    UPROPERTY(EditAnywhere) uint8 JointSlot = 0;              // which side of the piece, for joint variants (section 4)
};

// What may meet what, and as which joint, is a property of the pair, not of either point: the top of a wall
// is a vertical joint for a wall stacked on it and a lateral one for a ceiling laid across it.
USTRUCT()
struct FSnapPairRule
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere) FGameplayTag TypeA;               // Snap.Wall.Top
    UPROPERTY(EditAnywhere) FGameplayTag TypeB;               // Snap.Wall.Bottom, or the broader Snap.Wall
    UPROPERTY(EditAnywhere) EJointKind Joint = EJointKind::Lateral;
};

UCLASS()
class UBuildingPieceDefinition : public UPrimaryDataAsset
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere) EPieceFamily Family = EPieceFamily::Wall;
    UPROPERTY(EditAnywhere) TSoftObjectPtr<UBuildingMaterial> Material;
    UPROPERTY(EditAnywhere) FPrimaryAssetId Item;              // the inventory item this piece is placed from
    UPROPERTY(EditAnywhere) float BaseHealth = 1000.f;
    UPROPERTY(EditAnywhere) float WeightKg = 0.f;              // the carried weight, also counted on creature bases; values in Items/Building-pieces-and-stations.md
    UPROPERTY(EditAnywhere) TArray<FSnapPoint> SnapPoints;
    UPROPERTY(EditAnywhere) FBox CoreBounds;                   // shrunk volume used for overlap tests (section 3.4)
    UPROPERTY(EditAnywhere) float GroundSkirtCm = 0.f;         // ground spread a foundation can hide, before any raise (section 3.3)
    UPROPERTY(EditAnywhere) float MaxRaiseCm = 0.f;            // free-standing foundations: 100 (section 3.3); the skirt mesh deepens by the raise
    UPROPERTY(EditAnywhere) float RaiseStepCm = 10.f;
    UPROPERTY(EditAnywhere) float LossScale = 1.f;             // multiplies the material's joint losses; frames and beams start at 0.2, and snap only to wall, floor and ceiling faces (section 3.1)
    UPROPERTY(EditAnywhere) bool bProvidesCover = false;       // roofs: the space below counts as covered
    UPROPERTY(EditAnywhere) uint8 OverlapPriority = 0;         // section 4.2
    UPROPERTY(EditAnywhere) TArray<FPieceFinish> Finishes;     // surface finishes of the same part (rough, smoothed, carved, limewashed) and its face combinations (plaster/stone, plaster/plaster, stone/stone), each with its joint variants
    UPROPERTY(EditAnywhere) uint8 CeilingThirds = 3;           // what this counts against the base's piece ceiling, in thirds of a piece: a piece is 3, a fitting defaults to the server's fitting weight of 1
    UPROPERTY(EditAnywhere) TArray<FGameplayTag> HostSockets;  // fittings: the snap types they seat in, e.g. Snap.Opening.Window, Snap.Frame.Hinge
    UPROPERTY(EditAnywhere) EFittingKind FittingKind = EFittingKind::None;
    UPROPERTY(EditAnywhere) TSoftObjectPtr<UTexture2D> GlassTransmittance; // coloured glass: the design as RGB transmittance, lead came black; empty for clear glass
    UPROPERTY(EditAnywhere) FFittingBlocks BlocksClosed;       // fittings: what the intact fitting stops; the block table is section 6.5
    UPROPERTY(EditAnywhere) FFittingBlocks BlocksOpen;         // interactive fittings with the Open flag set: an open shutter, door, gate or hatch stops nothing
    UPROPERTY(EditAnywhere) bool bInteractive = false;         // fittings that open, close, and bar: shutters, doors, gates, hatches
    UPROPERTY(EditAnywhere) float ReachRadiusCm = 0.f;         // troughs, hearths, braziers: effect radius
    UPROPERTY(EditAnywhere) float HeatOutput = 0.f;            // hearths and braziers
    UPROPERTY(EditAnywhere) float CoolOutput = 0.f;            // cooling sources: the mirror of HeatOutput, for heat-sensitive creatures
};
```

Square and triangular shapes are separate definitions with their own snap points. Frames and beams carry snap points and joint slots like any structural piece and are ordinary members of the stability graph, with a `LossScale` that gives them small losses of their own, so a brace or crossbeam laid along a long run hands support on at little cost. The piece registry holds one `TArray<FSnapPairRule>` for the whole kit.

Every definition is one part. A wall definition is the wall alone, with its opening if it has one, and never carries a frame, a sill, glass, a shutter, a door leaf, or a trim in its mesh; those are `Fitting` definitions of their own, so any combination a builder or a settlement style wants is a set of records rather than a new mesh. The one exception is what defines a material: the iron bands, straps, and jambs of reinforced stone and the inlaid veins of warded stone are modelled into every piece of that material, since a piece without them is the lower material. A fitting is hosted: it seats in a snap point whose type is in its `HostSockets`, on an opening, on another fitting (glass in a frame, a shutter on a frame's hinge edge), or on a wall face's snap lines for a trim. Fittings carry no stability, form no links that pass support, and are not counted by the stability passes of section 5, but each has a `BaseHealth` and a record health of its own and takes damage through the entry point of section 6.1 independently of its host. Posts, crossbeams, braces, and lintels are `FrameBeam` pieces and remain structural. Each design of coloured glass is a `Glass` definition of its own, sized to one opening type, so a design is learned, crafted, carried, and replicated exactly as any other piece is and no record carries anything new. Its `GlassTransmittance` texture holds what the design lets through per pixel, coloured where the glass is and black along the lead, and the pane's material and the coloured light it casts both read it, as [Art Direction (Technical)](<Art-direction (Technical).md#5-light-through-coloured-glass>) sets out. A design for a great window is a set of such definitions, one panel per section shaped to that section's part of the opening, which one crafting order makes together and one pattern places together; each panel stays a record of its own and breaks alone. Designs exist only as authored definitions: no request carries a player-made image, so nothing a player composes is ever shown to another. The physical dimensions and interfaces that these definitions and their snap points must agree with, and which of them are settled, are set out in the [kit specification](#24-kit-specification).

### 2.3 Runtime Records

Runtime state is engine-independent and is what the world persists. Like the settlement records, it stores identifiers rather than pointers.

```cpp
enum class EPieceFlags : uint8
{
    None = 0, Burning = 1 << 0, Siege = 1 << 1, GroundSupported = 1 << 2, Decaying = 1 << 3,
    Open = 1 << 4, Barred = 1 << 5      // interactive fittings: shutters, doors, gates, hatches
};

struct FPieceLink
{
    uint32 OtherPiece = 0;
    uint8 MySnap = 0;
    uint8 OtherSnap = 0;
    EJointKind Joint = EJointKind::Lateral;
};

struct FPieceRecord
{
    uint32 PieceId = 0;                  // unique within the base, never reused
    FPrimaryAssetId Definition;          // e.g. BuildingPiece:Wall_Stone_Dressed_Square
    FName Finish;                        // surface finish or face combination of the part (section 3.6)
    uint16 VariationSeed = 0;            // rolled at placement; drives colour shift, wear spread, and mesh variant (section 10.1)
    double PlacedAtDay = 0.0;            // world day of placement; drives visual ageing with the base's biome (section 10.1)
    FTransform Local;                    // relative to the base origin
    float Health = 0.f;
    uint16 Stability = 0;                // 0..1000, derived: never saved, worked out on load (section 10.3)
    uint8 Flags = 0;                     // EPieceFlags
    double LastDamageTime = -1.0e9;      // repair block while the piece is being struck, section 6.3
    double ExpiresAt = 0.0;              // siege pieces, and the foundations, wall foundations and pillars of an unkept base, section 7.5
    uint32 HostPiece = 0;                // placeables and fittings: the piece they stand on, hang from, or fill
    FGuid ContainerId;                   // chests and troughs: inventory lives in the inventory system
    TArray<FPieceLink> Links;            // the snap joints this piece shares, both directions; rebuilt on load, never saved
};

struct FUpkeepLine
{
    FPrimaryAssetId Item;                // one upkeep material
    double PaidUntilDay = 0.0;           // the day this material's stock runs out (section 7.2)
    double StarvingSinceDay = -1.0;      // -1 while this material is paid
};

// The keeping of one base: who owns it, what pays for it, and where it stands in the cycle of section 7.
// Absent on a base whose upkeep has never been paid. Nothing in it describes ground.
struct FUpkeepRecord
{
    enum class EKind : uint8 { Standard, Outskirts } Kind = EKind::Standard;   // Outskirts: section 11
    enum class EState : uint8
    {
        Active,        // store present, every line paid; the ring holds and the lock holds
        Starving,      // store present, at least one line overdue; the ring and the lock hold, exposed pieces decay
        Contested,     // store lost; decay runs, the ring and the lock hold until ExclusionHeldUntil
        Ownerless,     // store lost and the hold has run out; the ring and the lock are gone, the first filled store takes the base
        Lapsed         // every line starving for the lapse period; as Ownerless, and anyone may demolish
    } State = EState::Active;

    uint64 UpkeepId = 0;
    uint32 StorePiece = 0;               // the upkeep store; 0 for an outskirts plot (a deed) and while the store is lost
    FGuid Owner;                         // character or guild; membership comes from the guild system and every member shares the owner's rights
    FGuid StoreContainer;                // container holding the upkeep materials; for a plot, the holder's tax account
    TArray<FUpkeepLine> Lines;           // one per upkeep material, section 7.2; one tax line for a plot, section 11
    double LastAttackTime = -1.0e9;      // the latest damage to any piece of this base by another player
    double StoreLostAt = -1.0e9;         // when the store was destroyed or taken up
    double ExclusionHeldUntil = 0.0;     // Contested only: max(StoreLostAt, LastAttackTime + AttackWindow) + HoldAfterAttack, section 7.4
};

// Server settings for the exclusion ring and its hold, section 7.1. Every value is a starting default.
struct FExclusionSettings
{
    float BaseRadiusM = 20.f;            // ring around the nearest foundation or wall foundation of a kept base
    float GrowthM = 1.f;                 // added per GrowthStepPieces structural pieces
    uint32 GrowthStepPieces = 25;
    float CeilingRadiusM = 60.f;
    float UnkeptRingM = 3.f;             // ring an unkept connected structure holds clear
    uint32 UnkeptRingMinPieces = 15;     // ... once it has this many pieces
    float AttackWindowMin = 5.f;         // a base is under attack while a piece was damaged by another player this recently
    float HoldAfterAttackMin = 60.f;     // the ring and the lock outlast the attack, or a lost store, by this long
    float FirstStoreWindowMin = 30.f;    // on a never-kept base, only its builders may set the first store this long after the latest placement
};

struct FBaseRecord
{
    uint64 BaseId = 0;                   // world-unique
    FVector Origin;                      // world position, large world coordinates
    FQuat Rotation;
    FGameplayTag Biome;                  // sampled once at the base origin
    FGuid CarrierCreature;               // valid for a base on a creature, section 9
    float CarriedWeightKg = 0.f;         // every piece's WeightKg plus container contents, kept current by the server (section 9)
    TOptional<FUpkeepRecord> Upkeep;     // unset on an unkept base
    FGuid Builder;                       // never-kept base only: the character or guild that placed its first piece, section 7.4
    double LastPlacedAt = -1.0e9;        // the latest placement by Builder; starts the first-store window
    uint32 NextPieceId = 1;
    TArray<FPieceRecord> Pieces;         // sorted by PieceId
};
```

A base is any connected set of pieces. Pieces placed with no connection to an existing base start a new one, and a removal that splits a base's piece graph in two splits the record (section 7.1). `FBaseRecord::Upkeep` is set once a store has been set and filled on the base (section 7.4); a base without it is unkept, and section 7.5 governs its pieces. In the [world state database](<Server-architecture (Technical).md#3-master-server-implementation>) each piece is one row keyed by world, base, and piece id, so a raid that breaks a dozen walls is a dozen small updates in the [delta stream](<Server-architecture (Technical).md#81-delta-state-updates>).

### 2.4 Kit Specification

A snap rule says which points may meet; it cannot say whether two meshes fit when they do. Every piece family therefore ships with a dimensional and interface brief before it is modelled, and the brief is the contract between the definition, its sockets, its collision, and its art. It fixes the nominal box of the piece on the 3-metre building module and its pivot; the local axes, with the direction a wall's thickness and length run; the mating planes, the faces that carry snap points and must be flat and lie exactly on the box, while relief, chipped edges, and gaps between planks are cut into the box and never added outside it; and the overlaps expected where pieces meet. For openings it fixes the clear size and the height of the sill, with no threshold across a doorway. For a door it fixes the hinge edge, the pivot relative to the frame, the clearance on each edge, and the arc the leaf sweeps, which must stay clear of the frame's snap volumes. For every fitting it fixes the socket it seats in and the envelope it must stay inside: a window frame fills the reveal of its opening, glass sits in the frame's rebate, shutters hang from the frame's hinge edges and fold flat against the wall face, and a trim lies within a few centimetres of the face it dresses. Because the wall carries none of these, its opening is finished as a clean reveal that reads as complete with nothing fitted. For stairs it fixes the rise and run, the landing, and the headroom over every tread; for roofs the pitch, the structural depth, the cut of the ends, and how two panels meet at a ridge. For every family it fixes the collision openings, which must agree with the visible ones so that a character walks through exactly what it sees to be open.

The brief also records the status of each value. Values already settled by the system are approved. Values chosen so that a new family could be modelled at all are provisional until play has tested them, and a provisional value is never read as design canon merely because a mesh was built to it.

| Dimension | Value | Status |
|---|---|---|
| Building module | 3,00 m | Approved |
| Foundation | 3,00 x 3,00 m, pivot at the centre of the top face; beneath it a skirt at least 1,00 m deep, a variable-depth mesh that deepens by the raise height and by the fall of the ground it hides, so that it always reaches the earth | Approved |
| Wall foundation | As thick as a wall (0,30 m) and 3,00 m long, with a 1,50 m half-length; pivot at the centre of the top face; the same variable-depth skirt as a foundation; carries a wall, a fence, or a palisade | Provisional |
| Wall | 0,30 x 3,00 x 3,00 m, pivot at the bottom centre, thickness along X and length along Y; stands centred on a foundation edge and overhangs it by 0,15 m | Approved |
| Ceiling and floor | 3,00 x 3,00 x 0,20 m, pivot at the centre of the top face, which is the walking surface; one piece seen from either side | Approved |
| Pillar | 0,50 x 0,50 x 3,00 m, pivot at the bottom centre; walls meet each face at its centre or flush with either corner | Approved |
| Doorway | 1,20 m wide, 2,28 m high, no threshold | Provisional |
| Door leaf (fitting) | Pivot on the hinge edge of the door frame, 0,01 m of clearance on each edge | Provisional |
| Half-width pieces | Wall, foundation, and floor at 1,50 m along the run, same height and depth as the full pieces, with snap points on the same 1,50 m half-module so two halves equal one full piece | Approved |
| Opening positions | Each single-opening wall (window, door, gate, hatch, paired windows) exists with its opening centred and offset to the left and to the right, the offset leaving at least 0,30 m of wall to the nearer edge. The double doorway and the large window exist centred only, since a 3,00 m wall leaves them no room to offset. A half-width wall exists solid only: no standard opening leaves 0,30 m of wall on each side of it | Approved |
| Window opening | 1,20 m square, sill at 1,02 m; a bare reveal through the full wall thickness | Provisional |
| Large window and paired windows | Large window 2,10 m wide and 1,50 m high, sill at 0,90 m, centred only; paired windows two 0,90 m square openings with a 0,30 m pier between | Provisional |
| Great-window pieces | Full walls of the masonry materials only, 3,00 x 3,00 m sections whose opening runs to the edges it shares with the next piece of the same window; a 0,60 m jamb on each outer edge and a 0,25 m mullion centred on every joint inside the opening, half on each piece; glass seats in a groove cut in the stone, with no frame and no shutter sockets. Shapes: a lancet one section wide and two to four high; a traceried window two or three wide and two to four high with a pointed head across its full width; a rose window two or three sections square. Each shape is built from sill, body, and head pieces for its width, and the rose from its ring pieces | Provisional |
| Great-window glass and grilles (fittings) | One panel per section, filling that section's part of the opening between jamb, mullion, sill, and head; grilles seat behind the glass on the same section | Provisional |
| Double doorway | 2,40 m wide and 2,28 m high on a full-width wall, centred only, taking two door leaves hung from the outer jambs | Provisional |
| Spiked wall-top (fitting) | Seats on the top edge of a full or half wall, the wall's length and thickness, with spikes rising 0,30 m above the wall top; refused on an edge that already carries a wall or ceiling | Provisional |
| Window frame (fitting) | Fills the opening's clear size, seated in the reveal with its outer face 0,05 m behind the wall face; sockets for glass in its rebate and for shutters on both outer hinge edges | Provisional |
| Shutters (fitting) | Two leaves, each half the opening's width, hung on the frame's outer hinge edges and opening flat against the wall face | Provisional |
| Stair | Fifteen rises and fifteen runs of 0,20 m, a rise of 3,00 m over a run of 3,00 m; headroom not yet tested | Provisional |
| Roof pitches | Every material's roof in three pitches over a 3,00 m run, each with matching gable ends and ridge, and as a flat roof: 27 degrees rising 1,50 m, 45 degrees rising 3,00 m, 60 degrees rising 5,20 m, and flat with a parapet edge and a fall of 0,05 m to its drain; 0,20 m of structural depth; two panels of one pitch turned 180 degrees make a ridge | Approved pitches, provisional dimensions |

The stair is the value most likely to change. A rise of 0,20 m per step over a run of the same length is steep and compact, and it has not been tested for movement feel, for the clearance a sprinting body needs, or for headroom under the next floor; [Movement](Movement.md) owns how a body takes steps and slopes, and the stair is revised to whatever that testing settles. The executable form of these dimensions, the constants a model generator checks every finished piece against, lives with the asset generators and is kept in step with this table rather than duplicated in the guide.

## 3. Snap Points and Placement

### 3.1 Snap Compatibility

Two snap points can meet when the registry's pair table holds a rule for their two types, and that rule also names the joint they form. A rule matches in either order, and each of its two tags matches a point's type hierarchically through the gameplay-tag tree, the most specific matching rule winning, so a handful of broad rules covers the kit: a wall bottom meets `Snap.Foundation.Edge` and `Snap.WallFoundation.Top` as a vertical joint, a ceiling edge meets `Snap.Wall.Top` and `Snap.Pillar.Top` as a lateral one, and a stair foot meets `Snap.Floor.Edge`. An upper-storey wall stands on `Snap.Wall.Top` or on a ceiling edge as a vertical joint, so a tower of stacked walls loses stability slowly while a floor laid out from a wall pays the lateral loss. Frame and beam points meet only wall, floor and ceiling faces: there is no rule that pairs a beam point with a beam point, so a chain of beams cannot be built and support never travels along one; a crossbeam that crosses a post on the same wall face gets its notched variant from the two pieces' positions on that face (section 4.1), not from a link between them. The joint is a fact about the pair: the top of a wall is a vertical joint for a wall stacked on it and a lateral one for a ceiling laid across it, and a pillar under a ceiling forms a lateral joint, which is what lets a pillar carry a span back to green. Pillars carry three points on every face at every height step — centred, flush left, and flush right — which gives the specification's choice of a wall meeting a post in its middle or at either outer corner, from any of four sides. Walls carry frame points along their edges, middle, and quarter lines on both faces for posts, crossbeams, braces, lintels, and face fittings such as trims. Openings carry fitting sockets in their reveal for a frame, a door or gate leaf, a hatch, or bars, and fittings carry sockets of their own for the fittings that seat in them, so a window builds outward from the hole: frame, then glass, then shutters. Where on a piece's box each point sits is fixed by the [kit specification](#24-kit-specification), and a rule in the pair table is only as good as the mating planes it joins.

### 3.2 Candidate Selection on the Client

While a piece is in hand, the client gathers every snap point on pieces within reach whose type the held piece can meet, transforms each into world space, and lights them all as markers. Each marker is drawn offset just outside the owning piece's surface, along the joint's axis, as a small arrow, and a pillar face's centred, flush-left, and flush-right points carry three distinct colours; neither depends on the snap point's own transform, which can lie inside the piece. The candidate nearest the builder's aim ray becomes the highlighted one, its snap type is passed to the HUD to be named on screen, and a cycle input steps through the others at the same spot in order of distance, breaking ties by piece id and snap index so the order never flickers. The preview is placed by aligning one of the held piece's snap points to the chosen candidate, then rotated by the piece's allowed rotation steps.

The client never sends that transform. A placement request names the target base, target piece, target snap index, the held definition, its own snap index, the rotation step, and the finish, and the server recomputes the transform from the same baked data. A forged position cannot be placed, and the server's transform is the one recorded and replicated, so a client's preview never drifts from what stands.

Free-standing pieces — the first foundation of a base, wall foundations on open ground, pillars, and placeables — have no target snap, so their requests carry a transform, which the server clamps to reach and validates on its own terms.

### 3.3 Ground Contact

Every foundation touches the ground, and every foundation is a stability source. The server samples the terrain under the foundation's four corners and centre with [`UWorld::LineTraceSingleByChannel`](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWorld) against the landscape channel. When the highest and lowest samples differ by no more than the definition's `GroundSkirtCm`, the foundation is level with its highest sample, its skirt hides the gap below, and it is flagged `GroundSupported`. When the ground falls away further, the placement is refused with a reason code: there is no joint that lets a foundation hang over falling ground held by its neighbour. A foundation snapped down a slope runs the same test and settles to its own highest sample, stepping down from its neighbour, so a terrace of foundations follows the hill. Where the slope is too steep for any foundation, the builder sets pillars into the ground and lays floors across them.

A pillar is a ground source only when its foot rests on terrain, within the same tolerance. A pillar whose foot is on a foundation, a floor, or a ceiling is an ordinary vertical joint, so stacking storeys on pillars loses stability at every level instead of restarting at full strength.

A free-standing foundation, one with no target snap, may be raised above flush by up to the definition's `MaxRaiseCm`, 100, in steps of `RaiseStepCm`, 10. The skirt is a variable-depth mesh, so it deepens by the raised height on top of the depth the ground gap needs: the foundation still touches the ground, passes the same test, and stays a source, and the raise does not count against `GroundSkirtCm`, which measures only the ground spread the skirt must hide. A wall foundation takes the same skirt, the same ground test and the same raise. Anything snapped to a raised foundation inherits the raise offset through the snap, applied on top of the ground height the new piece settles to.

### 3.4 Server Validation

The server accepts a placement only when every check passes, in an order that puts the cheap checks first:

1. **Item.** The builder holds the piece item, which is consumed only when the placement commits.
2. **Reach.** The computed transform lies within the builder's reach.
3. **Rights and ring.** The rights of the target are read by one rule, in this order. A base on a carrier creature follows the carrier rule of section 9: the leviathan's keeper, or the turtle's store holder, and nobody else, siege pieces excepted. Any other placement is refused when its location lies inside the exclusion ring of a base whose upkeep is paid and the builder is neither that base's owner nor in the owner's guild (section 7.1), unless the piece is a siege piece, and when it lies inside the 3 metre ring of a connected structure of 15 or more unkept pieces and does not snap to that structure (section 7.5). The distance is measured to every foundation and wall foundation of the base, so palisades and fences hold the ring like any floor. Outside every ring, and on an unkept or ownerless base, anyone may build. A foundation that would restart a base is subject to the same ring test.
4. **Restricted ground.** The piece does not overlap a resource node, a road, or the protected ground of an NPC settlement or great city. Roads and protected ground are authored exclusion volumes in the level; resource nodes are found with [`UWorld::OverlapMultiByChannel`](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWorld) against their collision channel.
5. **Snap.** The two snap points are covered by a rule in the pair table. Snap points are not occupied: any number of links may meet at one point, and double placement is stopped by the overlap test that follows.
6. **Overlap.** The piece's `CoreBounds` does not intersect another piece's core, a character, or a creature, tested with `OverlapBlockingTestByChannel`. Core bounds are shrunk so that pieces meeting at a joint, which are expected to overlap at their edges, never fail this test, and the same test refuses a second ceiling slid into a span from another edge.
7. **Ground.** A foundation passes the ground test of section 3.3 and a raise within range.
8. **Stability.** The stability the piece would receive (section 5.1) is above zero. A fitting skips this check and passes instead when its host snap point exists and is not already filled by a fitting of the same socket type.
9. **Ceiling.** The base has room under its own piece ceiling, kept or unkept, or its creature's piece budget. The ceiling is held as an integer count of thirds, three to a piece, and each piece counts at its `CeilingThirds`, so a fitting takes one third by default and three fittings fill exactly the place one piece would, with no floating-point drift.

A rejected request returns a reason code so the preview can show why, such as restricted ground, another base's ring, or a piece that would not stand.

### 3.5 Placeables and Fittings

A fitting is placed like a structural piece, by aligning one of its snap points to a candidate socket, so its request carries no transform; the only candidates offered are sockets whose type is in the fitting's `HostSockets`. The record stores the host's piece id. Interactive fittings keep their state in the `Open` and `Barred` flags, changed by a use request that the server checks for reach and, for barring, for the user standing on the inner side of the host. Every use request on a fitting or container of a base that has a store, a deed, or a carrier keeper also passes an access check beside the reach check: the server reads the base's `FUpkeepRecord` from the host piece and admits the request only from the base's owner or a member of the owner's guild, as read in section 7. The lock holds for as long as the ring does: a `Contested` base keeps it until `ExclusionHeldUntil` (section 7.4), and the check passes for everyone only while the base is `Ownerless` or `Lapsed`, and for an unkept base. A request from anyone else is refused, so a kept base is closed whenever its owners are away, and the only ways past a closed door, hatch, shutter or chest are to break it or to go around. On an outskirts plot the check applies to interactive fittings only and is skipped for containers (section 11). There are no lock items, keys or lockpicking, so barring stays a state set from the inside on top of the access rule. Each fitting's `BlocksClosed` and `BlocksOpen` set the collision responses of the opening it fills on the pawn, projectile and melee-trace channels, so the host opening's navigation and collision follow the fittings in it: a window with nothing fitted, or with its shutters open and no glass or bars, is a gap a body can climb through (section 6.5).

Stations, chests, beds, hearths, troughs, furniture, and decoration are placed freely. The client offers fine rotation steps, small nudges, alignment to the surface normal under the aim point, and an optional light grid in the host piece's local frame; the request carries the final transform and the id of the host piece it rests on or hangs from. The server checks reach, rights (the ring test of section 3.4 applies to the host's location like any piece), and overlap, and that the placeable's footprint actually touches its host. Placeables take no part in the stability graph.

### 3.6 Replacing, Refinishing, and Removing

Upgrading is removal followed by placement, exactly as the specification describes, so there is no upgrade code path. Removal by a rights holder deletes the record, returns half of the piece's materials, rounded down and capped at the piece's own `WeightKg`, to the remover's inventory or the ground at their feet, and runs the stability removal pass, which is what opens the moment of weakness the specification describes. The fittings hosted on a removed piece return whole to the remover's inventory as items at their stored condition, and their records go in the same commit. A finish change is available to anyone with rights, in place, on any piece. It rewrites the record's `Finish` and nothing else: health, stability, links, hosted fittings, and piece id are untouched, and clients swap the instance into the component for the new finish's mesh. A finish only ever changes the surface of the same part; anything that adds geometry beyond the piece's box is a separate definition.

### 3.7 Patterns

A pattern is a saved group of pieces, stored per character. Sharing one with a guild copies the record to the guild's shared list, from which any member can place it; a pattern is never an item. It holds no materials and no world state, only shape:

```cpp
USTRUCT()
struct FPatternEntry
{
    GENERATED_BODY()

    UPROPERTY() FPrimaryAssetId Definition;
    UPROPERTY() FName Finish;
    UPROPERTY() int16 ParentIndex = -1;      // the entry it snaps to; -1 for the pattern's anchor piece
    UPROPERTY() uint8 ParentSnap = 0;        // snap index on the parent
    UPROPERTY() uint8 OwnSnap = 0;           // snap index on this piece
    UPROPERTY() uint8 RotationStep = 0;
};

USTRUCT()
struct FBuildingPattern
{
    GENERATED_BODY()

    UPROPERTY() FText Name;
    UPROPERTY() TArray<FPatternEntry> Entries;   // ordered so every parent precedes its children: bottom up, structure before fittings
};
```

Because every entry is recorded as a snap onto an earlier entry, a pattern carries no transforms and can be rebuilt anywhere its anchor can snap. The client previews the whole group from the anchor's candidate socket. Placing it sends one request naming the anchor's target and the pattern; the server walks the entries in order and runs each through the ordinary validation of section 3.4 with the entries before it already committed, consuming the builder's item for each. An entry whose item the builder does not hold, or which fails a check, is skipped together with every entry that depends on it, and the reply lists the skipped entries so the client can leave them as outlines to fill later. One pattern placement is one batch in the delta stream. The patterns behind an NPC style in [Settlement Generation (Technical)](<Settlement-generation (Technical).md>) use the same structure, resolved by the settlement builder instead of a character's inventory.

## 4. Clean Joints

### 4.1 Neighbour-Aware Variants

Each finish of a piece carries a table of mesh variants keyed by what occupies each of its joint slots. A wall has slots for its two ends, its top, and its bottom; each slot reads as empty or as the joint class of the piece snapped there, such as straight wall, corner wall, pillar centred, pillar flush, or beam. A wall whose right end meets another wall at ninety degrees resolves to its corner variant, a wall with a third wall arriving resolves to its T-junction, a run that stops resolves to its end cap, and a beam crossing a post resolves to its notched form.

```cpp
USTRUCT()
struct FJointVariant
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere) TArray<FGameplayTag> SlotPattern;   // one entry per joint slot; empty tag = wildcard
    UPROPERTY(EditAnywhere) TSoftObjectPtr<UStaticMesh> Mesh;
};

USTRUCT()
struct FPieceFinish
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere) FName Finish;
    UPROPERTY(EditAnywhere) TSoftObjectPtr<UStaticMesh> DefaultMesh;
    UPROPERTY(EditAnywhere) TArray<FJointVariant> Variants;     // first full match wins; authored most specific first
};
```

Variant tables are authored within a material only. A joint slot whose neighbour is of another material reads as empty, so the piece shows its plain end or edge there and the two materials meet at a hard edge; the overlap priority of section 4.2 still keeps the surfaces from flickering, and a builder who wants the seam hidden places a post, pillar, or trim over it. This keeps the variant count linear in the number of materials instead of growing with every pair.

Variant resolution is a pure function of a piece's record and its linked neighbours' records, so it runs only on clients, only for the changed piece and the pieces linked to it, and never needs replicating. Every client holding the same records shows the same joints. Collision always uses the piece's default shape, so a visual variant can never change where a character can walk.

### 4.2 Overlap Priority

Where two surfaces still overlap after variants are resolved, the piece with the higher `OverlapPriority` keeps its surface and the other hides the overlapped part; equal priorities resolve to the lower piece id, so the outcome is deterministic. Pillars outrank walls, walls outrank frames, beams, and fittings, and wall foundations outrank floors, which is what keeps a floor tucked under a wall foundation from showing through it.

The hiding is done in the material. Each instance carries [per-instance custom data](https://dev.epicgames.com/documentation/unreal-engine/instanced-static-mesh-component-in-unreal-engine) set through `SetCustomDataValue`, and the piece's masked material discards pixels inside the winning neighbour's core box, passed in the instance's local space. [Nanite](https://dev.epicgames.com/documentation/unreal-engine/nanite-virtualized-geometry-in-unreal-engine) supports masked materials on instanced meshes, but their cost on a large base has not been measured and needs prototyping. A [pixel depth offset](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/EPixelDepthOffsetMode) on the losing surface is the fallback to test; Epic gives no guidance on using it against overlapping geometry, and community reports of its limits, such as shadows ignoring it, are unverified.

## 5. Stability and Collapse

### 5.1 The Rule

Stability is an integer from 0 to 1000. A piece flagged `GroundSupported`, which is every foundation and every pillar whose foot is on terrain, and a creature foundation are sources at 1000. Every other structural piece takes the best value any linked neighbour offers it, where a neighbour offers its own stability minus the receiving piece's material loss for that joint's kind, scaled by the receiving piece's `LossScale`:

```
Stability(P) = 1000                                                    if P is a source
Stability(P) = max over links L of  Stability(L.Other) - Loss(Material(P), L.Joint) × LossScale(P)   otherwise, floored at 0
```

Because the loss belongs to the receiving piece's material, a timber balcony on a stone wall spans like timber, and a stone tower on timber pillars loses height like stone. Frames and beams are ordinary members of the graph, with their own small `LossScale`. Great-window pieces carry a reference `LossScale` of 2,0, so every section of a window costs twice what a solid section of the same stone does, and their open body and head pieces offer no floor, ceiling, or roof sockets on the faces the opening takes away. Placeables and siege pieces are outside it.

The reference tuning reproduces the specification's worked example exactly, in unit tests and over the network, with the bands at blue from 900, green from 600, yellow from 350, and red below: see [section 12](#12-design-validation-cases).

### 5.2 Local Recalculation

Placing a piece only ever raises values. The server computes the new piece's stability from its links, then pushes it onto a queue and relaxes outward: any neighbour that would receive more than it holds is raised and queued in turn. The pass stops where nothing changes, which in practice is within a few joints.

Removing a piece is the harder case, because a piece that drew its value from the removed one may have another path to the ground. The server uses the two-phase method common in voxel lighting. The first phase walks outward from the removed piece and marks a piece dirty when its stored value is exactly what a dirty or removed neighbour offered it; integer losses make that equality test exact. The second phase reseeds every dirty piece from its clean neighbours and relaxes the dirty set with a max-priority queue, so each piece ends with its best surviving path. Dirty pieces left at zero collapse.

```cpp
void FStabilityGraph::Remove(FBaseRecord& Base, TConstArrayView<uint32> Removed, TArray<uint32>& OutCollapsed)
{
    TSet<uint32> Dirty;
    TArray<uint32> Walk;
    for (const uint32 Id : Removed)
    {
        Dirty.Add(Id);
        Walk.Add(Id);
    }

    // Phase 1: find every piece whose value came through a removed or dirty piece.
    while (Walk.Num() > 0)
    {
        const FPieceRecord& From = Base.Piece(Walk.Pop());
        for (const FPieceLink& Link : From.Links)
        {
            FPieceRecord& To = Base.Piece(Link.OtherPiece);
            if (!Dirty.Contains(To.PieceId) && !IsSource(To) && InGraph(To)
                && (To.Stability == 0 || To.Stability == Offer(From, To, Link.Joint)))   // 0: loaded without support
            {
                Dirty.Add(To.PieceId);
                Walk.Add(To.PieceId);
            }
        }
    }
    for (const uint32 Id : Removed)
    {
        Dirty.Remove(Id);
        Base.Piece(Id).Stability = 0;   // removed pieces offer nothing; the caller deletes their records after the pass
    }

    // Phase 2: reseed dirty pieces from clean neighbours, then relax inside the dirty set.
    TArray<TPair<uint16, uint32>> Heap;   // (stability, piece), max-heap
    for (const uint32 Id : Dirty)
    {
        FPieceRecord& Piece = Base.Piece(Id);
        Piece.Stability = BestOfferFromClean(Base, Piece, Dirty);
        Heap.HeapPush({Piece.Stability, Id}, TGreater<>());
    }
    while (Heap.Num() > 0)
    {
        TPair<uint16, uint32> Top;
        Heap.HeapPop(Top, TGreater<>());
        const FPieceRecord& From = Base.Piece(Top.Value);
        if (Top.Key != From.Stability) { continue; }        // stale entry
        for (const FPieceLink& Link : From.Links)
        {
            if (!Dirty.Contains(Link.OtherPiece)) { continue; }
            FPieceRecord& To = Base.Piece(Link.OtherPiece);
            const uint16 Offered = Offer(From, To, Link.Joint);
            if (Offered > To.Stability)
            {
                To.Stability = Offered;
                Heap.HeapPush({Offered, To.PieceId}, TGreater<>());
            }
        }
    }

    for (const uint32 Id : Dirty)
    {
        if (Base.Piece(Id).Stability == 0) { OutCollapsed.Add(Id); }
    }
}
```

Both passes touch only the pieces whose values actually change, which is the property the specification asks for. A piece removed at the edge of a large hall visits a handful of records; a pillar under a three-span balcony visits the balcony. The worst case, a key pillar under a whole wing, is bounded by the wing and by the base's piece ceiling. A base loaded from storage runs one full pass over itself, as section 10.3 sets out.

### 5.3 Collapse and Falling Rubble

Collapsed pieces are removed in the same commit that destroyed their support. Removing a piece at zero changes nobody else's value, because a piece at zero offers nothing, so collapse needs no second stability pass. Each collapsed piece then drops rubble: the server finds the pieces beneath its footprint with an overlap test against the building channel and applies crushing damage scaled by the collapsed piece's weight. That damage can destroy further pieces, which run their own removal pass in turn. Cascades are processed in waves with a per-tick budget, continuing on the next tick when the budget is spent, so the collapse of a keep plays out over a few frames rather than stalling the region.

What a player sees fall is cosmetic and drawn by each client. Every piece mesh in the kit has a pre-fractured [Chaos Destruction](https://dev.epicgames.com/documentation/unreal-engine/physics-in-unreal-engine) Geometry Collection beside it, fractured to suit its material: stone into blocks, timber into splinters and planks, thatch into loose bundles. When a replicated removal arrives for a piece destroyed by damage or collapse, the client hides the instance and spawns its Geometry Collection in its place, with an initial impulse from the damage kind — outward from the blast for explosive damage, down and away from the support that failed for a collapse — and a dust and debris effect. Fragments are client-side physics bodies that collide with the world and each other but never with characters' movement, so two players may see a chunk land in different places without consequence. They sleep, then sink and fade after a reference of 30 seconds, and each client caps the live fragment count, removing the oldest first. The rubble damage that matters is the server's overlap test above, never a fragment.

Fittings are not visited by the cascade: a fitting whose host is removed goes with it and drops as a damaged item. A placeable whose host piece collapses is not destroyed with it: it drops as an item at its stored condition, damaged by the fall, and, if it is a container, its contents spill into a loot pile at the same spot, which the inventory system creates under the same rules as any other pile.

### 5.4 What the Builder Sees

The placement preview colours itself from the stability its target joint would give it, predicted on the client from the replicated stability of the neighbour, and the server's result replaces it on commit. The builder's hammer view colours every built piece from its replicated value. Both use the same banding: blue near 1000, then green, yellow, and red as the value falls, with the band edges set in one shared curve asset so the preview and the hammer can never disagree.

## 6. Damage, Fire, and Repair

### 6.1 Damage Kinds and Resistance

All damage to pieces enters through one server function, whatever the source: a raider's axe, a ram, a catapult stone, a [Fireball](Magic/Spells/Fire/Fireball.md), a great creature's weight, or falling rubble. The caller names the kind and amount; the function multiplies the amount by the material's `Resistance` for that kind, subtracts it from health, stamps `LastDamageTime`, sets `Burning` when fire meets a flammable material, and sends a piece at zero health through the removal pass of section 5. When the instigator is a player who is neither the base's owner nor in the owner's guild, the function also stamps `FUpkeepRecord::LastAttackTime` on the base, which is the signal that keeps the exclusion ring up during a raid (section 7.4). Weathering, decay, and a collapse the owner caused stamp nothing. A falling tree is not a source: the felling rules of [Gathering](Gathering.md#noise-and-risk) crush bodies under a trunk, and the trunk comes to rest against a building without calling this function.

Cutting, crushing, fire, explosive, and earth damage come from the systems that own their sources: weapons and tools under combat, spells under [Magic](Magic.md), siege engines as siege pieces, and creatures under their AI. A creature's brain calls this same entry point with the crushing kind (and the fire kind for a dragon's breath), as [Taming and Control (Technical)](<Taming-and-control (Technical).md#7-creature-ai-architecture>) describes. Explosive and earth effects are area effects; the caller gathers the pieces in its radius through the query subsystem and applies its own falloff before calling in. NPC buildings use the same material assets, so a raider's axe meets the same resistance on an NPC wall, while how damage to an NPC building is tracked and rebuilt stays with [Settlement Generation (Technical)](<Settlement-generation (Technical).md#6-damage-collapse-and-rebuilding>).

### 6.2 Fire

A burning piece loses health on a fixed tick, scaled by its fire resistance, until its health reaches zero, a player puts it out, or rain reaches it. On each tick it may ignite each flammable piece it is linked to, so fire moves along the joint graph from timber to timber and stops at stone. Rain is read from the weather system's precipitation state at the piece and applies only to pieces with no cover above them, found with the same roof query that shelter uses (section 8), so a fire inside a roofed timber hall keeps burning through a downpour. Burning is a flag on the record, replicated like any other change, and clients drive the flames from it. Fire outside the piece graph — burning ground, clinging liquid, smoke, and the wind that fans them — belongs to [Fire (Technical)](<Fire (Technical).md>): a burning patch attached to a piece sets `Burning` on a flammable one and only scorches a stone one, and a burning ground cell sets it on the flammable pieces it overlaps. Because one lit timber piece can in time take everything of timber joined to it, a stone piece between two timber runs is a firebreak that a builder can plan for.

### 6.3 Repair and the Lockout

Repair with a hammer restores a set amount of health per repair action, in exchange for the materials of the piece, and works during a fight. Each action restores a fixed amount that depends on the piece's material tier, never more than the piece's maximum. The amounts are defaults a server may override, as a share of the 1000 base health before `HealthScale`: 50 for the light tier (thatch and hide, clay and adobe, rough timber), 40 for worked timber, timber and plaster, and brick, 30 for stone masonry, and 20 for reinforced and warded stone. A repair is refused only while the piece itself is being struck: `Now - LastDamageTime` shorter than the strike window, a default of 3 seconds a server may override, so a piece taking steady blows cannot be mended and every blow extends its block. The block is per piece and applies to no other, which means defenders can repair the far side of the base, and every piece but the one under attack, during a raid on the gate. Nothing else limits repair, and no raid window, offline protection or timer exists beyond it, so a base's survival is decided by its health, its layout, and its defenders. Upkeep never repairs combat damage: it offsets weathering only (section 7.2), so health lost to a weapon, fire, or rubble returns only through the hammer.

### 6.4 Siege Pieces

Siege pieces are the only pieces an outsider can place inside the exclusion ring of a kept base. They snap to their own points, such as a ladder's foot to the ground and its head to a wall top, and every one is placed with an `ExpiresAt` a short time ahead, after which it is removed. They do not count against the piece ceiling or the base's size for the ring and the upkeep, and sit outside the stability graph. A ram or a siege engine is a placed piece that its operators then use; its operation belongs to combat, and only its placement, health, and expiry belong here.

### 6.5 Fittings Under Attack

A fitting is a damageable record with its own health, so a raider who studies an opening attacks what fills it. The caller of the damage function of section 6.1 names the fitting's piece id, the material's resistance applies, and a fitting at zero health is deleted with no stability pass, because it carries none. The host wall is untouched: its health, its stability and every neighbour's are unchanged, and the opening simply takes the response of whatever is left in it. Glass has a health so low that the first blow breaks it. Passage is decided per kind and per state by the `FFittingBlocks` carried in the definition, which sets three collision responses on the opening: the pawn channel for a body, the projectile channel for arrows and bolts, and the melee trace channel for a thrust or swing reaching through.

| Fitting, in its state | Body | Projectile | Melee reach |
|---|---|---|---|
| Nothing fitted, or destroyed | Passes | Passes | Passes |
| Frame alone | Passes | Passes | Passes |
| Glass, intact | Stopped | Stopped | Stopped |
| Shutter, door leaf, gate leaf or hatch, closed or barred | Stopped | Stopped | Stopped |
| Shutter, door leaf, gate leaf or hatch, open | Passes | Passes | Passes |
| Iron bars | Stopped | Passes | Passes |
| Spiked wall-top | Passes, wounded and slowed | Passes | Passes |

Shutters therefore stop the arrow that bars let through, bars stop the body that a bare window would not, and a spear thrust reaches past bars to the defender behind them. The spiked wall-top applies its effect on contact: a body that crosses its volume, by ladder, grapnel or any other route, takes a wound through the damage and wound entry points of [Health and Wounds](Health-and-wounds.md) and a movement slow that lasts while it is inside the volume, and the fitting itself takes no damage from being crossed. The table is the server's truth for line traces from combat as well as for movement, so the opening a raider sees through is the opening an arrow passes through.

## 7. Upkeep, Exclusion, and Decay

Nothing here claims ground. A base's upkeep store pays for the base, and a ring around its foundations keeps strangers from building against it. Both are properties of one `FBaseRecord`, and no table of areas exists in the world.

### 7.1 The Exclusion Ring and Building Rights

A base is kept while its `FUpkeepRecord` is `Active`, `Starving`, or `Contested` and, for `Contested`, while `Now` is before `ExclusionHeldUntil`. The ring of a kept base has a radius that depends on the base's size, with `n` the number of its structural pieces (fittings, placeables and siege pieces are not counted) and `FExclusionSettings` giving the starting defaults:

```
Radius(base) = min( CeilingRadiusM, BaseRadiusM + GrowthM × floor(n / GrowthStepPieces) )     // 20 m + 1 m per 25 pieces, to 60 m
```

A point is inside the ring when its horizontal distance to the nearest foundation or wall foundation of the base is below the radius. Only those two families anchor the ring, since they are the pieces that stand on the ground; a wall foundation counts as a piece like any other, in `n` and as an anchor, so a palisade grows and holds the ring it stands in. The query subsystem keeps the world-level index of base bounds from section 8, and `ExclusionAt(Location)` is a bounds lookup widened by the ceiling radius followed by a distance test against the candidate base's anchor pieces in its spatial hash, so it costs a few comparisons and no world grid of discs is stored. Building rights inside a ring belong to the base's owner and to every member of the owner's guild, read from the [Guilds and Factions](Guilds-and-factions.md) system; this guide stores no grants of its own, and every member holds the owner's rights in full. The radius is recomputed whenever `n` changes. The ring is only a distance test: it has no record of its own and no owner apart from its base.

Connectivity is checked whenever a removal could split the graph. The server walks from the store's foundation, bounded by the base, and any pieces it cannot reach split off into a new base record with no `FUpkeepRecord`, whose foundations, wall foundations and pillars start the expiry timer of section 7.5. A split with no store on either side leaves two unkept bases.

A base can straddle the line between two regions. The region that holds the upkeep store owns the whole base record, its stability graph, and its upkeep; while the base has no store, the region holding its lowest piece id owns it. The neighbouring region keeps only the replicated view of the pieces on its side, and a placement, removal, or repair requested there is forwarded to the owning region, which validates it and returns the result. If a replacement store (section 7.4) is placed in the other region, ownership of the whole base moves there as a unit.

### 7.2 The Upkeep Ledger

Upkeep is not simulated per day. The base's `FUpkeepRecord` stores, for each upkeep material, the day on which the upkeep store's stock of it will run out, and that day is recomputed only when the stock, the set of pieces, or the owner's holdings change.

```
DailyNeed(item)   = HoldingFactor(owner's base count) × SizeFactor(structural piece count)
                    × Σ over structural pieces  UpkeepPerPiece(material, item) × BiomeExposure(material, base biome)
Line(item).PaidUntilDay = Now + Stock(item) / DailyNeed(item)
```

`SizeFactor` is a curve that rises with the piece count and rises faster for very large bases. Only structural pieces are summed: fittings and placeables count toward the piece ceiling but pay nothing. `HoldingFactor` is a curve over the number of kept bases the same owner holds, 1 for the first and rising with each further one, so the owner's second base costs more than its first and its fifth more than its fourth. Only `Standard` upkeep records with a store count: an outskirts plot (section 11), an unkept base, and a base whose store is lost are not in the count. The count is kept in a per-owner index beside the base-bounds index of section 8. When it changes, each of the owner's bases settles its draw-down at the old rate and recomputes its lines at the new one, in the same lazy way as for any other change.

The lines make a shortage local. A material whose line runs dry starves only the pieces whose definitions list that material in `UpkeepPerPiece`; pieces made of materials still in stock keep being maintained. Each line has its own `StarvingSinceDay`, and a piece is `Decaying` only while a line it depends on is starving.

The stock is drawn down lazily: whenever the upkeep store is opened, a piece changes, or a daily housekeeping pass visits the base, the elapsed days' worth of each material is removed and its line recomputed. Weathering is folded into this ledger rather than simulated alongside it. While upkeep is paid, the store is keeping every connected piece in repair, so weathering appears as cost — scaled by the material's exposure to the base's biome, which is how untreated timber in the [Jungle](Biomes/Jungle.md) becomes an expensive habit — and never as lost health. That is all upkeep does: it offsets weathering and mends nothing that a weapon, fire, or falling rubble has done. The specification's other biome challenges find their homes in the same data: rot and flooding in the [Jungle](Biomes/Jungle.md) and [Swamp](Biomes/Swamp.md) are high `BiomeExposure` entries for untreated materials, while treated timber and waterproof materials carry low ones; snow loads and avalanches in the [Tundra](Biomes/Tundra.md) and [Mountain Range](Biomes/Mountain-range.md) are likewise a heavier weathering cost on weak materials, answered by reinforced materials; and the cold itself is answered by `Insulation` and by `HeatOutput` from hearths and braziers, the specification's heated foundations being a foundation definition with a `HeatOutput` of its own. The same catch-up arithmetic serves a base whose region nobody has visited for a week, which is what the shared-clocks item in the [Design Backlog](Design-backlog.md) asks of every absent system.

### 7.3 Decay from the Outside In

When any line's `PaidUntilDay` passes, the base enters `Starving` and weathering turns into lost health for the pieces that line feeds. A starving base keeps its ring and its lock, since it still has a store; only its pieces suffer. Decay is processed in daily steps, caught up on load in the same way as upkeep. Each step finds the base's exposed pieces with a coarse flood fill of open air from the edge of the base's bounds: a piece is exposed when it borders a cell the outside air reaches. Only exposed pieces on a starving line decay, each losing its material's `WeatherRate` scaled by its biome exposure, so weak materials go first. A piece that decays to nothing is destroyed through the ordinary removal pass and may expose the pieces behind it to the next step, which is what carries decay inward. The flood fill is a whole-base operation, but it runs only on bases that are already starving, once per in-game day, so it stays off the path that live building and raiding use.

After a fixed number of days in which every line has been starving, the base becomes `Lapsed`: its ring is gone, and any player may demolish its pieces and salvage their materials as if they held rights. A lapsed base takes a new store exactly as an ownerless one does (section 7.4). Refilling a material before the lapse returns its line to paid and stops decay on the pieces it feeds.

### 7.4 Losing and Replacing the Upkeep Store

The upkeep store is a piece with health like any other. It is an `UpkeepStore` family piece that can be placed only on a foundation of a base, one to a base, and only by someone with rights on that base; a creature base takes one only on a turtle's shell, and a leviathan deck takes none (section 9). Destroying it spills its materials as a loot pile like any container, and taking it up is the same loss without the spill. Either way the base moves from `Active` or `Starving` to `Contested` in the same commit:

```
StoreLostAt        = Now
StorePiece         = 0
every line         → starving since Now          // decay starts at once, as in a starving base
State              = Contested
ExclusionHeldUntil = max(StoreLostAt, LastAttackTime + AttackWindow) + HoldAfterAttack     // 60 minutes after the attack ends, or after the loss if no attack
```

Neither the lock nor the ring leaves with the store. While the base is `Contested` the access check of section 3.5 still admits only the `Owner` and the owner's guild, so raiders must break every door, hatch, shutter and chest they want past, and the ring stays up. Both hold while `Now` is before `ExclusionHeldUntil`, and every later hit on any piece by another player raises `LastAttackTime` and so pushes `ExclusionHeldUntil` out, which holds them for as long as the attack lasts and for the hour after it stops. A raider who rushes the store can therefore neither open the base nor place a piece against it. In that time the owner and the owner's guild, who alone can build inside the ring, can set a new store and fill it: the base returns to `Active` or `Starving` by its stock with the same `Owner`, and the new store's lines start from its stock.

When `Now` passes `ExclusionHeldUntil` with no store, the base becomes `Ownerless`: its ring and its lock are gone and anyone may place a store on its foundations. A store placed on an `Ownerless` or `Lapsed` base is placed freely. On a base that has never been kept, the placement is refused to everyone but `FBaseRecord::Builder` and the builder's guild while `Now` is before `LastPlacedAt + FirstStoreWindowMin`, so foundations still being laid cannot be taken by a quicker stranger; every placement by the builders moves `LastPlacedAt`, and a part split off a kept base (section 7.1) carries no builder and no window. A placed store takes the base the moment its stock covers one day of the base's need. The first store to do so wins: the server writes its placer into `Owner`, creates fresh lines, returns the state to `Active`, and drops every other store on the base as an item with its contents, so the race is decided by the first commit the owning region processes. The previous owner takes part like anyone else.

### 7.5 Unkept Pieces and Ceilings

A base with no `FUpkeepRecord`, or one whose upkeep has never been paid, is unkept. Its foundations, wall foundations and pillars carry an `ExpiresAt` a few days ahead and are destroyed when it passes, together with whatever their loss brings down; wall foundations, which carry fences and palisades, expire exactly as foundations do. Linking a piece to a kept base clears its timer, and splitting it off sets it again. An unkept base holds nobody off: its pieces are in no ring. The one exception is a connected structure of `UnkeptRingMinPieces` (15) or more pieces, which keeps a ring of `UnkeptRingM` (3 metres) clear of every piece that would not join it, measured from its foundations and wall foundations like a kept ring. A piece that snaps to the structure is part of it and passes, so extending an unkept hall is never blocked; only a separate piece placed beside it, to wall it in, is refused. Every base has a ceiling on its piece count, kept or unkept, so that an unkept base cannot be raised without limit in the few days it stands. Placeables count toward the ceiling, because its purpose is to bound what a region server must hold and replicate; they pay no upkeep, which is charged on structural pieces alone (section 7.2).

## 8. Spatial Queries for Other Systems

Other systems never read piece records directly. They call `UBuildingQuerySubsystem`, a server-side [`UWorldSubsystem`](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWorldSubsystem), which keeps a world-level index of base bounds and, inside each base, a spatial hash of pieces in base-local cells. Because queries run in base-local space, they work unchanged on a base riding a creature.

```cpp
struct FPlacedObjectRef
{
    uint64 BaseId = 0;             // the base the piece belongs to
    uint32 PieceId = 0;            // unique within that base
};

struct FShelterFacts
{
    bool bRoofed = false;          // a cover-providing piece lies straight above
    float Warmth = 0.f;            // summed heat from sources that reach this point in the same space
    float Coolness = 0.f;          // summed cooling from cooling sources that reach this point in the same space
    float Insulation = 0.f;        // mean insulation of the enclosing pieces, 0 in the open
};

UCLASS()
class UBuildingQuerySubsystem : public UWorldSubsystem
{
    GENERATED_BODY()
public:
    bool IsRoofed(const FVector& Point) const;
    FShelterFacts SampleShelter(const FVector& Point) const;
    void TroughsInReach(const FVector& Point, TArray<FPlacedObjectRef>& OutTroughs) const;
    bool HasClearance(const FVector& Point, const FVector& StandHalfExtents, float TurnRadius) const;
    bool AnyPieceInBox(const FBox& WorldBox) const;
    const FBaseRecord* ExclusionAt(const FVector& Point) const;      // the kept base whose ring contains the point (section 7.1), or null
    bool HasBuildRights(const FVector& Point, const FGuid& Character) const;   // ring test and, on a carrier base, the carrier rule of section 9

    DECLARE_MULTICAST_DELEGATE_TwoParams(FOnBuildingChanged, uint64 /*BaseId*/, const FBox& /*WorldBounds*/);
    FOnBuildingChanged OnBuildingChanged;

    float GetCarriedWeightKg(uint64 BaseId) const;             // FBaseRecord::CarriedWeightKg; 0 for an unknown base

    DECLARE_MULTICAST_DELEGATE_TwoParams(FOnCarriedWeightChanged, uint64 /*BaseId*/, float /*NewWeightKg*/);
    FOnCarriedWeightChanged OnCarriedWeightChanged;
};
```

Each query returns a building fact and leaves the judgement to the caller; the first four answer the specification's shelter conditions.

- **`IsRoofed`** walks the cells straight above the point within the base's bounds for a piece with `bProvidesCover`. Only roofs carry the flag, so cover is judged from the roofs above, as the specification says, and walls around a point never count.
- **`TroughsInReach`** returns every trough whose `ReachRadiusCm` contains the point. The trough's stock is held in the container its piece record names; how fast creatures eat from it is taming's concern.
- **`SampleShelter`** sums the heat of every hearth and brazier, and the cooling of every cooling source, whose reach contains the point and whose line to it, traced with `LineTraceSingleByChannel` on the building channel, crosses no wall. A cooling source is a placeable with a `CoolOutput` and a `ReachRadiusCm`, the exact mirror of a hearth, and it is what gives a heat-sensitive creature the "right climate" the specification asks for in the same way a hearth does for a cold-sensitive one. That unbroken line is how "the same space" is decided without computing rooms. It also returns whether the point is roofed, which is the shade, and the mean insulation of the pieces found by short horizontal traces around the point, which is what lets clay and brick keep a space cool. [Survival](Survival.md#temperature-and-exposure) can call the same query for a player's exposure.
- **`HasClearance`** tests a standing box and a turning cylinder against the building channel with `OverlapBlockingTestByChannel`, using extents the caller derives from the creature's body size. On top of a wall or in a yard, the same test tells flight whether a flyer has room to land.
- **`AnyPieceInBox`** answers whether any placed piece lies in a volume, which flight uses to keep a take-off run clear of structures.

Taming's shelter evaluation, described in [Taming and Control (Technical)](<Taming-and-control (Technical).md>), combines these with the creature's `FCreatureNeeds`. It does not poll: it re-evaluates the shelters inside the bounds passed to `OnBuildingChanged`, which the server broadcasts after every committed change, and reacts to trough stock changes through the inventory system.

## 9. Bases on Creatures

A base on a creature is an ordinary `FBaseRecord` whose `CarrierCreature` (the creature's `FGuid`) is set. It begins with a creature foundation, a piece family that can only be placed against the attachment socket authored on that species' skeleton — along the [Flying Leviathan](Creatures/Flying-leviathan.md)'s back for a deck, on the [Titan Turtle](Creatures/Titan-turtle.md)'s shell for a saddle structure. A creature foundation is a stability source, so everything above it follows the rules of section 5 unchanged. Each carrying species has a small `UCreatureBaseProfile` data asset naming its attachment socket, its piece budget, and a `bBondedKeeperHoldsRights` flag, true for the leviathan and false for the turtle. The budget is the piece ceiling of the base: for the leviathan it is the whole limit, and for the turtle it sets the ceiling of its kept base.

The base actor is attached to the creature's mesh at that socket, so its pieces' collision moves with the creature. Characters walking the deck ride it through the [Character Movement Component](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UCharacterMovementComponent)'s movement-base support, which keeps a character standing on a moving object based on it and can impart the base's velocity when they step or fall off.

Building rights on a leviathan's deck come from its keeper, read from its `FBondRecord`, rather than from an upkeep record; the base has no `FUpkeepRecord`, no store and no upkeep ledger, because the creature's care takes the place of upkeep. This is the carrier rule that step 3 of section 3.4 reads: for a base with `CarrierCreature` set, `HasBuildRights` consults the carrier's profile and the keeper alone, so no stranger can place a piece on a deck and the ring test of section 7.1 is never reached. Access to the deck's doors and containers follows the same keeper.

A turtle's base is an ordinary kept base. The bond is never read for rights: the base carries an `FUpkeepRecord` with a store, an upkeep ledger, and a piece ceiling from the profile, and rights, raiding, offline exposure, and decay all follow sections 3 and 7 unchanged, whether the turtle is bonded, wild, or abandoned. Its exclusion covers only the shell: the ring test measures to the shell's foundations in base-local space, the ring rides with the creature, and the base is left out of the world's base-bounds index for ground placements, so a walking turtle never keeps a ring on the ground it crosses, and a ground base's ring never stops the shell's holder building on the shell. Losing the store follows section 7.4, so a raid on a shell ends with the first new store set once the hour has passed, and a turtle's death destroys the base with it. The turtle has no entry in the shelter evaluation: its `FCreatureNeeds` carry no shelter requirement, so it is never judged sheltered or unsheltered.

The building system keeps the base's carried weight in `FBaseRecord::CarriedWeightKg` — the sum of every piece's `WeightKg` and the weight of the containers' contents as the inventory system reports it — and exposes it through `UBuildingQuerySubsystem::GetCarriedWeightKg`, broadcasting `OnCarriedWeightChanged` whenever it changes. The turtle's burden on its gait and steering is applied by the `UMountComponent` described in [Creature Riding (Technical)](<Creature-riding (Technical).md>), and the leviathan's mana draw by the `UFlightComponent` described in [Flight (Technical)](<Flight (Technical).md>); this guide owns only the number.

The base record travels with its creature as part of the creature's transfer group under the [group rules](<Server-architecture (Technical).md#72-preparation-cutover-and-group-state>) of the server guide. The group's versioned membership list carries the base ID, its placed pieces, its stored contents, and every occupant walking the deck, so boarding or stepping off during preparation changes the membership version like any other member, as the server guide's [structure persistence](<Server-architecture (Technical).md#85-structure-persistence>) sets out.

## 10. Rendering, Replication, and Persistence

### 10.1 One Actor per Base

A piece is never an actor. Each base is one actor holding one [`UInstancedStaticMeshComponent`](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UInstancedStaticMeshComponent) per distinct mesh it uses, with pieces as instances added, moved, and removed through `AddInstance`, `UpdateInstanceTransform`, and `RemoveInstance`. Epic's guidance is that a Nanite-only project should always use instanced static meshes rather than the hierarchical variant, and the piece kit is built for [Nanite](https://dev.epicgames.com/documentation/unreal-engine/nanite-virtualized-geometry-in-unreal-engine), whose hard cap of 16 million streamed-in instances sits far above any region's piece count. A joint variant or finish change moves an instance from one component to another; Epic documents no dedicated way to swap an instance's mesh, so this is the expected method rather than a confirmed one. Per-instance custom data carries the hammer-view stability colour, the burning state, the damage state that drives cracked materials, the overlap clip box from section 4.2, the variation seed, and the piece's age in days. The seed picks one of a few mesh variants of the same part when the instance is added and shifts colour and wear in the material; the age, read against the base's biome, drives the material's ageing (silvering timber, rust streaking, moss in the joints, dulling limewash), so ageing costs nothing to replicate beyond the placement day. Weather lies on top through shared material functions that read the weather system's global snow and wetness values, with snow masked to upward-facing surfaces and cleared from pitches above a threshold, and soot is a world-space darkening around each heat-giving placeable. Every building material is authored with the same ageing and weather inputs so the effect is consistent across the kit.

The server spawns the same actor with the same components for collision, which characters, creatures, and placement tests all rely on, and never renders it. Instance collision is shared per component, which suits pieces of one mesh; the cost of collision on bases of several thousand instances on a dedicated server needs measuring. Epic's Instanced Actors plugin was considered and set aside: it is built for instances populated offline and spawned near players, not for pieces players place and break.

### 10.2 Replication

The base actor replicates its pieces as a [`FFastArraySerializer`](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/NetCore/FFastArraySerializer) of `FBuildingPiece` entries, each a compact copy of a record: piece id, an index into a registry of piece definitions and finishes built identically on server and client from cooked content, a quantised local transform, health and stability as single bytes, flags, host piece, variation seed, and placement day. Links are not replicated; clients rebuild them from the snap data, which is all variant resolution needs. The server calls `MarkItemDirty` after adding or changing an entry and `MarkArrayDirty` after a removal, and clients react in `PostReplicatedAdd`, `PostReplicatedChange`, and `PreReplicatedRemove` by updating the affected instances and re-resolving joints around them.

A base at rest changes rarely, so its actor uses [network dormancy](https://dev.epicgames.com/documentation/unreal-engine/actor-network-dormancy-in-unreal-engine), set to `DORM_DormantAll` in its constructor, since Epic reserves `DORM_Initial` for actors placed in the map, and returned to dormancy after a quiet period, with `FlushNetDormancy` called before any change to the array. Which clients receive a base is decided by the Iris spatial filter set up in the [server guide](<Server-architecture (Technical).md#5-replication-visibility-driven-sync>), and bases use the stationary radius described in [Dynamic Culling and Render Distance](Dynamic-culling-and-render-distance.md), except that a creature-borne base takes the relevancy radius of its carrier creature, so a deck is relevant to exactly the clients that can see the leviathan beneath it. Iris supports existing `FFastArraySerializer` definitions as well as its native `FIrisFastArraySerializer`, so the piece array needs no change to run under it; replicating a base near the piece ceiling is one of the checks in the server guide's Iris prototype gate, and the [Replication Graph](https://dev.epicgames.com/documentation/unreal-engine/replication-graph-in-unreal-engine) fallback there replicates the same array unchanged. A client's first replication of a large base is the moment it costs the most. Measured on a player-hosted packaged game with a guest at 150 milliseconds of delay, a piece takes 32 to 38 bytes, so a base of 2 000 pieces is 64 to 76 kilobytes. That is more than the engine sends for one actor by default, and unless the limit is raised such a base never appears for anybody who joins, so the limit is set above the largest base the piece ceiling allows. At the engine's usual 100 kilobytes a second, 1 000 pieces take about half a second, and 20 bases of that size, sent to everybody, take 9 to 12 seconds. Bases are therefore sent nearest first, because a body placed before the floor under it has arrived falls through it; [Server Architecture (Technical)](<Server-architecture (Technical).md#76-long-distance-transfers-login-and-sleeping-characters>) governs when an arriving character is given its body.

### 10.3 Persistence and Streaming

The records are the truth. [World Partition](https://dev.epicgames.com/documentation/unreal-engine/world-partition-in-unreal-engine) documents the streaming of editor-placed actors and says nothing about persisting runtime-spawned ones, so a base actor is never trusted to survive a cell unloading. When a cell loads, the server reads the base rows inside it and spawns each base actor from its records, as [Settlement Generation (Technical)](<Settlement-generation (Technical).md#75-cell-streaming-and-persistence>) does for lots. A base saves its pieces and which of them stand on the ground, the `GroundSupported` flag, but no links and no stability. Both are derived numbers that follow from settings a host may change, which [Server Settings](Server-settings.md#official-and-community-servers) keeps out of a save, and a stored stability would also break the removal pass, whose equality test matches nothing once the material losses differ. On load the server finds the links from the snap points and relaxes stability outward from the sources. A piece that no longer holds under the current settings is reported to the host and the owner; it stands at zero until a support raises it or a removal reaches it through the joints and brings it down. The pass is cheap: a base of 1 960 pieces took 8 milliseconds with snap points found through a grid, against 633 comparing every piece with every other, while placing the drawn pieces in the world, which has to happen either way, took about 80.

Piece changes go to the delta stream as row upserts and deletes, a collapse cascade is written as one batch, and region transfers and crash recovery use the full snapshots of the [server guide](<Server-architecture (Technical).md#8-persistence-delta-backups--crash-recovery>). Retired piece definitions follow the same redirect rule as retired building assets in the settlement guide.

Runtime-spawned bases are not part of the baked World Partition HLODs, so they have no prebuilt distant view. Nanite's own level of detail keeps distant pieces cheap to draw; whether a very large base also needs a generated far proxy is a measurement item for the siege workload in [Server Settings](Server-settings.md#hotspot-workloads-and-degradation).

### 10.4 Navigation

Only the server needs navigation around bases, for creatures, NPC raiders, and tamed animals reaching their troughs. Floors, stairs, and ramps add new walkable surfaces, which Epic's [Dynamic Modifiers Only mode](https://dev.epicgames.com/documentation/unreal-engine/overview-of-how-to-modify-the-navigation-mesh-in-unreal-engine) cannot create, so regions use the full Dynamic runtime mode, which regenerates the tiles a change touches. Changes to a base are gathered for a tick and the union of the changed pieces' bounds is marked dirty once, so a collapse rebuilds its tiles once rather than once per piece. [Navigation invokers](https://dev.epicgames.com/documentation/unreal-engine/using-navigation-invokers-in-unreal-engine) keep generation to the areas around active agents. As in the settlement guide, the rebuild cost of a large collapse on a dedicated server needs prototyping early.

### 10.5 Collapse on Screen

Destruction is cosmetic on the client and authoritative only as record removal. When a client sees a piece removed with its collapse flag, it hides the instance and plays a pre-fractured debris effect for that piece family locally. Debris is never replicated and never decides anything: rubble damage was already computed by the server from the collapsed piece's footprint (section 5.3), so two clients may see different fragments fall while the same pieces break beneath them.

### 10.6 Asset Budgets and Surface Standard

A piece is judged first by how it looks where it is met, and only then by what it costs. The review distance for a building piece is arm's length at first-person eye height, because that is where a player stands to build, repair, and fight, and the silhouette and surface of every piece must hold up there: bevelled and chipped edges, visible fastenings, joints that show how the piece is made, and relief that catches light. A low triangle count never justifies visibly simple construction, and a piece that imports cleanly or draws cheaply but looks plain at that distance fails review. The kit is built for [Nanite](https://dev.epicgames.com/documentation/unreal-engine/nanite-virtualized-geometry-in-unreal-engine), so detail is modelled rather than faked, and the budget is read as a scene allowance rather than a per-piece ceiling. No single triangle count is a universal target.

Each asset class carries an allowance, and every figure below is provisional until it has been validated against a stated scene: two thousand visible structural pieces in one view, together with the fittings a dressed street carries, about three to every opening, drawn from the dense-settlement and siege scenarios of [Hotspot Workloads and Degradation](Server-settings.md#hotspot-workloads-and-degradation), on the minimum target hardware, with building pieces holding no more than a fixed share of the frame, provisionally two milliseconds of the sixteen and a half of a 60-frames-per-second frame.

| Asset class | Review distance | Required silhouette and surface detail | Source geometry (provisional) | Material slots | Collision |
|---|---|---|---|---|---|
| Foundation, wall, floor, ceiling, roof panel | Arm's length, eye height | Edge profile, joints, and fastenings modelled; relief kept inside the box | 15 000 to 60 000 triangles | 1 to 2 | Box or a few convex hulls matching the box |
| Pillar, beam | Arm's length | Notches, pegs, end treatment | 5 000 to 20 000 | 1 | Single box |
| Door frame, window frame (fittings) | Arm's length | Frame members, rebates, joints; the wall's reveal stays finished without them | 5 000 to 25 000 | 1 | Boxes that leave the opening clear |
| Door leaf, gate leaf, shutter, hatch (fittings) | Arm's length | Plank or panel construction, hinges, latch | 8 000 to 30 000 | 1 to 2 | Single box, driven by the open state |
| Glass, bars, sill, trim (fittings) | Arm's length | Leading and pane variation; forged bars; sill drip; carved or moulded relief | 1 000 to 15 000 | 1 | Single box, or none for a trim |
| Stairs | Arm's length, from above | Treads and stringers, nosing wear | 20 000 to 80 000 | 1 to 2 | Stepped boxes or a ramp that agrees with the treads |
| Furniture and placeables | Arm's length | Construction visible from the use position | 5 000 to 40 000 | 1 to 3 | A few convex hulls |

Texture memory is budgeted per material family rather than per piece, because every piece of a family shares one material set; a family's allowance is what its set costs resident in the two-thousand-piece scene, read from the same test. Collision is always simple: it never follows surface relief, and a piece has the same collision shape whichever joint variant is shown (section 4.1).

The surface standard every material is delivered to, with its required maps, texel density, tiling policy, and the wear that belongs to the base material, is [Surface Authoring](Art-direction/Surface-authoring.md). What each structure material looks like, and the reference set it is reviewed against, is gathered in [Building Materials](Art-direction/Building-materials.md). Importer settings and engine troubleshooting are not part of the design and stay with the tools that run the import.

## 11. Outskirts Plots

An outskirts plot is a base whose `FUpkeepRecord` is of `EKind::Outskirts`, inside the guarded ring of a great city. Plot volumes are authored in the level beside the city's protected ground, each with a low structure limit, a tax rate, and a footprint, and a character leases one from the city's steward. A plot differs from a standard kept base in six ways, all keyed on the kind:

- **Area.** Rights come from the authored plot volume, not from the ring of section 7.1, and the volume is exempt from the protected-ground restriction of section 3.4 for the plot's holder only. A plot has no exclusion ring of its own, since the city's protected ground already keeps strangers out of the neighbouring ground, and it never grows.
- **Upkeep.** The plot has a deed instead of a store, and it pays a regular coin tax to the city from the holder's account. The tax is the plot's one upkeep line: an `FUpkeepLine` whose `Item` is the currency, whose `PaidUntilDay` each payment pushes forward, and whose lapse sets `StarvingSinceDay` like any other line, so the `Starving` state of section 7.3 fires on an unpaid tax exactly as on an empty store. The plot's pieces then decay through the damage entry point under the decay source, which the immunity below admits, and the plot lapses as in section 7.3, leaving the demolition rights of a lapsed base and the volume free for the next lease. There is no store to destroy.
- **Holding.** The plot is not counted by `HoldingFactor` (section 7.2), and its structure limit is its own.
- **Immunity.** The damage entry point of section 6.1 refuses every kind of damage to a piece of an `Outskirts` base from anyone but its holder, and the plot's pieces never take part in raid, fire, or siege queries. Siege pieces cannot be placed in the plot's volume.
- **Access.** The access check of section 3.5 applies to a plot's interactive fittings, doors, gates, hatches and shutters, which open only for the holder and the holder's guild, and is skipped for containers: any character within reach may open a chest on a plot. A plot's holder who wants the chests safe builds a closed house around them, and a plot cannot be filled with restricted chests standing in the open.
- **Sleeping.** A character that logs out inside a plot volume leaves the world exactly as in a city's safe area, which the death and logout rules read from the upkeep record's kind.

Plots hold no resource nodes, as the city's guarded ring excludes them, so the plot's pieces and stocks come from outside; the limit is low enough that a plot holds a household and a workshop and no more.

## 12. Design Validation Cases

Prototyping should demonstrate each of the following before the system is considered sound. The last five cases are asset review cases: they judge the models rather than the rules, and each is reviewed on an assembled example at first-person eye height as well as in isolated catalogue renders, checking for gaps, intersecting faces, texture repetition, and agreement between the collision and the visible shape. Whole-piece bounds and closed-mesh checks are not enough on their own; a door frame whose infill stopped 0,24 m above the ground passed both.

| Scenario | Expected outcome |
|---|---|
| The specification's worked example, with dressed stone at 20 vertical and 350 lateral loss, rough timber at 60 and 250, and bands at blue from 900, green from 600, yellow from 350: a stone foundation on a slope, a second foundation stepping down on its own skirt, a wall on the shared edge, two timber ceiling spans, and a pillar set into the ground at the far edge | Both foundations at 1000 and blue; the wall at 980, blue; the first span at 730, green; the second at 480, yellow; the outer span at 750, green once the far pillar lands (a pillar under a ceiling is a lateral joint) |
| A foundation placed with its far corner over falling ground beyond its skirt, or a pillar placed on a foundation and another on that pillar's ceiling | The foundation is refused with a reason code. The pillar on the foundation is an ordinary vertical joint and loses stability at every storey; only a pillar on terrain is a source |
| A free-standing foundation raised in ten steps, then a second foundation snapped to it | The raise stops at 100 centimetres; the foundation stays a source; the snapped foundation inherits the offset |
| A second ceiling slid into an occupied span from another edge, and three walls meeting at one pillar point | The ceiling is refused by the overlap test; the walls all place, since snap points are not occupied |
| A brace laid across a long timber run, before and after a pillar beneath its centre is removed | The brace hands support on at its small loss and the run stays standing; the brace's removal is an ordinary removal pass |
| A placement request carrying a forged transform, a stolen target snap, or a piece the builder does not hold | Rejected with a reason code; nothing changes and no item is consumed |
| Removing one pillar under a three-span timber balcony | The balcony and only the balcony is visited and collapses; rubble damages the pieces below it; the rest of the base is untouched |
| Removing one of two pillars under the same floor | The floor stays standing at the stability of its surviving path |
| Collapsing the main pillars of a stone keep near the piece ceiling | The cascade completes within the per-tick budget over several frames, navigation rebuilds once per tick, and the region holds its tick rate |
| A wall meeting a pillar centred and flush, three walls meeting at a T, and a beam across a post, viewed from every angle | Correct variant on each piece; no surface flickers through another |
| A burning timber wall in a stone base during rain | Fire spreads to linked timber, never crosses stone, and goes out on uncovered pieces when rain arrives while covered timber keeps burning |
| Repairing a wall while it is being struck, then after the strikes stop | Refused while hits keep landing on that wall; accepted once the strike window passes without a hit, restoring the tier's set amount |
| Repairing the far wall and the gate's neighbours while the gate is under the ram | Accepted on every piece not being struck, each restoring its tier's set amount per action |
| A base with a store stocked for seven days, left alone for eight | No piece loses health for seven days; on day eight only the outermost pieces decay, the weakest material first; the ring and the lock hold throughout |
| A kept base of 100 structural pieces, then 500, then 1 200, and a stranger placing a foundation 30 metres from its nearest foundation each time | The ring is 24 metres, 40 metres, then the 60 metre ceiling; the stranger's placement is accepted at 24, refused at 40, refused at 60 and accepted only beyond 60; the owner and a guildmate place inside every ring |
| A palisade of wall foundations run 15 metres out from a kept base's hall, and a stranger placing a foundation 18 metres beyond the palisade's end | The palisade counts as pieces and as anchors: the ring is measured from its far end and the placement is refused |
| A stranger placing a siege ladder and a ram inside a kept base's ring | Both are accepted, expire after their `ExpiresAt`, and count neither against the ceiling nor toward the base's size |
| Destroying the upkeep store during a raid, then a stranger placing a wall against the base ten minutes after the last hit, then the owner placing a new store | Every door and chest still refuses the raiders and the stranger's wall is refused, both until an hour after the attack stops; the owner's store is accepted and returns the base to `Active` or `Starving` by its stock with the same `Owner` |
| The same raid, with the owner absent and no new store for an hour after the last hit | The base becomes `Ownerless`, its ring drops and its doors and chests open for anyone; the first store placed on its foundations and holding a day's need takes the base, a stranger's or the former owner's, a second store is dropped as an item, and the state returns to `Active` |
| A base's store taken up by its owner with no attack | The base is `Contested` for one hour from the loss, with no one else able to build in the ring; then `Ownerless` |
| A stranger placing an upkeep store on a never-kept foundation 10 minutes after its builder's latest placement, then 31 minutes after | Refused, then accepted; the builder and a guildmate are accepted at both times |
| An unpaid foundation with a wall on it, ten metres from another player's unpaid foundation, and a separate stranger's foundation placed beside it | Nothing stops the placement; both bases expire within days |
| An unkept structure of 14 pieces, then 15, and a stranger placing a separate foundation 2 metres away each time | The 14-piece structure blocks nobody; the 15-piece structure keeps its 3 metre ring and refuses the separate foundation, while a piece that snaps to it is accepted |
| An unkept line of wall foundations carrying a fence | The wall foundations carry an `ExpiresAt` like foundations and are destroyed when it passes, the fence with them |
| A base with a store stocked with timber and iron bands, the iron left to run out | Only the iron-banded pieces decay, from the outside in; timber pieces keep full upkeep; the base lapses only once every material has been missing for the fixed period |
| One guild keeping a first, a second, and a third base of identical size, and an outskirts plot | Each base's daily need is higher than the last by the holding factor, a base dropped lowers the rest on the next settle, and the plot changes nothing |
| A guildmate who did not build a base, a stranger, and a character in no guild, each trying a door, a chest, a piece of the base, and a tamed creature | The guildmate opens, builds and commands; the stranger is refused every one; the character in no guild holds their own alone |
| A chest on a floor whose supporting pillar is destroyed | The floor collapses; the chest drops as a damaged item and its contents spill into a lootable pile |
| A traceried window three sections wide and four high in dressed stone, with solid wall above and pillars beside it, glazed with a coloured design | The pieces place section by section and save as one pattern; the preview shows the window's stability cost against a solid wall; the design's twelve panels place in one batch; no floor snaps to the open sections; an arrow breaks one panel and the rest stand |
| A wall with a window opening, fitted with frame, glass, shutters, and bars, then each fitting removed in turn, then the wall destroyed | The wall's stability never changes as fittings come and go; the opening is passable only once the bars and glass are out and the shutters open; when the wall falls, every remaining fitting drops as a damaged item |
| A timber wall changed from rough to carved finish, then to a finish another definition owns | The first change rewrites only `Finish`; the second is refused, since a finish cannot add geometry |
| A timber wall set on a stone wall, and a brick gable against a plastered side, viewed from every angle | Each meets the other at a plain hard edge with no joint variant and no surface flickering; a post placed on the seam covers it |
| A base one place short of its ceiling, then three fittings added, then a fourth | The ceiling is held as 3 thirds of headroom; the three fittings at one third each fill it exactly; the fourth is refused |
| A stranger placing a piece on a leviathan's deck, and the keeper doing the same | The stranger is refused by the carrier rule of step 3 in section 3.4; the keeper is accepted without any ring or upkeep test |
| A double doorway wall and a large-window wall requested with a left or right offset, and a half-width wall requested with a doorway | Only the centred variants exist for the double doorway and the large window; the half-width wall exists solid only; the requests are refused with a reason code |
| A raised foundation at the full 100 centimetres on ground that needs the full skirt allowance, with a wall foundation beside it | The skirt mesh deepens by the raise on top of the ground allowance and reaches the earth; the wall foundation passes the same test |
| A beam point offered to another beam, and a crossbeam laid across a post on one wall face | No pair rule exists for beam to beam, so the first is refused; the crossbeam places on the wall face and shows its notched variant |
| An arrow, a spear thrust and a body at a barred window, a glazed one and a shuttered one, then the bars destroyed | Bars stop the body only; glass breaks at the first blow and then stops nothing; shutters stop all three while closed; with the bars gone the opening passes all three and the wall's stability never changes |
| A ladder crew crossing a spiked wall-top, and a stranger placing a spiked wall-top on an edge that carries a ceiling | Each climber is wounded and slowed while inside the volume; the fitting takes no damage from being crossed; the placement is refused |
| A timber wall placed on day one, the server restarted on day ninety | The wall shows the same variation and the same silvered age before and after the restart |
| A pattern of a framed, glazed, shuttered window placed by a builder carrying the frame and glass but no shutters | Frame and glass place in one batch; the shutters are skipped, listed in the reply, and shown as outlines |
| A tamed turtle with a shell base: its keeper places a piece, a stranger destroys the store, the turtle walks beside a kept ground base | The keeper has no rights without the store; once the hour has passed the first new filled store takes the base; the shell base keeps no ring on the ground and the ground base's ring never stops the shell's holder building on the shell |
| A raider attacking a plot in a city's outskirts, and a character logging out inside it | Every damage kind is refused and no siege piece can be placed; the character leaves the world as in the city |
| A plot's tax left unpaid, and a chest standing in the open on a plot beside a plot with a closed house | The tax line's `PaidUntilDay` passes and the plot enters `Starving`, then lapses; any character can open the chest in the open, and the doors of the closed house refuse everyone but the holder and the holder's guild |
| A heat-sensitive creature beside a cooling source and behind a wall from it | Cool in reach with an unbroken line; not cool behind the wall |
| Removing the only foundation joining a base's annex to the store | The annex becomes an unkept base and its foundations, wall foundations and pillars expire within days unless relinked |
| A wolf in a lean-to, a buffalo under walls with no roof, a dragon in a stone hall with a hearth | Roofed and clear for the wolf; not roofed for the buffalo; roofed, warm, and clear for the dragon |
| Adding a wall to a leviathan's deck, then one piece past its budget | Carried weight rises and the flight guide's mana draw follows; the extra piece is rejected |
| Restarting the server, or unloading and reloading the cell, then again after raising a material's lateral loss | Every base reassembles, links and stability worked out from the pieces and their ground flags; under the new loss, pieces that no longer hold are reported |
| A client arriving beside a base at the piece ceiling | The base appears whole, the nearest buildings first, within the size and time budget set in [Server Settings](Server-settings.md) |
| A foundation, wall, floor, ceiling, and pillar assembled into a corner and a floor edge, seen from outside, inside, and above | Every piece meets the ground or its support along its whole front and rear face; no gap shows at a junction and no faces intersect except where the overlap is hidden by design |
| A door frame with its door fitted, and a window frame, each beside a solid wall | The infill on both sides of an opening reaches the ground or the sill line; the opening is unobstructed to its full clear size; the door fits its frame with the specified clearance; the collision opening equals the visible one |
| A stair rising to the next floor, with a character walking up it | The top tread meets the walking surface above, headroom is clear over every tread, and collision follows the treads |
| Two roof panels meeting at a ridge, and a roof meeting a wall top | Edges and ridge close without a gap or visible seam, and the cut ends stay inside the box |
| A run of boards or blocks along one wall, viewed at arm's length | No repetition reads as a pattern, variation from board to board shows, and the surface agrees with the piece's collision |

## 13. Further Reading

- [UStaticMeshSocket API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UStaticMeshSocket)
- [Instanced Static Mesh Component](https://dev.epicgames.com/documentation/unreal-engine/instanced-static-mesh-component-in-unreal-engine)
- [UInstancedStaticMeshComponent API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UInstancedStaticMeshComponent)
- [Nanite Virtualized Geometry](https://dev.epicgames.com/documentation/unreal-engine/nanite-virtualized-geometry-in-unreal-engine)
- [EPixelDepthOffsetMode API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/EPixelDepthOffsetMode)
- [UWorld API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWorld) (collision traces and overlap queries)
- [UWorldSubsystem API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWorldSubsystem)
- [UCharacterMovementComponent API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UCharacterMovementComponent)
- [FFastArraySerializer API reference](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/NetCore/FFastArraySerializer)
- [Actor Network Dormancy](https://dev.epicgames.com/documentation/unreal-engine/actor-network-dormancy-in-unreal-engine)
- [Replication Graph](https://dev.epicgames.com/documentation/unreal-engine/replication-graph-in-unreal-engine)
- [Unreal Engine 5.8 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes)
- [World Partition](https://dev.epicgames.com/documentation/unreal-engine/world-partition-in-unreal-engine)
- [Modifying the Navigation Mesh](https://dev.epicgames.com/documentation/unreal-engine/overview-of-how-to-modify-the-navigation-mesh-in-unreal-engine)
- [Navigation Invokers](https://dev.epicgames.com/documentation/unreal-engine/using-navigation-invokers-in-unreal-engine)
- [Physics in Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/physics-in-unreal-engine) (Chaos Geometry Collections)
- [Structural Integrity in 7 Days to Die](https://7daystodie.wiki.gg/wiki/Structural_Integrity), a block game's support model with local recalculation and a coloured preview
- [Rust Devblog 189](https://rust.facepunch.com/news/devblog-189), on upkeep that scales with base size and decays from the outside in
- [The Tool Cupboard in Rust](https://wiki.facepunch.com/rust/the_tool_cupboard), a building-privilege radius measured from connected foundations, the nearest precedent for the exclusion ring of section 7.1 and for the upkeep store as the lock
- [Building in ARK: Survival Evolved](https://ark.wiki.gg/wiki/Building), on snap cycling, pillar support, and anti-spam decay of unconnected pieces

## Continue Reading

Continue with the [Building System specification](Building-system.md) this guide implements, [Server Architecture (Technical)](<Server-architecture (Technical).md>) for the replication and persistence it builds on, and [Settlement Generation (Technical)](<Settlement-generation (Technical).md>) for the NPC buildings made from the same materials. The creature-facing hand-offs continue in [Taming and Control (Technical)](<Taming-and-control (Technical).md>) for shelter evaluation, [Creature Riding (Technical)](<Creature-riding (Technical).md>) for a turtle's burden, and [Flight (Technical)](<Flight (Technical).md>) for the leviathan's mana and the deck it carries. The look of the pieces this guide budgets is set in [Surface Authoring](Art-direction/Surface-authoring.md) and [Building Materials](Art-direction/Building-materials.md).

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
