# Player Settings

Player settings serve two ends at once: comfort over long sessions, and a presentation each player can tune to their screen, their ears and their hands. Because the game includes long travel, combat, building, screenshots, social spaces, and large-scale events, a player saves several named profiles and switches between them quickly. The game's first-person view is fixed, so the camera options a player tunes are field of view within a set range, view-bob, and similar comfort settings rather than a switch to third person; the perspective itself is covered in [UI and HUD](UI-and-HUD.md).

## Settings Fairness

Every setting has a range, and the server enforces it. A community server may move a range, since every number in the game is a default, but a client can never leave the range its server sets, whatever its profile says. A setting changes how a player perceives and operates the game and never what the game is, so five rules hold in every world, official, community, or private.

No setting or profile lowers fog, darkness, foliage or shadow below a floor that every client renders. A combat profile may thin the clutter of the interface and may lower the cost of effects that carry no information, such as dust, leaves in the wind and decorative particles, but a player on the lowest graphics tier still sees the fog as thick, the night as dark, the cover as dense and the shadows as deep as everyone else. Ankle-high grass hides nobody and may thin on the low tiers, but tall grass, bushes, trees and the shadows they cast may not. The floor exists because [Art Direction](Art-direction.md) sinks whole regions into heavy fog and deep shadow and [Weather, Time, and Seasons](Weather-time-and-seasons.md) lets rain and fog cut visibility. Field of view has a fixed range, 70 to 100 degrees horizontally with 90 as the default, so no player sees around a corner that another cannot. Brightness is anchored to a calibration screen shown at first start and on request, which sets the darkest shade a player can see and the brightest the screen shows; gamma and brightness controls move the whole image between 90 and 110 per cent of that anchor. Raising gamma brightens the darkest shades more than the rest, and the small advantage this leaves is accepted; a server may lower the upper end. Audio layers can be lowered but never raised above their default, so a player may quieten the music and the ambience to hear the creature cues through them, but nobody can amplify a footstep beyond the level the game mixes it. Finally, a setting never touches targeting, the visibility of hidden enemies or anything the server treats as authoritative.

These ranges are starting values.

## Setting Profiles

A profile stores a complete set of the options below under a name. A new character begins with three: a default for exploration and settlement life, a combat profile that clears the interface down to the elements a fight needs, and a cinematic profile that raises graphics quality, widens ambience and hides the interface for screenshots. A player may rename these, change them, or add their own, and switching is one key press from any screen. A profile inherits the fairness rules above whole: the combat profile has no floors the default lacks, and the cinematic profile ends on damage, as [UI and HUD](UI-and-HUD.md#customization-and-profiles) sets out. The heads-up display and interface these profiles adjust are described in [UI and HUD](UI-and-HUD.md).

## Audio Layers

The mix is divided into layers, each with its own volume that runs from silence to its default and no higher: master, music, ambience, weather, movement, creature cues, combat impacts, voice chat, interface sounds, crafting, settlement ambience, and warning signals. The movement layer carries the steps, landings and breathing of players and creatures, which are [information](Movement.md#noise) as much as any call. The warning signals layer carries the sounds the game relies on a player hearing, the howl of a [wolf](Creatures/Wolf.md) and the groan of a [Highland Dragon](Creatures/Highland-dragon.md) among them. Neither of these two layers can be silenced below a faint floor, so no profile hides an approach or a danger cue entirely. The wider sound design these layers expose, from the adaptive score to combat and creature audio, is set out in [Audio Direction](Audio-direction.md).

## Content and Comfort

Because the game's default presentation is deliberately intense, described in full under [Content and Tone](Content-and-tone.md), players decide how much of it reaches their own screen. A gore intensity control scales blood, dismemberment, and corpse effects from the full presentation down to a restrained minimum, and an optional nudity toggle stays off by default and affects only the local player's view. These remain presentation choices rather than gameplay ones: they cannot touch fairness, the readability of danger, or anything the server treats as authoritative, so dialling gore down never conceals a threat that another player can still see.

The motion comfort options change how movement looks and never how it plays: view-bob from none to full, horizon stabilisation, reduced camera roll, a darkened picture in place of the tumbling view of a [combat roll](Melee-combat.md#getting-out-of-the-way) and the swimming view of dizziness, which hides as much as they do, how far the view widens with speed, and softened camera motion in fast travel such as the gallop and [flight](Flight.md#flying-in-first-person). They cover a mount's aerobatic rolls and loops too, with a held horizon and a scale for how much of the roll the view takes.

## Your Name in the World

The world remembers great deeds in songs, stones, and town chronicles, as [A World That Answers](Living-world.md#what-the-world-remembers) describes. One setting, held for the character and not in a profile, decides whether those carry the player's name. It is on by default. Switched off, the character is a stranger in every song and record, including those already made.

## Accessibility Options

The options below are the whole list that [Accessibility](Accessibility.md) promises, and they live here and nowhere else. Each is a profile setting with a range the server enforces.

| Option | Range | Default |
|---|---|---|
| Interface scale | 80 % to 200 % of the standard size | 100 % |
| Text size | 80 % to 200 % | 100 % |
| Colourblind mode | off, protanopia, deuteranopia, tritanopia; every cue also carries a shape | off |
| Flash and harsh-effect reduction | off, reduced, minimal | off |
| Subtitles | off, speech, speech and key sounds; with speaker name and a direction arrow | speech |
| Sound mirrors | off, on; coarse direction only (below) | off |
| Haptic mirrors | off, on, on supported devices | off |
| Aim dot | off, on; follows the aim's sway and does not steady it | off |
| Input remapping | every action, on keyboard, mouse and gamepad | standard layout |
| Hold or toggle | per action: hold, or press to start and press to stop | hold |
| Simultaneous-input aids | off, on; a chord can be pressed in sequence | off |
| Mount help | minimal to full: how much a mount acts on [what it reads in its rider](Creature-riding.md#a-mind-under-the-saddle), and how often it takes small liberties of its own; its refusals and self-preservation are unaffected | full |

A screen with much on it, such as the inventory or the settings, switches from columns to pages when it no longer fits at the chosen size, so the whole range of interface and text scale works on every screen.

The sound mirrors turn the cues that the world makes in sound into marks at the edge of the screen: a creature's tell, a footstep, a weather warning. A mirror gives only a coarse direction, one of eight sectors around the player, and it has the same range and the same occlusion as the sound it mirrors, so a wall that muffles a footstep also dims its mark and a distant cry gives no mark at all. It shows no distance and no exact bearing, and it never shows what a hearing player could not have heard. The haptic mirror gives the same information through a device's vibration.

The input aids change the input and never the window the server judges. Toggling in place of holding, and pressing a chord in sequence instead of together, change what the player has to do with their hands to produce the same input the server would have received from a held key. A parry, a dodge or a guard is judged against the same timing for every player, whatever aid produced the press.

## Continue Reading

Continue with [Accessibility](Accessibility.md) for the commitment behind the options, [UI and HUD](UI-and-HUD.md) for the interface they adjust, [Player Progression](Player.md), [Content and Tone](Content-and-tone.md), and [Dynamic Culling & Render Distance](Dynamic-culling-and-render-distance.md).

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
