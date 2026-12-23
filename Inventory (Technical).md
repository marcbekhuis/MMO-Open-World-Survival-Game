# Inventory in Unreal Engine 5

A technical design and implementation research guide based on the [Inventory specification](Inventory.md) and the interaction rules of [Actions](Actions.md).

## Research Baseline

This guide follows the same Unreal Engine 5.9 baseline as [Movement (Technical)](<Movement (Technical).md>) and [Health and Wounds (Technical)](<Health-and-wounds (Technical).md>), and it keeps their migration boundary: items, stacks, containers and the rules that move them are plain data and pure functions, specified independently of Unreal actors. Unreal supplies the replication of that data, the line trace behind an interaction, and the screen that shows it. Epic publishes no inventory system; the Gameplay Ability System and the replication tools document the parts used here, and the model below is this project's own. The values come from the companion prototype, which ran every operation on a dedicated server at 150 milliseconds of added latency. The code is an implementation sketch: it shows the shape of the data and the order of the logic, and every call needs validating against the engine version in use before it becomes production code.

Two rules decide the whole design. Everything that changes what a body carries is judged by the server against its own stacks, and only readying, stowing and using an item are predicted on the client. Everything the client holds that points at an item points at it by a number the server allocated, never by the place it happens to sit.

---

## Table of Contents

