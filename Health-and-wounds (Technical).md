# Health and Wounds in Unreal Engine 5

A technical design and implementation research guide based on the [Health and Wounds specification](Health-and-wounds.md).

## Research Baseline

This guide follows the same Unreal Engine 5.9 baseline as [Movement (Technical)](<Movement (Technical).md>), whose body model it extends. Epic publishes no wound, bleeding, or body-region damage model: the Gameplay Ability System offers attributes and effects for a single health value, but a per-region wound record with escalation, bleeding, and attribution is this project's own design, built from documented parts. The engine facts used below are the physical materials that name an armour row, which [Melee Combat (Technical)](<Melee-combat (Technical).md#7-impact-resolution>) already relies on, and the character movement component's networked-move behaviour, which the condition merge of section 6 respects. The code is an implementation sketch: it shows the shape of the data and the order of the logic, and every call needs validating against the engine version in use before it becomes production code.

The migration boundary is the one the movement and server guides set. Body plans, wounds, bleeds, and the rules that turn energy into injury are plain data and pure functions, specified independently of Unreal actors. Unreal supplies the contact point, reads the conditions the wounds produce, and replicates what players see. Who commits a hit when attacker and target sit on different region servers is an open question of the [Design Backlog](Design-backlog.md); everything below assumes both bodies are simulated by one server.

---

## Table of Contents

