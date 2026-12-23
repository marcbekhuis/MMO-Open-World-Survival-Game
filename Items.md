# Items

Everything a character owns is a thing with a weight, a place it is carried, and a job it does. An axe hangs on a sling and fells a tree; the tree becomes logs that fill both arms; the logs become a wall, and the offcuts of the wall become the charcoal that smelts the iron for the next axe. This document is the entrance to the catalogue of those things. It sets the rules that every item obeys, and the files it leads to hold the items themselves, each with where it comes from, what it is for, what it weighs, and how it is carried. The rules for carrying, readying, and wearing out are in [Inventory](Inventory.md), the work that takes materials from the world is in [Gathering](Gathering.md), and the work that turns them into goods is in [Crafting](Crafting.md).

## The Catalogue

- [Raw materials](Items/Raw-materials.md): timber, stone, ore, crystal, earths, plants, hides, and the common parts of animals.
- [Creature parts](Items/Creature-parts.md): the signature parts that only one kind of creature yields, and the enchantments they carry.
- [Worked materials](Items/Worked-materials.md): charcoal, planks, bars, leather, cloth, glass, and everything else that stands between the wild and the finished thing.
- [Tools and lights](Items/Tools-and-lights.md): the tools of gathering, building, climbing, and fishing, and what a traveller sees by.
- [Weapons](Items/Weapons.md): blades, axes, blunt weapons, poles, bows, crossbows, thrown weapons, and shields, in every metal.
- [Armour and clothing](Items/Armour-and-clothing.md): what is worn against a blow, against the weather, and for show.
- [Food and drink](Items/Food-and-drink.md): raw and kept food, the dishes of every region, and water.
- [Remedies and alchemy](Items/Remedies-and-alchemy.md): bandages, salves, draughts, poisons, and protective gear.
- [Containers and transport](Items/Containers-and-transport.md): belts, packs, barrels, and chests, tack, carts, and carriages.
- [Building pieces and stations](Items/Building-pieces-and-stations.md): what walls are made of, the workshops, furniture, and siege engines.
- [Valuables and documents](Items/Valuables-and-documents.md): coin, treasure, maps, and keys.

## Every Item Earns Its Place

An item exists because it has a source, a use, and a cost in weight. A drop with nothing to do is a disappointment in a pack, so every part a creature leaves behind has at least one thing it is wanted for, and every material named in a recipe can be found, grown, or bought somewhere in the world. Materials that would only repeat one another are a single item: pine, spruce, and larch are all softwood, and the bone of a deer is the bone of a wolf. The world shows the difference between them in bark, grain, and colour, and the store at home does not.

Variety goes where it makes the world feel wide. Food, clothing, weapons, and armour change from people to people and from region to region, so a table on the coast looks nothing like a table under the mountain, and a sword from one realm can be told from its neighbour's across a room. Those differences are of name and shape. An elven arming sword and a dwarven one are two different things to look at and obey the same rules in the hand.

There is one set of goods in the world, and everyone uses it. The guard at the gate, the smith at the anvil, and the bandit on the road wear, carry, and wield the same clothing, armour, tools, and weapons that players make and buy, and leave them behind when they fall.

## How an Item Is Carried

Each table in the catalogue names one of these ways of carrying.

| Carried | Meaning |
|---|---|
| **Pack (n)** | Fits a belt pouch or a pack, up to *n* in one slot. Items with a condition of their own never stack, except small thrown ones, which share one |
| **Sling** | A long thing that hangs on the sling, or takes a slot in the pack |
| **Arms (n)** | Too large for any container: carried in both arms, up to *n* of one kind at a time, or in a cart, on a goods saddle, or in store |
| **Worn** | Sits in its own place on the body |
| **In hand** | Held in one hand or both while it is used, and set down rather than stowed |
| **Quiver (n)** | Rides in the quiver, *n* to a quiver, or as the other way named beside it |
| **Hauled** | Too heavy for a person: dragged, drawn, or led |
| **Placed** | Stands where it is set down or built, and is used there |

Weights are in kilograms for a single item, and a stack weighs what its parts weigh. Every number in the catalogue is a starting value that a server may override, like all balancing values under [Server Settings](Server-settings.md#official-and-community-servers).

## Weight Is Conserved

Nothing weighs more than what went into it. A chunk of ore holds four bars of iron and a good deal of slag; four logs hold one timber wall, sixteen billets of offcuts, and a heap of chips and bark. What a workshop throws away is weight that somebody hauled for nothing, so the first craftsman to set up beside the mine or the forest saves everyone after them the difference, and [refining close to the source](Gathering.md#timber-stone-and-ore) is one of the oldest ways of making a living.

## Metal, Stone, and Skill

Anything with an edge, a point, or a plate is made in a material, and each is an item of its own. A bronze sword and a steel one are the same shape in a different metal, and they differ in weight, in hardness, and in how long they last.

| Material | Weight of its metal parts | Hardness | Character |
|---|---|---|---|
| **Stone** | As listed | Lowest | The first tools and spears, knapped by hand from what lies on the ground |
| **Copper** | 1,1 | Low | Too soft for a weapon. Tools, kettles, canteens, and wire |
| **Bronze** | 0,9 | Middling | Cast a little shorter than steel and so lighter in the hand; bites iron ore slowly |
| **Iron** | 1,1 | Good | Forged thick to be strong, and heavy for it. The metal of working towns |
| **Steel** | 1,0 | High | The measure the other weights are given against. Keeps an edge and works the hardest seams |
| **Adamant** | 1,25 | Highest | Dense, dark, and rare, from the deepest places. Slow to swing and terrible to be struck by |

Only the metal part of an item changes weight, so a spear hardly notices what its head is made of and a greatsword feels it in every stroke. A heavier weapon starts slower and lands harder by the ordinary rules of [Melee Combat](Melee-combat.md#weight-in-motion), so adamant is a choice rather than simply an improvement: the great war hammer it makes is worth its fame, and an adamant dagger is mostly expensive.

The maker decides the rest. Quality follows the craftsman's rank, the grade of the material, and the station, as [Crafting](Crafting.md#quality-and-specialisation) sets out, and shows as a higher maximum condition and a finer finish. What a craftsman can make at all is opened by rank in the craft. No recipe is ever found, bought, or handed over.

## The First Hour

A character who has lost everything still has two hands. Sticks, loose stones, and plant fibre are picked up without a tool, and from them come a stone knife, a stone axe, and a stone pick, none of them good and all of them enough. The axe brings down a thin tree, the tree gives four logs, the first billet becomes the shaft of a stone spear, and the logs and a few bundles of reed are a roof before dark. A newcomer who starts in a [great city](Structures/Great-cities.md) is spared that. They are handed the outfit of [Inventory](Inventory.md#weight-and-strength-mechanics), a belt, a sling strap, and a small pack, a gambeson, a militia spear, a torch, bandages, and rations, weighing 9,9 kilograms together, and no merchant will give them a coin for any of it.

## Continue Reading

Continue with [Raw materials](Items/Raw-materials.md) for where every item begins, [Crafting](Crafting.md) for how one thing becomes another, [Inventory](Inventory.md) for the slots and weights they are carried by, and [Economy and Trade](Economy.md) for what they are worth.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
