# Fire

Fire is the oldest tool in the world and its most dangerous one. It cooks food and keeps a traveller alive through a frozen night, lights a hall and drives wolves back from a camp, and the same fire, let loose, runs through a dry meadow faster than a horse, eats a timber fort down to its stone footings, and pours from the throat of a dragon across a hillside. Every flame in the game, from a candle to a burning forest, follows one set of rules, and every flame looks like what it is: a living, moving thing that meets whatever it touches, rolls along ceilings, curls around corners, clings, spreads, and leaves the world blackened behind it.

This document is the conceptual design. Its implementation in Unreal Engine 5, from the server's rules for burning to the way fire is drawn near and far, is set out in [Fire (Technical)](<Fire (Technical).md>).

## What Burns

Fire needs fuel, air, and dryness, and the world supplies all three unevenly. Thatch, hide, cloth, oil, dry grass, brush, and seasoned timber catch easily. Green wood and living trees resist, wet ground and soaked cloth resist far more, and stone, earth, sand, and water do not burn at all. Dryness follows the weather and the season of [Weather, Time, and Seasons](Weather-time-and-seasons.md): a meadow that would barely smoulder after a week of spring rain goes up like tinder at the end of a dry summer, and the plains in late season are the [Highland Dragon](Creatures/Highland-dragon.md)'s hunting ground for exactly that reason.