1. [One Vitals Model](#1-one-vitals-model)
2. [Body Plans and Regions](#2-body-plans-and-regions)
3. [From Hit to Injury](#3-from-hit-to-injury)
4. [Wound Records](#4-wound-records)
5. [Bleeding and Attribution](#5-bleeding-and-attribution)
6. [Injury Reaches Movement](#6-injury-reaches-movement)
7. [Server Defaults](#7-server-defaults)
8. [Design Validation Cases](#8-design-validation-cases)
9. [Further Reading](#9-further-reading)

---

## 1. One Vitals Model

Players, wild creatures, and tamed mounts share one component and one set of rules, as the specification requires. `UVitalsComponent` lives on every body, runs on the server only, and owns three things: the current health, the list of wounds, and the list of active bleeds. Armour, melee, falls, fire, and hunger all end by calling it; none of them reduces health directly.

```
Strike / fall / burn ──► FDamageEvent (energy, kind, contact point, instigator)
                              │
                              ▼
                  UVitalsComponent::ApplyDamage      ──► health, wounds, bleeds (server only)
                     │ find region by contact point        │
                     │ armour layers, outside in           ▼
                     │ cost health, raise wound      Conditions (named sources)
                     ▼                                       │
               Death (health <= 0)                            ▼
               carries the instigator            ULocomotionMovementComponent merges them
```

Clients never run any of it. They receive the health a player may see, the visible wound state of every nearby body (a limp, a held arm, blood on the clothes), and the events that drive the daze and the camera.

## 2. Body Plans and Regions

Each species and each player body carries a body plan: a list of regions, which carry the health cost and the wound thresholds, and a set of hit volumes for each posture, which say where on the body a contact falls. A volume is a capsule in the body's own space and names the region it belongs to.

```cpp
UENUM()
enum class EBodyRole : uint8 { Head, Torso, Arm, Leg, Wing };

UENUM()
enum class EPosture : uint8 { Standing, Crouched, Downed };

UENUM()
enum class EDamageKind : uint8 { Cut, Pierce, Crush, Burn };

USTRUCT()
struct FBodyRegion
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere) FName      Name;                  // "Head", "ForelegLeft"
    UPROPERTY(EditAnywhere) EBodyRole  Role = EBodyRole::Torso;
    UPROPERTY(EditAnywhere) float      HealthPerJoule = 0.5f;
    UPROPERTY(EditAnywhere) FName      NaturalArmourMaterial; // names a row of the impact table
    UPROPERTY(EditAnywhere) float      WoundJoules[4][3] = {};  // per damage kind: light, serious, grave thresholds
};

USTRUCT()
struct FBodyVolume
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere) FName  Name;                  // "UpperTorso", "ArmpitLeft", "KneeRight"
    UPROPERTY(EditAnywhere) uint8  RegionIndex = 0;       // the region whose cost and wounds this volume uses
    UPROPERTY(EditAnywhere) FVector StartCm;              // capsule axis in body space, centimetres
    UPROPERTY(EditAnywhere) FVector EndCm;
    UPROPERTY(EditAnywhere) float  RadiusCm = 5.f;
    UPROPERTY(EditAnywhere) bool   bArmourGap = false;    // a gap where armour stops: the neck, the armpits, the knees
};

USTRUCT()
struct FBodyVolumes
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere) TArray<FBodyVolume> Set;      // sixteen for a person
};

UCLASS()
class UBodyPlan : public UPrimaryDataAsset
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere) TArray<FBodyRegion> Regions;
    UPROPERTY(EditAnywhere) TMap<EPosture, FBodyVolumes> Volumes;   // one set of capsules per posture
    UPROPERTY(EditAnywhere) float MaxHealth = 100.f;          // players: from the Health stat; creatures: species and size
};
```

The hit volumes are capsules in body space, not bones, for the reason the creature attack shapes already follow (see the [Taming and Control (Technical)](<Taming-and-control (Technical).md#21-species-data>) body group): a dedicated server does not animate the skeleton of a body nobody renders, so a bone's position on the server is the reference pose and not where the head is on the client. The server never reads a skeleton: each posture's set is baked when the content is built, from the bone positions of an idle, a crouching idle, and a prone idle, and a capsule in body space moves rigidly with the actor, so it is the same on the server and on every client and a hit resolved on the server lands where the victim's body was. Body space is the actor's space with one adjustment: a four-legged body standing on a slope is drawn pitched along it, so the server computes that tilt from two ground traces and applies it between the actor and the capsules, as [Procedural Animation (Technical)](<Procedural-animation (Technical).md#6-servers-and-hit-volumes>) sets out. An upright body's capsules stay vertical. A person has sixteen capsules in each set: the head, the neck, the upper torso, the belly, and on each side the armpit, the upper arm, the forearm, the thigh, the knee, and the shin. The neck, the armpits, and the knees are the armour gaps. The armpit gap sits between the arm and the chest and not along the arm, because a first placement along the arm made the outer shoulder of a mail wearer count as the gap. The prototype does not yet draw a knocked-down body lying down, so for now a downed body is struck as lying while it is seen standing.

Hands, feet, and the neck have no capsules of their own. A hand is the end of the forearm capsule and a foot the end of the shin capsule, so a blow to either uses the arm's or the leg's region. The neck belongs to the head region, so its cost and daze are the head's.

| Region | Volumes |
|---|---|
| Head | head, neck |
| Torso | upper torso, belly, both armpits |
| Arm (each side) | upper arm, forearm |
| Leg (each side) | thigh, knee, shin |

The region a head capsule belongs to is also what the specification's helmet and gap rules key on. A region carries its own health cost per joule, which is how the head costs three times the torso; its own natural armour, a material row name that stands for hide, scale, shell, or bare skin; and the energy at which each damage kind first leaves a light, serious, or grave wound there.

## 3. From Hit to Injury

A hit arrives as energy of a kind at a contact point, produced by the impact resolution of [Melee Combat (Technical)](<Melee-combat (Technical).md#7-impact-resolution>) or by a fall, a fire, or a creature's attack shape. Fire keeps arriving: a body standing in fire, or carrying a burning patch on a region, receives a `Burn` event at that region every second for as long as [Fire (Technical)](<Fire (Technical).md#41-bodies-and-items>) says it burns. Such an event states its cost in health instead of energy and follows section 4.1.

```cpp
USTRUCT()
struct FDamageEvent
{
    GENERATED_BODY()

    float        EnergyJ = 0.f;           // as delivered by the impact, before this body's armour
    float        HealthCost = 0.f;        // harm by the second: health on bare skin, instead of EnergyJ
    EDamageKind  Kind = EDamageKind::Cut;
    FVector      ContactPointBody;        // in body space
    TWeakObjectPtr<AActor> Instigator;    // empty for a fall or a hazard with no attacker
    bool         bIgnoresArmour = false;  // a fall: worn armour and natural armour are skipped
};
```

The component finds the capsule of the body's current posture that the contact point lies in, and the nearest capsule when the point lies on a seam, and reads the region the capsule names. The energy then meets the armour layers from the outside in: each worn piece covering that capsule, then the region's natural armour. A gap capsule is covered by no piece, so the layers beneath resolve it. Each layer is a row of the same impact table that Melee Combat defines, so this guide does not restate how a layer stops or passes energy; what leaves the innermost layer is the energy that reached the body. A fall skips every layer: its energy is already what the legs take, and a greave, a mail legging, or a boot does not spare them.

```cpp
void UVitalsComponent::ApplyDamage(const FDamageEvent& E)
{
    const FBodyVolume* V = Plan->FindVolume(Posture, E.ContactPointBody);
    const FBodyRegion* R = &Plan->Regions[V->RegionIndex];
    if (E.HealthCost > 0.f) { ApplyHarmBySecond(*V, *R, E); return; }   // section 4.1
    float J = E.EnergyJ;
    if (!E.bIgnoresArmour)
    {
        for (const FArmourLayer& L : LayersCovering(*V))      // outside in
            J = L.Pass(E.Kind, J);                             // glance, stop, or carry through
        J = R->NaturalArmour().Pass(E.Kind, J);
    }

    const float Cost = J * R->HealthPerJoule;
    Health -= Cost;
    RaiseWound(*R, E.Kind, J, E.Instigator);                   // section 4
    if (R->Role == EBodyRole::Head) ApplyDaze(J);              // 0.05 s per joule, capped
    if (Health <= 0.f || (R->Role == EBodyRole::Head && Cost >= HeadKillShare * Plan->MaxHealth)) Die(E.Instigator);
}
```

The head-kill rule is a share of the body's maximum health, not an energy: a blow to the head whose cost reaches `HeadKillShare` of `MaxHealth` kills at once, whatever health the body had left. Section 7 gives the default and what it means for a person.

Death is immediate at zero health. There is no downed state to model, and the killing blow is resolved by the finisher rules of [Combat Skills](Skills/Combat.md#brutality-and-finishers) from the same region and energy. The instigator is stored with the death so the full-loot and bounty rules see who caused it.

## 4. Wound Records

A body holds at most one wound per region and kind. A second blow of a kind that already wounds the region raises the existing record's severity instead of adding another, so the record stays small and every effect of the specification reads from at most one wound per region and kind.

```cpp
UENUM()
enum class EWoundSeverity : uint8 { None, Scratch, Light, Serious, Grave };

USTRUCT()
struct FWound
{
    GENERATED_BODY()

    UPROPERTY() uint8           RegionIndex = 0;
    UPROPERTY() EDamageKind     Kind = EDamageKind::Cut;
    UPROPERTY() EWoundSeverity  Severity = EWoundSeverity::Scratch;
    UPROPERTY() double          DealtAtServerTime = 0.0;
    UPROPERTY() TArray<FWoundContribution> Contributions;   // every attacker's share of the energy delivered; kept until treated
    UPROPERTY() bool            bTreated = false;
};

USTRUCT()
struct FWoundContribution
{
    GENERATED_BODY()

    UPROPERTY() TWeakObjectPtr<AActor> Attacker;
    UPROPERTY() float                  DeliveredJ = 0.f;    // summed over every blow of this attacker that reached this wound
};
```

`RaiseWound` picks the severity the delivered energy earns from the region's thresholds for that kind. If a wound of that region and kind exists, the result is the higher of its severity and the earned one, and one step higher when the earned severity equals the existing severity: a light cut met by a second light cut becomes serious. A grave wound stays grave. This is how repeated bites make a serious bleed on a creature that one bite would only have scratched. Every raise, and the first blow too, adds the delivered joules to the attacker's entry in `Contributions`, creating the entry when the attacker is new to the wound, so a second blow escalates the wound without taking the first attacker's record from it. A hazard with no attacker adds no entry.

Treatment sets `bTreated` and stops escalation and bleeding; it does not remove the wound. Time and rest, or healing magic, step the severity down. Infection is a later step-up that the [Swamp](Biomes/Swamp.md) ground and the remedies of [Crafting](Crafting.md) drive through the same record.

### 4.1 Harm by the Second

Judged one event at a time, fire never leaves more than a slight burn however long it lasts, because no single second is a heavy blow. Harm that comes by the second, whether fire, frost, acid, or poison, is therefore summed into a bout for each kind over the whole body, and the wound is judged by the sum and sits on the region that took the most of it. Summing over the body keeps a fire that moves from an arm to a cloak from counting as two small ones. Frost, acid, and poison each need a kind of their own in `EDamageKind` when they are built. A bout ends after five seconds without that harm, and the next event opens a new one.

```cpp
USTRUCT()
struct FHarmBout
{
    GENERATED_BODY()

    UPROPERTY() uint8          RegionIndex = 0;                // the region that has taken the most, where the wound sits
    UPROPERTY() EDamageKind    Kind = EDamageKind::Burn;
    UPROPERTY() EWoundSeverity Before = EWoundSeverity::None;   // the wound as it stood when the bout began
    UPROPERTY() float          Health = 0.f;                   // what this bout has cost so far
    UPROPERTY() double         LastAt = 0.0;
};
```

A bout earns light from 10 health, serious from 40, and grave from 80; below 10 it only marks. What it has earned meets `Before` by the rule above, once for the whole bout, so a longer stay in one fire deepens the wound step by step and a second bout on an old burn escalates it as a second blow would. The cost is taken straight from health after the armour's share: it is not scaled by the region's health per joule, and it neither dazes nor triggers the head-kill rule. For attribution the instigator's `DeliveredJ` grows by the joules that would cost the same on a torso, so burns and blows add up in one unit.

A caster who [draws past their mana pool](Magic.md#drawing-past-the-pool) opens a `Burn` bout of their own making. The server charges the health as the action slot reports the missing mana, with no instigator and no armour share. It does not end after five seconds like the others: it goes on adding up until the caster has rested or the arms are treated. It is also the one bout that marks two regions: both arms take the wound its whole sum has earned, judged as a share of maximum health instead of in points: light from a tenth, serious from four tenths, and grave from eight. A death from it is credited by `DeliveredJ` over the wounds others left untreated, and without any to the last player whose damage reached the caster within `OverdrawCreditSeconds`, 300 by default, so nobody burns themselves out to cheat an attacker of the kill.

## 5. Bleeding and Attribution

A cut or a pierce at light severity or above opens a bleed. A scratch only marks the body: it opens no bleed, has no rate, and has nothing to clot. The bleed is not a second record: it is a rate the wound's severity maps to, summed over all untreated wounds, and the component applies it as a single health drain per second.

A light bleed on a creature clots on its own after a clotting time of about 20 seconds from the moment the wound was dealt or last raised. Serious and grave bleeds, and a light bleed on a person, run until the wound is treated. The server holds the clot as a timestamp compared against server time, never a ticking timer, so a body in an unloaded cell settles correctly when it is next touched.

```cpp
float UVitalsComponent::BleedPerSecond(double Now) const
{
    float Rate = 0.f;
    for (const FWound& W : Wounds)
    {
        if (W.bTreated || !OpensBleed(W.Kind) || W.Severity < EWoundSeverity::Light) continue;   // a scratch never bleeds
        if (ClotsByItself(W.Severity, Species) && Now - W.DealtAtServerTime >= ClotSeconds) continue;
        Rate += Rules->BleedPerSecond[(int32)W.Severity];
    }
    return Rate;
}
```

A body that dies from a bleed or from a fall dies to the largest contributor among the wounds still untreated: the server sums each attacker's `DeliveredJ` over every untreated wound and credits the death to the attacker with the largest total, so fleeing with a deep cut and dying later does not escape the full-loot rules, binding a wound removes its contributions from the count, and a finishing blow that only escalates a wound does not move the credit away from the one who did most of the damage. A death from a fall during a stagger caused by a blow, with no untreated wound from any attacker, is attributed to the blow's instigator through the stagger's recorded cause. A blow that kills outright is credited to its own instigator.

The server drops a blood decal or marker at an interval proportional to the bleed rate, as light replicated data that creatures with a nose read through the perception layer of [Taming and Control (Technical)](<Taming-and-control (Technical).md#73-perception-and-fear>); the visual stain is a client cosmetic of the same event.

## 6. Injury Reaches Movement

Injury is one named condition source among several. The movement component does not read wounds; it reads a list of sources, each a small struct that states its own effects and its own name, and merges them into the single `FLocomotionConditions` of [Movement (Technical)](<Movement (Technical).md#3-intent-state-and-conditions>).

```cpp
USTRUCT()
struct FConditionSource
{
    GENERATED_BODY()

    UPROPERTY() FName     Name;                       // "Injury", "Load", "Survival", "Stats"
    UPROPERTY() float     TopSpeedScale = 1.f;
    UPROPERTY() float     AccelerationScale = 1.f;
    UPROPERTY() float     RecoveryScale = 1.f;
    UPROPERTY() float     PoolScale = 1.f;
    UPROPERTY() EGaitRole RoleCap = EGaitRole::Burst;
};
```

The merge is fixed: scales multiply, and the role cap takes the lowest. A deep leg cut that caps the body at a jog and a heavy load that caps it at a walk produce a walk, and neither source overwrites the other, because each owns only its own named entry and the movement component owns the result. The injury source is rebuilt whenever a wound is raised, treated, or stepped down, and from the leg wounds alone: a serious cut takes the sprint, a fracture leaves a limping walk, a wounded torso lowers `RecoveryScale` and, at serious, `PoolScale`, and a wounded arm is read by the strike's force rather than by the gait. A wound is decided by the server from a hit the owning client may not yet have seen, so the client cannot put the new cap in a move it has already made. The server stamps the cap with the move index it applies from and sends it with the next move response, and the client applies it from that index when it replays; one correction per wound is accepted, as the replicated struct already gives. Movement owns the mechanism and what a change in a condition costs a running player ([Movement (Technical)](<Movement (Technical).md#3-intent-state-and-conditions>)); this guide only writes the source.

A wing wound, whether from a blow or from the flight strain of [Flight (Technical)](<Flight (Technical).md#52-the-dive-to-glide-curve>), is read by the flight solve in the same way. Strain past the species threshold raises a serious crush wound on the wing, or raises an existing one by the rule of section 4. While it is unhealed, treated or not, the flyer climbs more weakly, refuses a pull-out above its comfort load factor except to save its life, and spends stamina faster; a grave wing wound orders the forced landing.

## 7. Server Defaults

Every number is an overridable default, in line with [Server Settings](Server-settings.md#official-and-community-servers). The thresholds that make a wound light, serious, or grave per region and kind are species and body plan data, not one global table.

| Setting | Default | Notes |
|---|---|---|
| Health per joule, head | 1,5 | Three times the torso |
| Health per joule, torso | 0,5 | A person's default pool of 100 health is 200 J to the torso |
| Health per joule, arm | 0,35 | From the wolf's 40 J lunge costing 14 health on a bare arm |
| Health per joule, leg | 0,22 | Chosen so that the fall rule below kills at the stated height |
| Daze per joule to the head | 0,05 s | Capped at 6 s, a cap for larger bodies: a pool of 100 dies at 50 J, so the longest daze it lives through is just under 2,5 s |
| `HeadKillShare` | 0,75 of maximum health | A single head blow whose cost reaches three quarters of the maximum kills whatever health remains; 50 J for a person. Lowering it makes the head more lethal, and 1,0 removes the rule |
| Serious bleed | 1,2 health/s | About 80 s to empty 100 health |
| Light bleed | 0,4 health/s | About four minutes to empty 100 health |
| Grave bleed | 2,4 health/s | Untuned: double the serious rate, about 42 s to empty 100 health |
| Scratch | no bleed | Marks the body only |
| Clotting time | about 20 s | Light bleeds on creatures |
| Torso crush, grave | 150 J | Untuned: set so that a full war hammer blow of about 160 J to an unarmoured torso leaves a grave wound; the other thresholds of a person, and every wolf threshold, are not yet measured |
| Fall crush | 25 J per leg per metre beyond 4 m, times total mass over the reference mass | Defined in [Movement](Movement.md#jumping-crouching-and-falling); about 7 m fractures both legs, 13,1 m kills, for a person in the starting outfit |
| Fall reference mass | 90 kg | A person of 80 kg in the starting outfit of [Inventory](Inventory.md#weight-and-strength-mechanics) |
| Harm by the second | light from 10 health, serious from 40, grave from 80 | Summed over one bout, which ends after 5 s without the harm |

The arithmetic ties the table together. A full war hammer blow of about 160 J to an unarmoured torso costs 80 health and, with the grave threshold at 150 J, leaves a grave wound and a stagger; a second kills. At ordinary strength only a head blow kills in one: 50 J costs 75 health there, three quarters of a person's maximum, and `HeadKillShare` ends it at that point with 25 health still in the pool, while no other region kills a full pool in one blow short of 200 J. A leg costs 0,22 health a joule so that the legs together take the fall: at 13,1 metres each leg receives 9,1 × 25 = 227,5 J and the pair 455 J, which costs 100,1 health, while 13,0 metres leaves 1.

Falls enter through `ApplyDamage` as crush at each leg's contact point with `bIgnoresArmour` set, produced by the landing step of the movement component, which Movement (Technical) specifies. The energy per leg is scaled by the body's total mass, carried load included, over a reference mass of 90 kilograms, a person of 80 kilograms in the starting outfit, so a person carrying 40 kilograms on top of the outfit takes about 1,44 times the energy and dies at about 10,3 metres. The 7-metre and 13,1-metre figures describe the person in the outfit. In networked tests at 150 milliseconds of latency, drops by a body at the reference mass of 7,1 to 7,4 metres fractured both legs and left it limping at 0,9 metres a second, and drops of 13,1 to 13,5 metres killed. The fracture depends on the leg crush thresholds, which are not yet measured.

## 8. Design Validation Cases

| Case | Expected result |
|---|---|
| The same 30 joules reach a person's head and torso with no armour. | The head takes 45 health and a 1,5 s daze; the torso takes 15 and no daze. |
| A blow delivers 40 joules to an unhelmed head of a person at full health, then to a helmed one whose layers stop most of it. | The first costs 60 health, less than three quarters of the maximum, and leaves 40 with a daze of 2 s; the second costs far less. A bare head struck by 50 joules dies with 25 health left in the pool. |
| Two blows of 30 joules reach an unhelmed head of a person at full health. | Neither reaches three quarters of the maximum alone, so the first costs 45 health and the second kills only because the pool is empty. |
| A full war hammer blow of 160 joules reaches an unarmoured torso, then a second reaches it. | The first costs 80 health and leaves a grave crush wound and a stagger; the second kills. |
| Two attackers wound the same arm, the first with 30 joules of cut and the second with 10, and the second lands a further blow that raises the wound to serious. | One wound; the first attacker's share stays on the record, and a bleed-out death is credited to whichever attacker has the largest total across the untreated wounds, the first. |
| A person takes a scratch. | The body is marked and no bleed opens. |
| A person takes a light cut on the right arm, then a second light cut on the same arm. | One wound record on the arm, now serious; the bleed rate rises from 0,4 to 1,2 a second. |
| A wolf takes one bite to the foreleg, then none. | The light bleed clots after about 20 seconds and the foreleg's effect lapses with it. |
| A pack bites the same hindleg of a deer three times in a chase. | The wound is serious, the bleed does not clot, and the deer dies of it unless it escapes and is treated. |
| A person flees with a serious cut dealt by another player and dies 70 seconds later. | The death is credited to that player; had the wound been bound first, it is not. |
| A body with a serious leg cut and a load that caps it at a walk. | The movement component grants a walk; removing the load leaves the injury's cap, not the load's. |
| A person in the starting outfit drops 7 metres, then 13,1 metres. | The first fractures both legs and leaves a limp; the second kills. |
| A person in the starting outfit, then one carrying 40 kilograms more, drop 10,5 metres. | The first takes 71,5 health and lives; the second takes 1,44 times the energy, 103 health, and dies. Worn armour stops none of either fall and counts only by its weight in the carried mass. |
| A person stands for twelve seconds in ordinary flames that cost 4 health a second, steps out for six seconds, and steps back for three. | The burn is light at the third second and serious at the tenth; the return opens a new bout, which at 12 health earns light and leaves the serious burn as it is. |
| A flyer passes its strain limit, then does so again before the wing has healed. | A serious wing wound: weaker climb, no hard pull-out, faster tiring. The second raises it to grave and the flyer is forced to land. |
| A leg wound opens while a player sprints at 150 ms latency. | The server stamps the cap with its move index and sends it with the next response; one correction, and the client replays from that index. |

## 9. Further Reading

- [Physical Materials User Guide](https://dev.epicgames.com/documentation/unreal-engine/physical-materials-user-guide-for-unreal-engine)
- [Understanding Networked Movement in the Character Movement Component](https://dev.epicgames.com/documentation/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine)
- [Gameplay Ability System](https://dev.epicgames.com/documentation/unreal-engine/gameplay-ability-system-for-unreal-engine)
- [Using Gameplay Tags in Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/using-gameplay-tags-in-unreal-engine)

## Continue Reading

Continue with the [Health and Wounds specification](Health-and-wounds.md) this guide implements, [Melee Combat (Technical)](<Melee-combat (Technical).md>) for the impact that produces a damage event, [Movement (Technical)](<Movement (Technical).md>) for the conditions injury feeds and the falls that wound, and [Taming and Control (Technical)](<Taming-and-control (Technical).md>) for the creature attack shapes and perception that share its reasoning, and [Fire (Technical)](<Fire (Technical).md>) for the burning that feeds burn wounds.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
