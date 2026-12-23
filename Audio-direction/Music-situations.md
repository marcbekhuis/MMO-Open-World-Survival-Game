# Music Situations

This file covers every situation in which the game plays music, or deliberately plays none. For each one it gives the register the score uses, what the player hears, and the tempo and metre the music keeps. It applies the direction of [Audio Direction](../Audio-direction.md) to the moments of actual play. A composer, a sound designer, or anyone generating a prototype track can start from the row for a situation without having to reconstruct how that moment should sound.

## The Registers

Every situation uses one of six registers. Each register is a step in the scale of the score described in [Audio Direction](../Audio-direction.md#music-a-folk-score-that-grows-with-the-stakes):

- **Silence.** No score at all: only the wind, the weather, the creatures, and the player's own body. Silence is the most common register in the game, and it is a choice, not an absence.
- **Ambient.** One or two instruments of the local tradition, sparse, with long rests: a whistle, a harp, a drone, or a voice far off.
- **Band.** The local folk band playing a full tune at an easy pace, with melody, accompaniment, and a light drum.
- **Band in full cry.** The band driving hard for a fight: fiddles sawing, drums, a hurdy-gurdy drone, and voices shouting rather than singing.
- **Set-piece.** The full orchestra beneath the band, with a trained soprano or tenor, a choir, and the main theme. It is kept for the moments listed in the hub.
- **In-world.** Music played by musicians inside the world, as described under [Music in the World](../Audio-direction.md#music-in-the-world). When it is playing, the score steps aside.

"The local tradition" means the tradition assigned to the region or town the player is in, with the fallback the hub describes. Every situation below follows the rule that [the score never knows more than the player](../Audio-direction.md#music-a-folk-score-that-grows-with-the-stakes): a threat enters the music only once the player has seen or heard it, or has been struck by it. Pieces that may play one after another belong to one family and blend as described in [Music That Flows](../Audio-direction.md#music-that-flows).

## Before the World

The music before play introduces the main theme in its simplest form and lets the player hear their people's tradition before they first set foot in the world.

| Situation | Register | What plays | Tempo and metre |
|---|---|---|---|
| Title and main menu | Ambient | The main theme in its plainest form, a lone fiddle or a voice over a drone, repeating with variations for as long as the menu stays open | Slow, about 60–70 BPM, 3/4 or free |
| [Character creation](../New-player-experience.md#character-creation) | Ambient | The main theme in the tradition of the people being shaped. It changes as the player moves between humans, elves, and dwarves, so the choice of people is also heard | Slow, about 60–75 BPM |
| Waking into the world for the first time | Set-piece | The only set-piece the player hears before any danger. The main theme rises to full orchestra and choir over the great city, then settles back into the city's own tradition | Broad, about 70–80 BPM, rising |

## Cities and Settlements

In a settlement, most of what the player hears comes from people rather than the score. The score fills the gaps between musicians and goes quiet wherever a place is loud enough to make its own music. Every row follows the town mood described in [NPC Minds](../NPC-minds.md#town-mood).

| Situation | Register | What plays | Tempo and metre |
|---|---|---|---|
| [Great city](../Structures/Great-cities.md) by day | In-world, with ambient between | Street musicians on corners and in squares, and between them the city's tradition played softly beneath the crowd | Moderate, about 90–110 BPM |
| Tavern | In-world | The tavern band plays jigs, reels, and drinking songs with choruses the room sings along to, and slows to ballads late at night | Jigs in 6/8 at about 110–125 BPM, reels in 4/4 at about 100–115 BPM |
| A smith at work | In-world | A single voice singing to the blows of the hammer, a whole hall of voices among dwarves. It pauses while the iron heats | Set by the hammer, about 60–90 blows a minute |
| Temple or shrine | In-world, then ambient | Chant from the priests, Latin for the old faiths, with bells. The score adds only a held drone beneath it | Free, unmeasured |
| Feast day or harvest | In-world | Dance music in the square from more players than usual, and people singing along | Fast, about 120–135 BPM, 6/8 and 4/4 |
| A town after an attack | In-world or silence | A single singer's lament, or no music at all. The score stays silent | Free, very slow |
| A town at night | Ambient or silence | A lone instrument from an open window, a drone, or nothing | Slow, about 50–65 BPM |
| Farm belt hamlet | Ambient | The region's tradition at its most pastoral: a whistle or harp air | About 70–90 BPM, 3/4 or 6/8 |
| Frontier holdout or outlaw town | In-world, with ambient between | A band made of whoever lives there, in a mixed and darker mood, as the hub describes | About 80–110 BPM |
| A player's own base or settlement | Ambient or silence | The tradition of the region the base stands in, sparse. A home is quiet | Slow, about 60–80 BPM |

## The Road and the Wild

Out in the world the score is silent most of the time. It plays at moments that deserve it: first light, dusk, the crest of a ridge, the first sight of a place. Each biome then shapes the register, as [Regional Identity and Emotional Contrast](../Audio-direction.md#regional-identity-and-emotional-contrast) and the biome files describe.

| Situation | Register | What plays | Tempo and metre |
|---|---|---|---|
| Ordinary exploration | Silence, with ambient passages | Short ambient passages in the local tradition, separated by long stretches of silence. A passage lasts a minute or two and never fills an hour | Slow, about 60–80 BPM |
| Dawn and dusk | Ambient | A short piece that greets or sees off the light, the most beautiful music on the road | Slow, about 55–70 BPM |
| First sight of a landmark or new region | Ambient | A single phrase, often a few bars of the main theme on one instrument. Never a fanfare | Free |
| [Crossing into the frontier](../New-player-experience.md#crossing-into-the-frontier) for the first time | Ambient | The heartland tradition gives way to the frontier sound: the warm air fades and the hurdy-gurdy drone and a raw voice take its place. The moment is heard once and remembered | About 60–70 BPM |
| Night in the wild | Silence, or a drone | Nearly nothing. The night belongs to sounds the player must listen to | Free |
| Storm, heavy rain, blizzard | Silence | The weather is the music. The score yields entirely to it | — |
| Fog | Ambient | A sparse, uncertain line that drifts in and out of hearing | Free |
| Winter | Ambient, thinner | Fewer instruments, lower and colder; long silences | Slow, about 50–65 BPM |
| Summer | Ambient, fuller | More instruments together and a warmer melody | About 70–90 BPM |
| Horror regions such as the [Swamp](../Biomes/Swamp.md) and [Deep Caverns](../Biomes/Deep-caverns.md) | Ambient, dissonant | Near-silence broken by sounds that feel wrong: scraped strings, detuned harp, a breath of a voice. No melody | Free |
| [Floating Islands](../Biomes/Floating-islands.md) | Ambient | Wonder: high strings, harp, wordless voices, and air between the notes | Slow, about 55–70 BPM |
| [Coast](../Biomes/Coast.md) and open sea | Ambient or band | The rolling 6/8 of the sea, shanty-like near harbours | 6/8, about 60–80 BPM (felt in two) |

## Travel

Long journeys keep a steady pulse that rises and falls with the speed of travel, and the pieces of one journey belong to one family, so a ride of an hour sounds like one long performance. [Travel and Mounts](../Travel-and-mounts.md) sets out the modes this covers.

| Situation | Register | What plays | Tempo and metre |
|---|---|---|---|
| A long road on foot | Silence, with ambient passages | The same passages as exploration, with a walking pulse | About 70–90 BPM |
| Riding a mount | Ambient or band | A travelling tune in the local tradition, its pulse matched to a steady gait | About 90–110 BPM, often 6/8 |
| [Sailing](../Travel-and-mounts.md#sailing-and-the-sea) | Band | A sea tune in 6/8 that swells with the wind and drops back in a calm | 6/8, about 60–80 BPM (felt in two) |
| Ship in danger | Band in full cry | The swashbuckling register: low strings and horns driving in 6/8 | 6/8, about 70–90 BPM (felt in two) |
| [Flight](../Flight.md) | Ambient | Open and high: the main theme on whistle and high strings, with wide spaces between the notes. It falls away in a dive, leaving the rush of the wind | Slow, about 60–75 BPM |
| Portal travel between great cities | Silence | A held tone across the passage, nothing more | — |

## Tension and Stealth

Tension music begins only when the player has noticed a threat that has not yet attacked: a bear seen through the trees, voices heard on the road ahead, a shape on the skyline. Tracks, a broken twig, or an absence of birds are clues the player must read for themselves, and the score does not point them out.

| Situation | Register | What plays | Tempo and metre |
|---|---|---|---|
| A noticed threat, not yet fighting | Ambient | A drone with a frame-drum heartbeat underneath it, rising slowly while the threat stays close | Pulse about 60–80 BPM |
| Sneaking, hiding, holding still | Silence | The music thins to nothing so the player can listen | — |
| The threat leaves | Ambient | The drone resolves and fades | — |

## Combat

The size of a fight decides its register. Every skirmish is scored by the band, and only the moments listed in [Audio Direction](../Audio-direction.md#music-a-folk-score-that-grows-with-the-stakes) bring in the orchestra. A long fight draws a sequence of pieces from its family, each fight in a different order. A fight ends on a closing phrase, never a cut, and there is no victory fanfare. What follows a won fight is breath and the wind.

| Situation | Register | What plays | Tempo and metre |
|---|---|---|---|
| Skirmish with creatures or bandits | Band in full cry | The local tradition at fighting pace, raw and close | About 130–150 BPM |
| A fight between a few players | Band in full cry | The same as a skirmish. It begins only when the fight is noticed, so an ambusher is never announced by the score | About 130–150 BPM |
| Large warband battle, guild war, siege, or [raid](../Raids.md) | Set-piece | The orchestra beneath the band, driven by racing string ostinatos, a wall of horns and trombones, a drum ensemble, and a huge choir singing long, swelling lines, all acoustic. It starts at full force from the first beat and surges in waves, with the main theme in the horns, and a high soloist arrives only at the last peak | About 130–145 BPM |
| Elder beast | Set-piece | The set-piece register without a melody of its own. The beast's voice is its announcement, and the music answers it | About 110–140 BPM |
| Defending a player's own base against a raiding party | Band in full cry | The band of the base's region, at its hardest. An assault large enough to be a siege takes the set-piece register above | About 130–150 BPM |
| End of a fight | Ambient, then silence | The last phrase resolves, and then nothing | — |

## Death and Return

Death is scored as loss, never as failure. The music does not mock or punish. It stops, the way the character did. [Death and Loss](../Death-and-loss.md) sets out what follows.

| Situation | Register | What plays | Tempo and metre |
|---|---|---|---|
| The moment of death | Silence | The music in progress breaks off, and a single held note fades | — |
| Waking at the bound city or bed | Ambient | A quiet solo instrument in the tradition of the place: the theme played slowly, as if remembered | Very slow, about 50–60 BPM |
| The run back to the corpse | Ambient | The tension drone, since the corpse may already have company | Pulse about 70–90 BPM |
| Returning to a base raided while the owner was away | Silence, then ambient | Silence at the first sight of the broken walls, and a short lament on a solo instrument afterwards | Free, very slow |

## Work and Bonds

Ordinary work is not scored. Crafting, building, gathering, and gaining a skill level play no music and no stinger, because the game leaves the satisfaction of progress to the player. A small set of personal moments gets a phrase of its own.

| Situation | Register | What plays | Tempo and metre |
|---|---|---|---|
| Crafting, building, gathering | Silence or the local ambient | Whatever the place was already playing, unchanged | — |
| Forming a bond with a creature, as in [Taming and Control](../Taming-and-control.md) | Ambient | A short warm phrase on a solo instrument, a few bars of the main theme | Free |
| A quest's end that changes a place | Ambient | A few bars of the local tradition, never a fanfare | Free |

## Dungeons

The music of the outside world stops at a [dungeon's](../Structures/Dungeons.md) threshold, as the binding magic of the dungeon starts there. Inside, the dungeon has its own register, and the local folk band never enters.

| Situation | Register | What plays | Tempo and metre |
|---|---|---|---|
| Crossing the threshold inward | Silence | The outside music cuts off at the door. This and death are the only hard cuts in the score | — |
| Inside the dungeon | Ambient, dissonant | Low choir without words, slow bells, and the dripping of the dead. No melody | Free |
| Fighting inside | Band in full cry, stripped | Drums and low strings only, close and dry | About 120–140 BPM |
| The final guardian | Set-piece | The orchestra and choir without the band, the darkest version of the main theme | About 100–130 BPM |
| Coming back out | Ambient | The outside tradition returns softly, like daylight | Slow |

## Continue Reading

See also: [Audio Direction](../Audio-direction.md), the hub this file serves, for the registers, the traditions, and the flow between pieces. Continue with [NPC Minds](../NPC-minds.md) for the town moods that shape settlement music, and [Weather, Time, and Seasons](../Weather-time-and-seasons.md) for the cycles the wild score follows.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
