# Inventory And Storage System

What a character carries is what they wear, what they hold, and what fits in the containers on their body, and nothing more. There is no bottomless bag: every slot comes from a piece of gear, every item weighs something, and everything carried into danger can be lost there. This document sets out how characters carry things, how quickly they can reach them, what happens to things left in the world, and how gear wears out. How weight slows the body is set out in [Movement](Movement.md#carrying-weight), and what a death costs in [Death and Loss](Death-and-loss.md). The items themselves, with their weights and stack sizes, are in the catalogue that begins at [Items](Items.md). The model that keeps every carried stack identifiable between client and server is set out in [Inventory (Technical)](<Inventory (Technical).md>).

## Design Philosophy

Inventory is gear-driven: a character starts with no general-purpose inventory slots and gains storage only by wearing things that provide it. A belt brings pouches, a pack brings bulk, a quiver brings arrows within reach. This makes equipment a choice about capacity as much as protection, prevents unlimited carrying, and ties every loot decision to a character's build, their route, and the risk they are taking.

## Equipment

A character wears equipment in a set of places on the body, each holding one item.

- **Head** for a hood, cap, or helmet. A padded cap or a mail coif can be worn beneath a helm.
- **Face**, for a scarf, filter, or mask, which cannot share the head with a closed helm.
- **Jewellery**, at the neck, on the brow, and on the hands, for looks, and for the one charm that does something.
- **Body**, in three layers worn one over another: an under layer such as a shirt or a padded gambeson, a middle layer such as a mail hauberk, and an outer layer such as a breastplate or a coat. The layers stack as [Armour](Armour.md#coverage-and-gaps) describes.
- **Arms**, **hands**, **legs**, and **feet**, for sleeves and vambraces, gloves and gauntlets, trousers and greaves, and boots.
- **Cloak**, worn over everything, for weather rather than war.
- **Belt**, which carries one pouch at the hips, sheaths included, with as many slots as the belt's quality allows: four on a plain belt, six on a better one, eight on the best.
- **Back**, which takes one pack.
- **Wing-rig**, a place of its own for the folded frame of [Flight](Flight.md#gliding), so a traveller can wear a pack and a rig together. The rig weighs 6 kilograms and refuses to open when the load is over half of what the body can carry.
- **Sling**, a strap of its own with a single slot for one long weapon, shield, or tool. It is a place apart from the pack, so a character can carry a spear without a pack and take the pack off without losing the spear.
- **Quiver**, worn at the hip or on the back, for twenty arrows or bolts, or four javelins.

Every character also has two hands, and each hand holds one thing. A sword and a shield take one hand each; a greatsword, a bow, or a heavy log takes both. The hands are a character's only storage before they own any gear, and they are where anything too large for a container is carried.

## Containers and Capacity

Capacity is counted two ways at once: slots and weight. Each container provides a number of slots, and each slot holds one stack of one kind of item, up to that item's stack size. Small, uniform things stack deeply, so a pouch slot holds a fistful of coins, a bundle of arrows, or several strips of dried meat, while an item with its own condition, such as a knife, a helmet, or a hammer, takes a slot to itself. Weight is counted across everything, slots or not, and it is weight that decides how burdened a character is.

The belt's pouch is the small container at the hip: four slots on a plain belt, more on a finer one, for the essentials a character needs within reach, such as food, bandages, coins, arrows, reagents, or a small tool. Every container belongs to the item that provides it, the belt, the pack, the sling strap, or the quiver, so a pack dropped on the ground keeps what is in it. A pack is the one large container, worn on the back. A small pack holds ten slots, a travelling pack twenty, and a great pack thirty, and the bigger the pack, the heavier it is empty and the more it pulls at its wearer when full. Things too large for any container, a log or a chunk of ore as [Gathering](Gathering.md#timber-stone-and-ore) cuts it, a dressed stone block for a wall, are carried in the arms, which is why hauling building material is slow, two-handed work. Every container a body can wear or a base can hold is listed in [Containers and Transport](Items/Containers-and-transport.md).

Magic pouches and magic packs are rare late-game containers made through the enchanting of [Crafting](Crafting.md). They hold more slots than their size suggests or lighten what they carry, and their cost and rarity keep them a prize rather than a standard. The [Item Box](Magic/Spells/Misc/Item-box.md) spell gives a mage a private store outside the body altogether: what it holds weighs nothing, cannot be reached by anyone else, and is not lost on death, at a mana cost that keeps it powerful without making ordinary storage pointless.

## Weight And Strength Mechanics

Every item has a weight in kilograms, and a stack weighs what its parts weigh. The interface always shows the current burden against the character's capacity, which starts at 40 kilograms and grows with the Carry Weight stat of [Player Progression](Player.md#stat-point-allocation), so characters built for heavy armour, hauling, mining, or group logistics can carry more before the burden bites. Each step of Carry Weight adds the same amount of capacity, and the step's rising point cost is what makes a great hauler a real investment. The starting outfit of belt and pouch, sling strap, small pack, gambeson, spear, torch, bandages, and rations weighs 9,9 kilograms, a quarter of the starting capacity. A breastplate on top takes the burden to about half of it, and a 25-kilogram log in the arms then carries a lightly armoured character past the limit and takes the sprint from them, where a character in the plain outfit still keeps it, so hauling costs speed in proportion to what the hauler already wears.

The burden falls into four tiers, and each one changes how the body moves, as [Movement](Movement.md#carrying-weight) sets out.

| Burden | Effect | Starting values |
|---|---|---|
| **Under three quarters of capacity** | No penalty | Full speed and handling, stamina costs as normal |
| **Approaching the limit** | Slightly slower, slightly heavier to start, stop, and turn | Up to full capacity: 0,95 of normal speed, 0,85 of normal handling, stamina costs 1,1 times |
| **Over the limit** | No sprint, a slower jog, and every gait costs more stamina | Up to a quarter over: 0,9 of normal speed, burst gone, stamina costs 1,5 times |
| **Severely overweight** | Walking only, no jumping, and stumbles on slopes; unable to move at half again the capacity or more | Up to but not including half again the capacity: recovering gaits only, no jumping, speed and handling of the tier before; at half again the capacity or more, no movement |

The handling figure is the share of a body's usual acceleration, braking, and turning that it keeps, so a lower number means longer starts, stops, and turns. Each starting value holds from the tier's lower edge to its upper one, and a tier that gives no figure of its own keeps the one before it. Every one is a default that a server may override ([Movement (Technical)](<Movement (Technical).md#92-load>) holds them as data).

## Reach and the Hotbar

Where an item sits decides how quickly it can be brought to hand, and there are three places to carry it. An item already in a hand is ready. The belt pouch, which stands for everything at the hip, sheaths included, is the quickest container, with a base ready time of 0,4 seconds. The sling, which holds one long weapon, shield, or tool, has a base of 1,0 seconds. Inside a pack the base is 3,0 seconds, a long fetch with both hands busy. To each base is added 0,15 seconds for every kilogram the item weighs, so a 2-kilogram spear unslung from the sling takes 1,3 seconds and a war hammer takes longer still. These are starting values; a server may override them. [Actions](Actions.md#hands-items-and-readiness) describes the readying itself, and readying straight from the pack in a fight is a real risk.

Stowing is the reverse. A stow action puts the held item back where it is carried and takes that container's ready time again, so returning the same spear to the sling takes another 1,3 seconds. This is how a character empties their hands without dropping anything, and a reason to keep light items on the belt before a climb or a glide.

The hotbar of [UI and HUD](UI-and-HUD.md#clean-core-depth-on-demand) has eight slots, a fixed number that gear never changes, and each slot is bound to a key. It shows only what is within quick reach: the hands, the belt pouch and sheaths, the sling, and the quiver. An item in the pack cannot sit on the hotbar until it has been moved somewhere within reach, and an item that leaves quick reach leaves its slot. Nothing reaches the hotbar by itself: the player chooses what sits on it and in what order. A new character begins with the spear, a bandage, and the torch on the first three slots, and from then on the player drags an item onto a slot, drags one slot onto another to swap them, or drags a slot off the screen to empty it. A slot points at the item itself and not at the place it sits, so moving the item within reach does not unbind it.

Managing the inventory itself is immediate in intent: the inventory view opens at any time without stopping the world, and items move between pouch, sling, and pack the moment they are placed. The hands are the exception. They are filled only by readying, never by dragging, so that a ration or a spear cannot be moved from the pack into a hand and used at once, skipping the fetch that readying is meant to cost. Only a large item, which has no container it belongs in, or a worn item being taken off, can be moved straight into the hands. What takes time is bringing an item to hand, and the hotbar shows exactly which items can be brought to hand quickly. The screen and its rules are described in [UI and HUD](UI-and-HUD.md#the-inventory-screen), and the way the server judges every move in [Inventory (Technical)](<Inventory (Technical).md#4-rearranging-is-authoritative>).

## Items in the World

Items put down in the world stay in the world as things. A dropped stack of arrows lies where it fell, and stacks of the same item lying together merge into one. Small items of different kinds lying together gather into a bundle, a single object on the ground that is opened like a container, so the scattered contents of a spilled pouch become one small heap rather than a dozen glinting pickups. Large items and items with their own condition always stay separate and whole: a sword lies on the grass as a sword, a shield as a shield, a log as a log, and an arrow that missed sticks where it struck. The trunks, logs, and loose chunks of [Gathering](Gathering.md#timber-stone-and-ore) are the exception to staying: left alone outside a store or a kept base, they are gone in about 30 minutes. Because items are physical, they can be hidden by dropping them in undergrowth or a hollow, and found by anyone who looks there.

Picking things up, opening bundles and containers, and searching the dead are interactions under [Actions](Actions.md#interacting-with-the-world). A corpse, a chest, or a bundle is searched first, a short held action that keeps the searcher crouched over it and exposed, and once it is open its contents move as freely as anything in the inventory.

## Wear and Repair

Every weapon, tool, piece of armour, and container has a condition and a maximum condition. Use wears both. Each blow struck, each blow taken, and each swing of a pick lowers the item's condition, and a tenth of the same wear comes off its maximum (a starting value), so the maximum records how hard an item has been used over its whole life. A death wears everything the character carried in the same way, as heavy use would.

Repair at the stations of [Crafting](Crafting.md) restores condition up to the item's current maximum, for materials in proportion to the condition restored, and repair itself never lowers the maximum. In the field a whetstone brings an edge back as far as half of its maximum and no further. It makes no difference whether an item is repaired often or seldom: a hammer repaired at half condition and one repaired at a fifth have lost exactly the maximum their use has cost them, and nothing more. A finely made item begins with a higher maximum, which is part of what a master craftsman's work is worth.

Condition matters in use. A dull or chipped edge glances more often and cuts less, a dented plate or a split run of mail stops less, and a worn tool takes less from each blow. Wear follows what the item does: a spear, for instance, loses 0,02 of its condition for every joule it delivers, so it lasts about sixty-five thrusts before it breaks. At zero condition an item is broken and cannot be readied or used until it is repaired. Once its maximum has worn away entirely it can no longer be repaired at all, and its last value is the material it can be broken down for. This is the steady retirement of gear that [Economy and Trade](Economy.md) relies on as one of its sinks.

## Strategic Depth

Weight and slots make every outing a decision about what to keep, abandon, hide, sell, or come back for. Heavy armour, rare ore, siege supplies, food, treasure, and spare weapons all compete for the same capacity, which gives Carry Weight investment, storage gear, pack planning, and settlement logistics real value, especially during raids and long expeditions. Because everything carried is also everything at risk under [Death and Loss](Death-and-loss.md), and because most of it eventually moves through the markets of [Economy and Trade](Economy.md), packing for a journey is as much an economic decision as a logistical one. Mounts extend what a traveller can move under the same gear-driven rule, carrying only what their tack holds, as [Creature Riding](Creature-riding.md#care-and-tack) sets out.

## Continue Reading

Continue with [Items](Items.md) for the catalogue of everything that can be carried, [Inventory (Technical)](<Inventory (Technical).md>) for the implementation of stacks, containers, and readying, [Actions](Actions.md) for how items are brought to hand and how the world is searched, [Armour](Armour.md) for the equipment worn for protection, [Player Progression](Player.md) for the Carry Weight stat, [Building System](Building-system.md) for the chests and stores of a base, and [Item Box](Magic/Spells/Misc/Item-box.md) for the mage's private store.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
