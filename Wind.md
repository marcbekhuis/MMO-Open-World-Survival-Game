# Wind

Wind is the one force in the world that touches everything at once. It leans the smoke over a settlement, runs in waves through a meadow, snaps the banners on a town wall, drives a grass fire up a hillside, and decides what a flight costs. In this game it is a single system, the wind field, which every other system reads, so the canopy, a campfire, a rider's cloak, and a dragon's wings all answer to the same air. A player who learns to read the wind in one place can read it everywhere, and when something large moves through the air, the whole landscape shows it.

This document is the conceptual design. Its implementation in Unreal Engine 5, from the field itself to the foliage, cloth, effects, and clouds that draw it, is set out in [Wind (Technical)](<Wind (Technical).md>).

## The Shape of the Air

The wind at any point is built from the same few layers everywhere in the world. Each region has a prevailing wind, a direction and a strength set by the season and the weather of [Weather, Time, and Seasons](Weather-time-and-seasons.md), and the prevailing winds shift with the calendar so that a route is easy one way and hard the other. Near the ground that wind is weak and broken, torn up by forests, ridges, and buildings, and it grows stronger and steadier with height, so a meadow can be still while the treetops above it roar. Where wind meets a slope it is thrown upward, which is the lift that ridge-soaring birds and [flyers](Flight.md#flying-with-and-against-the-wind) ride along a mountain face. By day, sun-hot ground breeds rising columns of air that drift with the wind, strongest over the [Mesa](Biomes/Mesa.md) and the [Scorching Desert](Biomes/Scorching-desert.md); by night they die away, and cold water breathes a gentle sink.

These layers are the world's own weather, the same for every player at the same place and hour. On top of them sits a last, local layer: the air that great bodies push around as they move, described below. Together they are the wind field.

## What the Wind Moves

Anything light enough to move does. Leaves and branches sway, and whole trees lean in a gale, crowns first. Grass and standing crops run in waves that show the gusts coming across a field before they arrive. Cloth answers at every scale: cloaks and hoods, tent walls, awnings, sails, the hides stretched over a frontier shelter, and the banners that tell a rider the wind's direction from a kilometre away. Hair, fur, and feathers lift and settle. Smoke leans and shreds, dust and dry snow lift off exposed ground in a hard wind, leaves skitter across a road, and open water roughens into whitecaps. Clouds drift with the wind aloft, which is often a different wind from the one at the ground.

It is the same field that steers fire, flight, and smoke, drawn where a player can see it, so reading it is a skill. A traveller who watches the grass knows where a fire will run. A rider who watches the clouds knows which layer of air will carry them home. A hunter who notices the smoke from their own fire leaning toward the herd knows the herd will smell it.

## Wings in the Air

Every flyer holds itself up by throwing air down, and the bigger the flyer, the more air it moves. A sparrow stirs nothing anyone notices. A horse-sized flyer settling into a clearing flattens the grass in a ring around itself and sets the nearest branches nodding. A [Royal Dragon](Creatures/Royal-dragon.md) is another matter: each downstroke drives a pulse of air toward the ground, and when it flies low over a forest the canopy bows beneath it in a moving trough, crowns thrashing in its wake and settling slowly once it has passed. A [Highland Dragon](Creatures/Highland-dragon.md), with nearly three times the span, flattens a meadow on landing and lifts a wall of dust and loose grass around itself as it runs into the air. Over water the same air tears the surface: a dragon skimming a lake or the sea leaves a line of spray and spreading ripples beneath its track, and one landing on a shore throws a ring of spray before it touches down. On a mountain slope its landing or a hard downwash sets loose snow sliding in small sloughs and pours dust and grit off the ledges below, so the mountain itself seems to flinch.

How much air a flyer moves depends on what it is doing. A standing launch, a hover, or a laden climb is the hardest work and the loudest wind, and a flyer settling onto the ground throws its air outward along the ground in every direction. In fast level flight the steady wash is spread thin along the track, and what bends the canopy beneath a low flyer is the beat of its wings, a pulse with every downstroke, and the pair of turning eddies its wingtips leave behind. A flyer gliding on locked wings leaves only a faint, even wake and none of the pulses, and a diving flyer with its wings folded leaves nothing, so a hunter that comes in on a long glide arrives without the warning its wingbeats would have given. The [Flying Leviathan](Creatures/Flying-leviathan.md) is held up by mana rather than wings and pushes no air down; it is the one great flyer that passes over a forest without bending it.

The trough a big flyer leaves does not vanish when the flyer does. It rolls on behind the flyer's track as a pair of turning eddies that drift with the prevailing wind and sink slowly, so the treetops along a dragon's path keep stirring for several seconds after it has gone, and an observer on a ridge can trace its line across a valley long after the animal itself has passed behind a hill.

## The Downwash in Play

The air a flyer throws down is a rule of the world, not only a sight, and every player near the flyer sees the same thing happen beneath it. Its wingbeats blow out the small flames under it, fan the large ones, carry burning mist, and tear smoke apart, by the rules of [Fire](Fire.md#wind-and-fire). Over dry ground, fresh snow, or the ash of a burned field, a landing or a standing launch raises a short-lived cloud that blinds everyone inside it for a few seconds, the flyer's rider included. Tall grass flattened by the downwash no longer hides what was lying in it.

## Reading the Sky

Because the downwash is part of the world, a flyer announces itself before it is seen. The first sign of a dragon in forest country is often a disturbance in the canopy a few hundred metres off, a line of crowns bowing in sequence with no wind to account for it, while the birds lift ahead of it as [Birds](Creatures/Birds.md) describes. Players who know the sign take cover long before the animal clears the trees, and players who mistake it for a gust learn the difference once. A flyer that wants to arrive unseen has to glide, which means it must have the height to glide from, and that is a choice a careful observer can read as well.

Clouds carry the same signs higher up, torn and curled by every flyer that passes through them, which is what makes the [clouds of the sky](Weather-time-and-seasons.md#clouds) a place to hide, to hunt, and to be found.

## Continue Reading

Continue with [Wind (Technical)](<Wind (Technical).md>) for how the field is built and drawn, [Flight](Flight.md) for what the wind costs a flyer, [Fire](Fire.md) for how it drives a blaze, and [Weather, Time, and Seasons](Weather-time-and-seasons.md) for the prevailing winds and the clouds they carry.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