1. [Stack Identity](#1-stack-identity)
2. [Containers Belong to Items](#2-containers-belong-to-items)
3. [The Hand and the Hotbar Are References](#3-the-hand-and-the-hotbar-are-references)
4. [Rearranging Is Authoritative](#4-rearranging-is-authoritative)
5. [Readying and Using Are Predicted](#5-readying-and-using-are-predicted)
6. [Interaction: Reach, Sight and Time](#6-interaction-reach-sight-and-time)
7. [Wear](#7-wear)
8. [The Inventory Screen](#8-the-inventory-screen)
9. [Server Defaults](#9-server-defaults)
10. [Design Validation Cases](#10-design-validation-cases)
11. [Further Reading](#11-further-reading)

---

## 1. Stack Identity

Every stack carried on a body has a number, allocated by the server when the stack comes into being and kept for the session. A stack is one kind of item with a count and, for items that have them, a condition and a maximum condition. Splitting a stack gives the new part a new number; merging two stacks keeps the number of the one that stays and retires the other's.

```cpp
using FStackId = uint32;   // 0 is "none"; allocated by the server, session-lifetime

USTRUCT()
struct FItemStack
{
    GENERATED_BODY()

    UPROPERTY() FStackId  Id = 0;
    UPROPERTY() FName     ItemDef;            // row of the item table
    UPROPERTY() int32     Count = 1;
    UPROPERTY() float     Condition = 0.f;    // zero for items without one
    UPROPERTY() float     MaxCondition = 0.f;
    UPROPERTY() FStackId  Container = 0;      // the container instance it sits in, 0 = loose in a hand
    UPROPERTY() uint8     Slot = 0;
};
```

The row that `ItemDef` names holds what is the same for every item of the kind: its weight, its stack size, the containers it may sit in, the hands it takes, and whether it is a large item carried in the arms. The catalogue that begins at [Items](Items.md) is the source of those values. An arming sword in bronze and one in steel are two rows, each with its own weight and hardness, that at first share one mesh and differ in its surface.

The number is what the rest of the system names. A client never asks to "use the third slot of the pouch"; it asks to use stack 4117. The slot is where the stack happens to be, and it may change between the moment a player presses a key and the moment the server reads the press.

## 2. Containers Belong to Items

A container is not a property of the body. It is a property of the item that provides it: a belt provides the pouch, a pack provides its grid, a sling strap provides one slot, a quiver provides its arrow rack, and a dropped bundle is a container with no item around it. The container instance carries the number of its providing stack, and the stacks inside carry the number of the container.

```cpp
USTRUCT()
struct FContainerInstance
{
    GENERATED_BODY()

    UPROPERTY() FStackId  ProvidedBy = 0;     // the belt, pack, sling or quiver stack; 0 for a bundle on the ground
    UPROPERTY() EReach    Reach = EReach::Pack;   // Hand, Pouch, Sling, Pack, Quiver
    UPROPERTY() uint8     SlotCount = 0;
};
```

Because the contents belong to the container and the container to the item, the rules the specification states follow without extra code. A pack dropped on the ground keeps its contents, because the contents never belonged to the body. Taking a pack off removes its grid from the body's reach and leaves the stacks where they are. A pack with anything in it is never dropped, swapped for another or put into a chest from the screen, so a loaded pack cannot be emptied into the world by a dragging mistake.

The sling is its own equipment place with one slot, separate from the pack, so a character carries a spear on the sling without a pack and takes the pack off without losing the spear. The wing-rig likewise has an equipment place of its own beside the pack's and provides no container; its weight counts towards the burden, and the server refuses to open it while the burden is over half the carrying capacity. The belt provides a single pouch whose slot count is set by the belt's quality, and that pouch stands for everything at the hip, sheaths included. The belt row of the item table carries the count (four for a plain belt, more for better ones), and a character who changes belt keeps the stacks that still fit and finds the rest set on the ground beside them, in a bundle, never destroyed.

## 3. The Hand and the Hotbar Are References

Being in hand is not a place. The hand holds a reference to a stack, and the stack stays where it is carried, so a ration readied from the belt pouch is still in the pouch while it is eaten, and a bite that is let go halfway leaves the rest of the ration where it was.

```cpp
USTRUCT()
struct FHandState
{
    GENERATED_BODY()

    UPROPERTY() FStackId  Ready[2] = {0, 0};   // the stack each hand is using; a large item occupies both
};

USTRUCT()
struct FHotbarSlot
{
    GENERATED_BODY()

    UPROPERTY() FStackId  Stack = 0;           // a reference, not a copy and not a position
};
```

A hotbar slot holds the same kind of reference, and a key press sends the stack's number and not the slot's. A slot that is being reassigned while the press is in flight therefore cannot make the client and the server ready different items: the press names the item the client saw when it pressed, and the server readies exactly that, or refuses it with a reason if the item is no longer within reach.

The hotbar holds only what is within quick reach, which the server checks against the container's reach class whenever a stack moves. A stack that leaves quick reach, by being moved to the pack, dropped or taken, leaves its slot; the slot becomes empty and nothing else fills it. Nothing reaches the hotbar by itself.

The hands are filled only by readying. A move into the hands is refused for any item that has a container it belongs in; only a large item, or a worn item being taken off, can be moved there. Everything else reaches the hands by the readying of section 5, which is what keeps the cost of reach honest: a ration cannot be dragged from the pack into a hand and eaten at once.

## 4. Rearranging Is Authoritative

Every move, merge, split, bundle, drop, take and put is a request. The server checks it against its own stacks and containers and answers with the new state, which the client sees about one round trip later. Nothing in rearranging is predicted: a stack the client believes it moved is, on the client, still where it was until the server's answer arrives, so a rejected move needs no rollback.

```cpp
UENUM()
enum class EInventoryRefusal : uint8
{
    None, HandsFull, NotInReach, WrongPlace, PackNotEmpty, StackTaken, Broken, NoLineOfSight
};

UFUNCTION(Server, Reliable)
void ServerRequestMove(FStackId Stack, FStackId ToContainer, uint8 ToSlot, int32 Count);

UFUNCTION(Client, Reliable)
void ClientMoveRefused(FStackId Stack, EInventoryRefusal Why);
```

The refusal comes back with its reason, so the screen can say why on release (section 8). The cases only the server can judge are the busy hand, a loaded pack put into a chest, and a stack another player took first. In the prototype's network runs, readying, eating to the last bite, dropping, merging, bundling, searching, taking and putting all ended with the client and the server holding the same stacks after every step. Whether the round trip can be felt on the screen over a real network is still to be tried; the design keeps "the moment they are placed" as its intent, and the delay is a cost of authority that a later pass may hide with a short optimistic highlight that never alters the stacks themselves.

## 5. Readying and Using Are Predicted

Readying, stowing and using an item are the operations the client begins before the server has answered, because they are what the player does in the middle of a fight and a delay of 150 milliseconds on a drawn weapon would be felt. The predicted ready reads only a snapshot taken at the moment it begins: the stack's number, the container it sits in and the time it will take, which is the base time of the container's reach class plus 0,15 seconds for every kilogram of the stack, as [Inventory](Inventory.md#reach-and-the-hotbar) sets out. The prediction never reads the live inventory again, so a rearrangement that lands while the ready is under way cannot change which item the player ends up holding.

```cpp
struct FReadySnapshot
{
    FStackId Stack;
    EReach   From;
    float    Seconds;       // base time of From + 0.15 per kilogram
    double   BeganClientTime;
};
```

The server runs the same ready from its own stacks. If the stack is no longer where the snapshot said, or is broken, or the hands cannot take it, the server refuses with a reason and the client's ready is cancelled and the hands return to guard. A ready is also refused while the character is knocked down, because a downed character can guard and nothing else, as [Actions](Actions.md#hands-items-and-readiness) states.

Stowing is the same operation run back. It takes the time a ready from the stack's container would take now, moves no stack, and on completion clears the hand's reference; cancelled partway, the item stays in hand. A large item carried in the arms has no container to go back to and is put down instead.

Using an item, eating a bite, thrusting, binding a wound, is predicted the same way and corrected by the server's account of what the use cost. A broken item, one at zero condition, cannot be readied or used at all.

## 6. Interaction: Reach, Sight and Time

An interaction, picking up an item, putting a log down, searching a bundle or a chest, needs two things on the client and on the server: the target within reach of the character, and a clear line of sight from the eyes to the middle of the target. A target behind a wall or on the floor above fails the line even when it is within the reach distance, so nothing is taken or searched through a wall. The first prototype measured only distance and facing and allowed exactly that.

```cpp
bool CanInteract(const AActor* Who, const FVector& TargetCentre, float ReachCm)
{
    const FVector Eyes = Who->GetPawnViewLocation();
    if (FVector::Dist(Eyes, TargetCentre) > ReachCm) return false;
    FHitResult Hit;
    return !World->LineTraceSingleByChannel(Hit, Eyes, TargetCentre, ECC_Visibility, IgnoreWho(Who));
}
```

The target's own collision is excluded from the trace, so the line is blocked only by something between the eyes and the target. The check runs when the interaction begins and, for a timed one, again while it is held; a character who walks out of reach or loses the line has the interaction cancelled, exactly as if the key had been released.

Letting go of the key before a search completes cancels it and opens nothing. Once the window is open it holds until it is closed or the searcher walks out of reach. A searched bundle disappears when it is emptied, which ends the search.

## 7. Wear

Every weapon, tool, piece of armour and container has a condition and a maximum condition, and a loss of condition is applied in one place, so the rule that a small share also comes off the maximum is written once.

```cpp
void FItemStack::Wear(float ConditionLoss, float MaxShare /*0.1*/)
{
    Condition    = FMath::Max(0.f, Condition - ConditionLoss);
    MaxCondition = FMath::Max(0.f, MaxCondition - ConditionLoss * MaxShare);
    Condition    = FMath::Min(Condition, MaxCondition);
}
```

A tenth of every condition loss comes off the maximum as well. A weapon loses condition in proportion to the energy it delivers; the starting rate for the spear is 0,02 condition per joule, so a 75-joule thrust costs 1,5 of its 100 and a spear lasts about 65 thrusts. Armour loses condition from the energy it takes: a wolf's 40-joule lunge took 0,35 condition off the gambeson it struck. At zero condition the item is broken: it cannot be readied or used, and a broken item already in hand is put away by the server. Repair restores condition only up to the current maximum and never touches the maximum.

## 8. The Inventory Screen

The screen is a view of the server's stacks, not a second store of them. It is laid out as square slots in three columns: the worn containers' grids on the left, the character with its equipment places around it in the middle, and burden, armour per region and vitals on the right. While a search is open the right column shows the searched container's grid instead. The character is a live copy of the player's own body in its idle pose, rendered into the screen under a neutral studio light so that the gear always shows clearly, whatever the light where the character stands; the copy stands in open sky far from the world so the world's lighting does not reach it, and the studio light is its own.

The drag rules are few. A stack dragged onto an empty slot moves there if the place accepts it. A stack dragged onto a different item swaps the two when each fits the other's place. A stack dragged off the screen is dropped on the ground. A hotbar slot is assigned by dragging an item onto it, swapped by dragging one slot onto another, and emptied by dragging it off the screen. A hover shows the item's description, mass, condition and uses, and a right click offers what applies, readying a pack item among them. A loaded pack is never dropped, swapped or put into a chest from the screen.

A move the rules refuse is marked on the slot while the item is dragged over it, in red, and says why on release in the refusal line of [UI and HUD](UI-and-HUD.md#clean-core-depth-on-demand): `Only the hands, belt pouch, sling and quiver go on the hotbar` for a pack item dragged to the hotbar, and the like for a spear into the belt pouch. A refusal only the server can judge returns with its reason from section 4 and is shown the same way. A refusal the player did not cause, such as pressing an empty hotbar slot, shows nothing.

## 9. Server Defaults

Every number is an overridable default, in line with [Server Settings](Server-settings.md#official-and-community-servers). The values below come from the prototype; the noise additions of worn armour are in [Armour](Armour.md#weight-breath-and-sound).

| Setting | Default | Notes |
|---|---|---|
| Base carrying capacity | 40 kg | Before any Carry Weight; the starting outfit weighs 9,9 kg |
| Belt pouch slots | 4, 6, 8 | Plain, traveller's, and master's belt |
| Pack slots | 10, 20, 30 | Small, travelling, and great pack |
| Quiver | 20 arrows or bolts, or 4 javelins | One kind to a quiver |
| Sling slots | 1 | Its own place, separate from the pack |
| Hotbar slots | 8 | Fixed; gear never changes it |
| Ready time, belt pouch | 0,4 s | Plus 0,15 s per kilogram |
| Ready time, sling | 1,0 s | A 2 kg spear: 1,30 s |
| Ready time, pack | 3,0 s | A pack ration: 3,045 s |
| Stow time | The item's ready time | Same container base and weight term |
| Wing-rig mass | 6 kg | Its own equipment place |
| Wing-rig load limit | 0,5 of carrying capacity | Above it the rig does not open |
| Share of a condition loss taken off the maximum | 0,1 | |
| Spear wear | 0,02 condition per joule delivered | About 65 thrusts to break |
| Pick up an item, put down a log | 0,3 s | Within 2 m, clear line from the eyes |
| Loose trunk, log, or chunk | Gone 30 minutes after it was last touched | Never on a rack, in a stone pen, on a vehicle, or inside a kept base's ring |
| Whetstone | Restores to 0,5 of the current maximum | Edged items only |
| Search a bundle | 1,5 s | Within 2 m |
| Search a chest | 2,0 s | Within 2 m |
| Refusal line | 1,5 s | Shown above the hotbar |

A bandage from the belt pouch is readied in 0,415 seconds, which is the pouch base plus the weight term, and the sling and pack figures above are the same sum.

## 10. Design Validation Cases

| Case | Expected result |
|---|---|
| A ration is readied from the belt pouch and eaten to the last bite. | The ration stays in the pouch while it is eaten; the stack shrinks bite by bite and the client and server agree after each. |
| A hotbar slot is reassigned while a key press for it is in flight. | The server readies the item the press named, or refuses with a reason; the client and server never hold different items. |
| A loaded pack is dropped by the character, not from the screen. | The pack lies on the ground with its contents; the body no longer has that grid. |
| A ration is dragged from the pack into a hand. | Refused: `Hands full` or the wrong-place reason; the ration reaches the hands only by readying, in 3,045 s. |
| A knocked-down character presses the torch's key. | Refused; the torch is not lit until the character is up. |
| A chest stands behind a wall within 2 m. | The prompt does not appear and a search request is refused on the server. |
| A search key is released at 1,0 s of a 2,0 s chest search. | Nothing opens; no window, no contents moved. |
| A spear at 100 condition thrusts for 75 joules. | Condition falls by 1,5 and the maximum by 0,15. |
| A broken spear is readied. | Refused with the broken reason. |
| A 2 kg spear from the sling is stowed. | The hands are empty after 1,30 s; the spear is on the sling and its hotbar slot is unchanged. |
| A character with a 40 kg capacity opens a wing-rig while carrying 21 kg, the rig included. | The rig does not open; at 20 kg or less it does. |
| A 25 kg log is lifted by a character in the starting outfit (9,9 kg) wearing a breastplate (9 kg more). | The burden is 43,9 kg against 40, over the limit (1,10 of capacity): the sprint is lost and a jog remains. A character without the breastplate carries 34,9 kg and keeps the sprint. |

## 11. Further Reading

- [Networking Overview for Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/networking-overview-for-unreal-engine)
- [Remote Procedure Calls in Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/remote-procedure-calls-in-unreal-engine)
- [Understanding Networked Movement in the Character Movement Component](https://dev.epicgames.com/documentation/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine)
- [Gameplay Ability System](https://dev.epicgames.com/documentation/unreal-engine/gameplay-ability-system-for-unreal-engine)

## Continue Reading

Continue with the [Inventory specification](Inventory.md) this guide implements, [Actions](Actions.md) for the readying and interaction rules it enforces, [UI and HUD](UI-and-HUD.md) for the prompts and refusal line, [Health and Wounds (Technical)](<Health-and-wounds (Technical).md>) for the body whose wear and death it serves, and [Movement (Technical)](<Movement (Technical).md>) for the load tiers that burden feeds.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
