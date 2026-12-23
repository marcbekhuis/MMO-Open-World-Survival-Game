# Prototype Findings

This is a working file, not part of the design proper. It collects what the companion Unreal Engine 5.9 prototype, `MmoSurvivalGame`, has learned by building the design: places where an idea did not survive play, needed a number the documents do not give, or turned out to work better another way. The prototype reads this document as canon and never edits the design files on its own; instead, every session in it records its findings here, and the findings move into the design documents and their `(Technical)` companions once the user accepts them. See [AGENTS.md](AGENTS.md) for how this file fits the wider workflow, and [Design-backlog.md](Design-backlog.md) for questions the design itself still has to answer.

## How entries work

Each finding sits under the system it concerns, newest last. An entry names what the prototype tried, what play or testing showed, and the change it proposes, with links to the documents that change would touch. The date is the day the prototype established the finding, and the code path points at the prototype module where it can be seen. An entry stays here until its change has been written into the design or the user has rejected it; then it is removed, so this file holds only what is still waiting for a decision.

Modelling and content-creation sessions, including future ChatGPT and Codex sessions, may also add feedback here when the source design lacks information needed to produce the intended result, or when existing context is difficult to find. Name the missing or overlooked context, the assumption made, its observed consequence, and the document or link that would address it. Distinguish a missing design decision from an implementation mistake or a failure to read existing guidance. Such feedback remains a proposal until accepted; it does not authorise changes to the design documents themselves.

## Decided on 23 December 2026

Every finding recorded up to this day has been decided and written into the design documents, those of November included, except cinematic flying, which waits in the [Design Backlog](Design-backlog.md). Where the user decided otherwise than the finding proposed, or went further, the prototype has to follow:

- **Wood, stone, and ore.** A blow gives nothing into the inventory. A felled tree lies as one large log that a strong animal drags or that is cut into sections carried in two hands, and a section is chopped again into pieces for the pack. Stone and ore break off in chunks. This replaces the empty trunk that fades after a minute ([Gathering](Gathering.md#timber-stone-and-ore)).
- **Renewal.** The prototype's times stay for private worlds. Official servers are slower ([Server Settings](Server-settings.md#resource-renewal)).
- **Private worlds.** Playing alone and hosting from the menu belong to the finished game, under the subscription ([Server Settings](Server-settings.md#private-worlds)).
- **Dragons.** The Royal Dragon is 19 metres long with a tail reach of 12, and keeps its range of about 4 kilometres. Two weeks raise a dragon to its first rider, and four a Highland Dragon to full size.
- **Aerobatics.** Every winged flyer has the full list, each species with programmes of its own, and a rider can ask for them ([Flight](Flight.md#aerobatics)).
- **Wing strain.** At its limit it becomes a wound in the wing, and a sharp pull-out costs energy at every speed ([Flight (Technical)](<Flight (Technical).md#52-the-dive-to-glide-curve>)). The same section computes the height of a pull-out from the speed the curve will reach.
- **Aim.** Every strike follows the view up and down ([Melee Combat](Melee-combat.md)).
- **Hits at a distance.** The rewind stays at 250 milliseconds, and 150 milliseconds is the edge of fair melee.
- **Wolves.** The wolf carries no rider, and only a pack that is awake howls ([Wolf](Creatures/Wolf.md)).
- **Names.** A name shows within about 10 metres in plain sight, never through foliage, on someone crouched in cover, or on a covered face; party and guild members show from further away ([UI and HUD](UI-and-HUD.md)).
- **The mount's help.** A player setting turns it down, with full as the default ([Player Settings](Player-settings.md)).
- **Resting birds.** A flock settles within about half a minute of the danger leaving, and a camp keeps it away ([Birds](Creatures/Birds.md)).
- **Floating Islands.** They hang between about 500 metres and 3 kilometres up, with thin air from 3 500 ([Floating Islands](Biomes/Floating-islands.md)).
- **Large interface scale.** A full screen that no longer fits switches from columns to pages instead of stopping its growth ([Player Settings](Player-settings.md#accessibility-options)).
- **Landing the wing-rig.** Above about 20 metres a second along the ground the excess counts as a fall, however gently it sinks ([Flight (Technical)](<Flight (Technical).md#9-the-wing-rig>)).
- **Rest in private worlds.** A full bar of fatigue returns in 30 minutes, or 15 in a bed ([Server Settings](Server-settings.md#world-rhythm)).
- **Guests.** Every guest has a proven account in the finished game, so a character that ends when its player leaves exists only for testing.
- **Order of building.** Putting out fire comes before burning buildings in any version people are to live in.
- **Still open from November.** A knocked-down character readies nothing, so the torch is no way out of a mauling, and the character in the inventory screen stands in a neutral studio light instead of the sky's.

This list can go once the prototype's plans carry these points. New findings go below it, under a heading for the system they concern.

## Continue Reading

See [AGENTS.md](AGENTS.md) for the working conventions, [Design-backlog.md](Design-backlog.md) for the design's own open questions, and [README.md](README.md) for the project index.