Built things burn by their materials, as the [Building System](Building-system.md#damage-and-siege) sets out: thatch and timber are consumed, stone scorches and stands, and flames pass from one timber piece to the next until something stops them. Rain puts out what it can reach, and a fire under a roof keeps burning through a downpour.

## How Fire Spreads

Loose in the open, fire runs through grass, brush, standing crops, fallen wood, and the leaf litter of a forest floor. It runs fastest downwind and uphill, slowest into the wind and down a slope, and it stops at bare rock, water, roads, ploughed earth, and ground that has already burned. A line of flame laid across dry grass in a hard wind becomes a front a hundred metres wide in minutes; the same line on a still, damp morning creeps and goes out.

Living trees blacken, drop burning branches, and smoke from the crown, but they do not burn to the ground, and a forest fire passes through rather than erasing the forest. It leaves black trunks over grey ash, a smell that lingers for days, and open ground that greens again over the following seasons. A burned stretch is a landmark for a while and a record of what happened there, and in the [Ancient Forest](Biomes/Ancient-forest.md) it is an offence the [Treants](Creatures/Treant.md) do not forgive.

## Fire Meets What It Touches

Fire behaves like the fluid it looks like. Driven against a wall, it splashes and spreads across the face it struck. Pushed under a roof, it rolls along the ceiling and spills out of the windows and the eaves. Poured through a doorway, it fills the room beyond. It curls over the top of a shield wall and around the corner of a building, and it wraps a body it engulfs rather than passing through it.

Cover still works, because the curl is something to see and not something that burns. A dragon's jet harms only what a straight line from its mouth can reach, so a player pressed tight behind solid stone feels the heat, watches the flame lick over the top of the wall, and lives. A player at the lip of an overhang, half in the open, does not. The rule the bestiary gives, that the jet cannot bend and line of sight is the answer, holds for its liquid too: a drop that would fall behind a wall, out of the mouth's sight, is spent, and a puddle stops spreading at the edge of the shelter.

## Wind and Fire

The [wind](Wind.md) drives every fire in the world. A grass fire runs with it, flames lean with it, smoke streams along it, and sparks carried downwind start new fires ahead of the front, so the safe side of a burning meadow is always upwind. Fighting with fire means reading the air: a [Flame Wall](Magic/Spells/Fire/Flame-wall.md) raised into a stiff breeze leans back over its caster, and a fire set downwind of a camp is a gift to the people in it.

The air that great flyers push around counts as wind too. The great wingbeats of a dragon taking off or landing blow out torches, candles, and small fires beneath it, and they fan large fires, driving the flames outward and feeding them air, so a dragon that lands beside a burning building makes the fire worse. Burning mist from a dragon's own breath is carried by moving air like any other smoke, and a gust or another flyer's wingbeats can push it back over the dragon's rider or the people who called it down.

## Dragon Fire

The front of a dragon's jet is a burning mist, fuel thrown out so finely that it flashes into a wide, rolling billow of flame, bright enough to light a hillside and gone in a few seconds. Inside and behind it pours a heavier stream of burning liquid that arcs out to the jet's full reach, falls under its own weight, splashes from whatever it strikes, and clings there, still burning.

The mist is carried by the wind and does not last. It sets alight what it engulfs and fills hollows, doorways, and the space under eaves before it burns out, and in a strong wind it drifts and can turn back on the dragon's own side. The liquid behaves like the burning oil defenders pour from walls, only worse. It lies in puddles that burn far longer than ordinary fire, runs downhill into gullies and ditches, sticks to timber, shields, armour, cloaks, and skin, and sets alight anything flammable it touches. A wall it splashes keeps burning after the dragon has turned away. Liquid that lands on a slope still runs downhill, out of sight or not, so a gully or a ditch below the fire is no refuge.

The height of a pass matters. The mist keeps the dragon's own speed and flies on past whoever stands below, so almost all the harm of a fly-past comes from the liquid that lands on them, and a dragon coming in low is the one to run from.

Clinging fire is hard to put out. A splash of water, a dousing spell, or a few handfuls only weakens it and shortens its burn. Soaking it puts it out: steady rain on a patch in the open, wading into water, or a full bucket emptied over a small patch. Sand, earth, and snow smother it outright, and so does a heavy cloak or hide thrown over it and held down. Open water and soaked ground blunt it where it lands, which is why the [Royal Dragon](Creatures/Royal-dragon.md)'s fire does least on a wet morning by a river.

## Burning Bodies

Characters and creatures catch fire like anything else. Clothing, hides, fur, and feathers burn, and fire harms a body by the second, never all in the first moment. Only the hottest fire touching it counts: the dragon's mist is by far the fiercest, then a burning puddle underfoot, then liquid clinging to the body, then ordinary flames. Armour takes some of the heat, plate the most. The longer a body stays in the fire the deeper the burn it carries away, as [Health and Wounds](Health-and-wounds.md#wounds) describes. A single splash left to burn costs a healthy person about four tenths of their health, which is why soaking and smothering are worth the moment they take.

Ordinary flames on a body can be beaten out or rolled out on the ground. Clinging fire cannot be beaten out; it has to be smothered, soaked, or taken off. That is the decision a dragon's liquid forces in the moment it lands: a shield burning on a warrior's arm can be dropped and fought without, a burning cloak can be torn off, and a fighter who keeps both and hopes it goes out will be wearing the fire for a long time. Dropped gear lies where it fell, under the ordinary rules of [Death and Loss](Death-and-loss.md), and may not survive the burning.

Most animals fear fire, and a creature on fire panics and runs, which is how a single burning beast can carry a fire across a field. Creatures that fear fire hesitate at a wall of flame, as [Flame Wall](Magic/Spells/Fire/Flame-wall.md) notes, and a camp ringed by fire is safe from most of the night's hunters, if not from the ones that bring their own.

## Smoke and Light

Every fire makes smoke, and a large fire makes a column that stands over the land for kilometres, leaning with the wind aloft. A burning settlement can be seen from the next valley, and a grass fire tells every rider on the plains where the dragon is hunting. Downwind of a great fire the plume spreads into a haze that carries for kilometres: ash falls like grey snow on roofs and fields far from any flame, the sun hangs in the sky as a dull red disc, and sunset under the smoke turns the whole horizon the colour of embers. A burning region is felt long before it is seen. Close to, thick smoke is cover: it blocks sight, hides a crossing or a retreat, and tears away in a gale or under a great flyer's wingbeats.

Fire throws embers too. A large blaze or a dragon's jet at night sends sparks climbing on its own heat into the dark, where the wind takes them in long, glowing streams that drift and wink out, and the air above every fire, above a dragon's breath, and above sun-baked desert stone shimmers and bends whatever is seen through it. Where dragon fire meets water it hisses into a burst of steam.

Fire is also light, and light that moves. A torch or a burning wall throws shadows that swing and flicker, and a dragon's jet lights a whole hillside orange for the length of its pour. When dragons fight inside a cloud bank, the watchers below see only the clouds lit from within, blooming and fading with each jet, as [Weather, Time, and Seasons](Weather-time-and-seasons.md#clouds) describes.

## Continue Reading

Continue with [Fire (Technical)](<Fire (Technical).md>) for how burning is decided and drawn, [Wind](Wind.md) for the air that drives it, [Survival](Survival.md) for the warmth a fire gives, [Ember Bolt](Magic/Spells/Fire/Ember-bolt.md) and [Fireball](Magic/Spells/Fire/Fireball.md) for the fire a mage brings, the [Building System](Building-system.md#damage-and-siege) for how built things burn, and the [Royal Dragon](Creatures/Royal-dragon.md) and [Highland Dragon](Creatures/Highland-dragon.md) for the fire that matters most.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
