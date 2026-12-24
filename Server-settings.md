# Server Settings

This file sets the operational design targets for the persistent server cluster, in step with the conceptual model in [Server Architecture](Server-architecture.md) and the Unreal implementation notes in [Server Architecture (Technical)](<Server-architecture (Technical).md>).

## Operating Goals

The server configuration puts world continuity, predictable simulation, and recoverability first. Players cross region boundaries without noticing the handoff behind them, and the world keeps every important change even when a simulation node fails.

## Settings To Track

The operations model tracks concurrency per world, per hotspot, and per 1 km × 1 km simulation region and each of its split pieces, together with the simulation cadence for gameplay ticks, AI updates, physics budgets, and the throttling of low-priority entities. Every Cluster Unit Server has explicit CPU, memory, bandwidth, entity-count, and replication budgets. The ceiling on the pieces one base may hold protects those budgets, and with it goes the weight of a fitting, which counts as a third of a piece by default ([Building System](Building-system.md#upkeep-exclusion-and-decay)).

Persistence settings state how often positions and other replayable state are written to durable storage; everything that moves value is written at once, as [Server Architecture](Server-architecture.md#72-value-never-splits) requires, so it has no interval to set. Recovery settings cover backup retention, failure-detection thresholds, standby capacity, and recovery qualification. Each world has a population cap, and a full world is answered by opening another, as [Server Architecture](Server-architecture.md#9-scale-and-running-cost) describes. During early access a world also carries its wipes: whether and when a wipe happens is a setting of the world, and what a wipe resets is fixed, everything, the world and every character with its levels and skills. The wipes end on a declared day, after which the official worlds are persistent and nothing is lost. A periodic wipe is also an overridable setting of any world, off by default, that a community server may turn on; official persistent servers never wipe, and they keep levels, stats and skills uncapped, as [Launch Scope](Launch-scope.md#a-staged-release) sets out.

## Hotspot Workloads and Degradation

Player counts alone do not describe a hotspot. Capacity is measured against representative workloads, each with its building pieces, affected targets, effect fan-out, AI, physics relationships, persistence throughput, and stacked vertical spaces alongside its players:

- a great-city market at its busiest hour, with traders, guards, residents, and auctions;
- a siege under [Raids and Conquest](Raids.md) against a base near its piece ceiling, with siege engines, fire, and a collapse cascade;
- a naval boss fight, with ships, a [Kraken](Creatures/Kraken.md) gripping one of them, and riders overhead;
- a mobile settlement on a [Flying Leviathan](Creatures/Flying-leviathan.md) crossing a busy border with its occupants and cargo;
- a battle fought at once on the ground and in the air above a cavern system with its own ecosystem;
- a world-boss fight with the boss's long-range presence across about a hundred regions.

Until load tests produce real numbers, these workloads are budgeted in ranges and design intent rather than guarantees. They set the thresholds of the cluster's response to a crowd, which runs in a fixed order. A seam fight that fits on one server is brought onto one server. A region one server cannot hold is split into quarters or height bands while servers are free and the split pays for its seams. Only then does the region degrade through three profiles. A normal region runs full simulation. A stressed region sheds cosmetic effects and ambient life, then the update rate of low-priority AI, then the replication rate of distant entities. An emergency region that is alone on its server, migrated there by the Master when a server is free, slows its clock by time dilation, to a floor of a quarter of normal speed by default, and at that floor holds new arrivals at its edge. Time dilation works on a whole server process, so a region that shares its server, and every region of a single-server map, has none: its emergency profile goes straight from shedding to holding new arrivals at the edge. City-guard protection, attack warnings, hostiles within weapon range, and persistence are never shed in any profile. The mechanism is set out in [Server Architecture](Server-architecture.md#63-hotspots-and-graceful-degradation).

## Official and Community Servers

The persistent shared world, which is the game, runs on official servers and on community servers hosted by others, with [private worlds](#private-worlds) as a smaller way to play beside them. A community server can tune the game to how its players want to play. That makes one rule binding on the whole design: every number that balances the game is a default, not a constant. Rates, curves, multipliers, durations, and costs live in data that the game ships with, and a server's settings can override any of them by name when it starts, without changing the game itself. Official servers lock their settings to the defaults and cannot be changed by anyone but the studio; a community server might double experience, halve hunger, lengthen the night, or make heavy weapons easier to wield, and every system reads the overridden value in the same way.

Two practices keep that safe. First, nothing a character or a world saves stores a derived number. A character's record holds what was earned and chosen, such as experience, stat points spent per stat, and skill practice, as [Player Progression](Player.md#how-growth-is-recorded) sets out, and items, creatures, and structures are recorded the same way, so a change of settings applies to everything already in the world the next time it loads. Second, the settings are grouped and named the way a host thinks about them rather than the way the code is organised, with the most commonly changed values, such as the rates of experience, gathering, taming, hunger, thirst, and day and night, gathered together and documented for hosts, and everything finer still reachable by name for hosts who want it.

The design documents follow the same rule. Wherever they give a number, a speed in metres a second, a step cost, a duration, a rate, it is the official default and the starting point for tuning, not a fixed law of the game.

A community host runs the same cluster software as the official servers, not a cut-down version of it. The [Master Server and Cluster Unit Servers](Server-architecture.md#3-cluster-unit-servers--region-simulation) are the same pieces, and a [Cluster Unit Server](Glossary.md) may own one region or many, so a single one can own every region and simulate the whole seamless world on its own, which is all a small private community needs. Adding more Cluster Unit Servers never changes what the world is; it only raises how many players the world can hold at once. Players need the same single subscription to join a community server as an official one, as [Monetization and Platforms](Monetization.md#a-single-subscription) sets out. The game cannot be started without signing in to a game account that holds an active subscription, and that check is made by the studio's account service when the game launches, before any server is chosen. It therefore holds on official servers, community servers and private worlds alike, a community host never sees or handles a player's credentials, and a host has no setting that admits a player without a subscription. A character belongs to the world it was made in: characters never move between worlds, whether official, community or private, so a tuned server's rates cannot leak into the official economy.

## Private Worlds

A player may also start a world alone, or host one from inside the running game for others to join, under the same single subscription. The host's own computer runs it, with no Master Server behind it, and it exists only while its host is in it. When the host leaves, everyone leaves, and every character is kept with the world as it stood. When the host opens it again, a guest who has not returned lies asleep where they were, under the same rules as anyone who logged out there. The world's clock stands still while it is closed, so nothing decays, heals, regrows or rests until it is opened again. Only a world played alone can be paused. Private worlds arrive with early access, and an old one is not promised to open after a large update, as [Launch Scope](Launch-scope.md#a-staged-release) sets out.

While a private world is open every ordinary rule holds, including the [sleeping body](Death-and-loss.md#logging-out) a guest leaves behind on leaving. It holds eight players by default, and the host's memory rather than their frame rate sets that limit, because land that has been visited stays loaded. The host's computer decides every hit. Host and guest therefore do not have quite the same time to answer a blow, a small imbalance the design accepts, as [Melee Combat (Technical)](<Melee-combat (Technical).md#6-hit-detection>) sets out.

Every player has signed in to a studio account, so a host knows each guest by a proven account. A character has an identity of its own, to which bonds and claims refer, and the account only opens it; it never leaves the world it was made in. The host may override settings as a community host does, and a private world starts with shorter times for [resource renewal](#resource-renewal) and for [fatigue](#world-rhythm), since it makes no progress while closed.

## Resource Renewal

How long the world takes to give back what was gathered from it is a server setting, counted on the world's clock. What returns, and where, is set out in [Gathering](Gathering.md).

| Resource | Official servers | Private worlds |
|---|---|---|
| Plants | 2 hours | 30 minutes |
| Trees | 8 hours | 2 hours |
| Stone | 8 hours | 2 hours |
| Ore | 12 hours | 3 hours |

A community host chooses their own times and starts from the official figures.

## Player Setting Ranges

Every player setting of [Player Settings](Player-settings.md) has a range that the server enforces: the field of view, the floors under fog, darkness, foliage and shadow, the brightness anchor, and the ceiling of each audio layer. A community server may move a range, and a client can never leave the range its server sets.

## World Rhythm

Some of the world's pacing is a server setting rather than a fixed rule, so that each world can suit its community and the design can be rebalanced without rewriting it. The lengths of day and of night are set separately, with eighty minutes of daylight and forty of night as the default under [Weather, Time, and Seasons](Weather-time-and-seasons.md). The session fatigue of [Survival](Survival.md#fatigue-and-rest) is set by how long a full bar lasts in play, eight hours by default, how long it takes to refill when the player logs out anywhere and in a bed, and how long play past empty runs before the body begins to tire. A full bar refills in two hours anywhere and one in a bed by default, and in [private worlds](#private-worlds) in 30 minutes anywhere and 15 in a bed, for a character resting in play as much as for a guest who is away.

## Creature and Flight Settings

The guides for creatures and flight name several values that a server may override, and they are listed here so a host can find them. Each is a default in the species or world data that the game ships with.

- The thin-air altitude of [Flight](Flight.md) is one world-level height, set by default above the highest terrain and the highest floating island, with no threshold of its own for any region. A server may move it, as the [Flight (Technical)](<Flight (Technical).md#81-one-stat-two-media>) guide describes.
- The gestation of live-bearing species, the incubation of egg-laying ones, and the weaning of young animals are lengths in real days set per species, and a server may scale them together or one by one, as [Taming and Control](Taming-and-control.md#parental-bonding) and its [technical guide](<Taming-and-control (Technical).md>) describe. How long the young take to grow large enough to ride, and to full size, is set per species as well, in the creature's own file, such as the [Royal Dragon](Creatures/Royal-dragon.md) or the [Highland Dragon](Creatures/Highland-dragon.md). For the [Titan Turtle](Creatures/Titan-turtle.md#hunting-and-taming) it is the time until its shell can carry a small building.
- The offline floor of a bond is the level a trust or parental bond cannot fall below while its owner is away, as [Bonds While Away](Taming-and-control.md#bonds-while-away) describes. It is set per kind of bond, always above the point at which a bond breaks, and a server may move it, though never below that point.

## Handoff and Availability Budgets

Each movement class and coordinated transfer group has a preparation distance, separate forward and reverse ownership thresholds, a supported overlap extent, and an approaching-warning distance. The margin beyond the transfer threshold covers transfer completion or safe movement restriction before the simulation limit. Ownership does not expire merely because an entity remains idle in the overlap. Memory, AI, physics, persistence, and network budgets include residents retained by neighbouring-region owners.

Availability settings govern destination readiness, recovery qualification, transfer admission rate, and spare source capacity during an outage. The warning distance accounts for approach speed and group bounds across ground, water, and aerial movement. Validation measures warning lead time and movement corrections alongside transfer latency; the mist at the edge of an unavailable region must correspond to the actual enforced limit, and the arc that turns a body back out of it must never bring it to a stop or reverse it sharply. These settings implement [Server Architecture](Server-architecture.md#5-seamless-player--ai-handoff).

## Continue Reading

Continue with [Server Architecture](Server-architecture.md), [Server Architecture (Technical)](<Server-architecture (Technical).md>), and [Dynamic Culling & Render Distance](Dynamic-culling-and-render-distance.md).

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
