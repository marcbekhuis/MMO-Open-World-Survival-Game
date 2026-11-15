# GDD Review — 2026-11-11

This review replaces the stakeholder-panel report of 10 July 2026, which stays in the git history. It was made in two passes: one reader went through the core system documents as a whole, and seven area reviewers then each read one part of the repository in full. It holds 48 open findings: 4 from the whole-document read and 44 from the area reviews. Together they are 3 high, 27 medium and 18 low. Findings settled in the design sessions of 11 and 15 November 2026 have been removed and are listed at the end. No inline `REVIEW` comments were placed for this review.

Each area finding carries a status. **Confirmed** means the quoted text was checked in the file after the reviewer reported it. **Reported** means the finding is a reviewer's claim that has not been re-checked, including any arithmetic it contains; treat it as a lead, not a fact.

## Executive summary

The document is a coherent vision whose systems reinforce one another: full loot, wear and upkeep feed crafting and the economy, and risk growing with distance from safety shows up consistently in the world, in conflict, in survival and in quests. The gaps the July panel agreed on have been closed by [Launch Scope](Launch-scope.md), the offline-raid rule with outskirts plots, the stance on real-money trading, the cost model and the content rhythm. What remains falls into four groups. The launch biomes and creatures are thinner than the standard the Wolf sets. A few economy rules invite collusion. The combat foundation still lacks measured numbers and a cross-server design. And the technical guides have drifted from their specifications in places, most seriously around the single-server fallback the launch depends on.

## Cross-cutting findings

These are the themes that more than one read arrived at independently and that are still open. The codes point to the entries below.

1. **The first release still promises more than its lists support.** Launch biomes and launch creatures lack the measurable detail the Wolf file sets as the standard (BS11, CR8).
2. **The single-server map has no crash and capacity plan.** Its cap and its lack of time dilation are now stated, but crash recovery for a whole world is unaddressed (SV8) and the per-player bandwidth budget the cost model cites does not exist (SV1).
3. **The combat foundation is not yet connected across servers and lacks measured numbers.** The melee and wounds guides assume one server (MV2), wound thresholds and armour stop energies are missing (MV9, MV16), and the latency risk of directional melee is unproven (W6).
4. **Specifications and technical guides have drifted.** The server guide shows neighbour entities by two mechanisms with no stated division (SV4), ground entities and forward bias differ between prose and sketch (SV9), inventory and quest commits are unclear (SV10), several wound effects have no hook (MV11), and the dive, carriage and growth-stage rules do not fit the saddle and data model (TF7, TF8, TF9, TF11).
5. **Several files are still in the older tentative voice.** The three settlement files (BS12), the [Creatures](Creatures.md) hub (CR17), and the pillars in the [README](README.md).
6. **The art direction covers creatures and building materials only.** There is no brief for the first-person hands and held items, and light and colour are given for four woodlands only (AR12, AR13).

## Whole-document findings

These come from one reader going through the core system documents: scope, monetisation, economy, conflict, death, raids, guilds, progression, survival, magic, building, inventory, the server specification, and the new player experience.

**W6. Directional physics melee is the riskiest feel bet** (High)
- Files: [Melee-combat.md](Melee-combat.md), [Server-architecture.md](Server-architecture.md)
- Problem: strikes steered in mid-swing are among the most latency-sensitive combat designs, and here they run through cross-server hit claims and time dilation. The prototype has measured 150 milliseconds of lag for inventory only.
- Suggest: make melee between twenty or more combatants at 150 milliseconds the first proof the vertical slice has to pass.

**W7. Economy rules that invite collusion** (Medium)
- Files: [Economy.md](Economy.md), [Player.md](Player.md), [Quests.md](Quests.md)
- Problem: a merchant who insures another trader's load can be defrauded by a staged robbery; experience paid on realised margin can be farmed by two accounts trading at inflated prices; and the coin paid by endlessly refreshing contracts is missing from the account of where coin enters the world.
- Suggest: pay margin experience only against regional base prices, bound insurance payouts by recorded losses to third parties, and add quest coin to the faucet accounting.

**W11. The technical guides run ahead of the prototype** (Low)
- Files: the eight `(Technical)` companions
- Problem: together they are longer than the designs they implement and are pinned to one engine version, while the prototype has only begun to produce measured findings. Every specification change now costs a second edit.
- Suggest: let prototype findings drive the technical guides, and mark unmeasured sketches as such.

**W13. AGENTS.md is over its own size limit** (Low)
- Files: [AGENTS.md](AGENTS.md)
- Problem: the file asks to stay under 32 KiB and is about 33,7 KiB.
- Suggest: move the longest convention paragraphs into the skill references and keep a summary.

## Findings by area

Codes: CR creatures, BS biomes, spells, races and settlements, AR art, audio, interface and settings, SV server architecture, BD building and settlement generation, MV movement, melee and wounds, TF taming, riding and flight.

### Creatures

**CR8. Launch creatures miss the Wolf's measurable detail** (Medium, reported)
- File: [Creatures/Ancient-deer.md](Creatures/Ancient-deer.md), Large-buffalo.md, Minotaur.md, Mermaid.md, Green-goblin.md, Red-goblin.md, Swamp-spider.md, Skeleton-Knight.md
- Quote: "fast enough that no hunter on foot keeps pace" (Ancient-deer.md, "Movement")
- Problem: Wolf.md gives speeds, sprint durations, sight and hearing ranges, arcs and tell timings. Launch creatures give only adjectives ("fast", "slow, lumbering", "surprising speed"). A developer cannot tune chases or stealth against the Wolf/Red Deer baseline. Only Red-deer.md, Pixie.md and Golden-goblin.md come close.
- Conflicts with: Launch-scope.md, "Creatures at Launch" ("written to the standard the Wolf sets")
- Suggest: Give each launch creature walk and sprint speeds in metres per second, sight and hearing ranges, and one timed tell (Minotaur charge, Mermaid song range, goblin warning shout, spider pounce).

**CR11. Titan Turtle and dragon growth by years has no clock** (Low, reported)
- File: [Creatures/Titan-turtle.md](Creatures/Titan-turtle.md), opening
- Quote: "at fifty years it stands some 30 metres tall under a shell 55 metres long, at a century 50 metres tall"
- Problem: Populations-and-spawning has every creature age and die on a species span, while Highland-dragon.md says growth is "real months" with a server setting. The turtle gives no game-time scale, so a builder cannot tell when a turtle reaches a size or whether one ever dies of age.
- Conflicts with: Populations-and-spawning.md, "Age and Death"
- Suggest: State the turtle's growth in real time with the same overridable-default wording as the dragon.

**CR12. Aggressive Slime has no growth law** (Low, reported)
- File: [Creatures/Aggressive-slime.md](Creatures/Aggressive-slime.md), section "Size and Growth"
- Quote: "the food it needs rises steeply with every stage, so the largest specimens take more feed than any realistic supply delivers"
- Problem: There are no stages, sizes or feed amounts, yet it is a procedurally generated mesh that "can still overwhelm a dragon". Slime.md also promises a "siege-scale mass within days", while this file calls village-size "out of reach in practice".
- Conflicts with: Creatures/Slime.md, opening ("siege-scale mass within days")
- Suggest: Give three or four named growth stages with approximate diameters and the feed each takes, and soften or fix the "within days".

**CR17. Hub is thin and in a proposal voice** (Low, reported)
- File: [Creatures.md](Creatures.md), section "Design Role"
- Quote: "Creature design should connect behaviour, biome, and reward."
- Problem: The hub lists files with no sizes, tiers or launch status. "Should" and "whenever possible" are guidance rather than settled design. It links only one biome and mixes lowercase paralyzing-dragon.md in with the capitalised names (fine as a file name, but worth a note).
- Conflicts with: AGENTS.md, "Write solid, finished text"
- Suggest: Rewrite Design Role in the present tense, group the index by biome or family with a one-line size and role, and mark launch species.

**CR19. Colony sizes may exceed what a region server holds** (Low, reported)
- File: [Creatures/Golden-goblin.md](Creatures/Golden-goblin.md), opening and "Behaviour and Encounter"
- Quote: "a colony can number a thousand" and "Hundreds pour out of side passages and down from the ceilings"
- Problem: Not checked against Server-architecture limits. Together with Red-goblin war-hosts (100 to 200) and Swamp Spider overflows, no entity cap or dormancy rule for a colony fight is stated.
- Suggest: State that colony members beyond a cap are handled as a single swarm entity, or lower the numbers.

Strong work in this area:

- Creatures/Wolf.md: speeds, senses, tell timings and counter windows are concrete, and the first-person rule for lunges is explained.
- Creatures/Red-deer.md: its sprint and sight numbers meet the Wolf's, so the chase is fully computable.
- Creatures/Pixie.md: a hazard whose counterplay (smoke, cover, standing still, sleeping under a roof) falls straight out of the creature's biology.

### Biomes, spells, races and settlements

**BS10. Ancient Forest breaks the biome section order and has no hazards or settlement** (Medium, reported)
- File: [Biomes/Ancient-forest.md](Biomes/Ancient-forest.md), section headings
- Quote: "## Guardians" and "## Resources and Exploration"
- Problem: AGENTS.md requires Terrain and Atmosphere, Resources, Creatures, Hazards and Travel, Settlement Patterns. This file has Terrain, Guardians, Resources and Exploration. Travel hazards (treant warning escalation, pathing, canopy) and elven canopy settlement patterns are folded into prose or missing. Jungle swaps Settlement Patterns for "Signature Landmark" (no settlement at all). Floating Islands uses "Terrain and Mana Crystals" and "Access and Travel", with no Hazards or Settlement section even though it pitches aerial bases.
- Conflicts with: AGENTS.md, "Consistent file structure"
- Suggest: Restructure the three files to the standard order and add short Hazards and Settlement sections (Jungle: stilt villages or none; Floating Islands: wind, falls, aerial claims).

**BS11. Launch biomes are too thin to build from** (Medium, reported)
- File: [Biomes/Tundra.md](Biomes/Tundra.md), "Resources" and "Creatures"; [Biomes/Swamp.md](Biomes/Swamp.md), "Creatures"; [Biomes/Mesa.md](Biomes/Mesa.md), "Creatures"
- Quote: "Cold-hardy predators range the treeline alongside the deer"
- Problem: Tundra is a launch biome whose only creature file is the Ancient Deer, plus unnamed "cold-hardy predators" and "thick-furred game". No resource has a name, no hazard has numbers or tells (thin ice, whiteout rules). Swamp names "alligators and large water snakes" and Mesa "lesser cliff predators" and Desert "large insects", none with files or behaviour. Artists and designers cannot tell what to make, and Tundra's cold hunt has no ordinary prey (Red Deer lives in Forest and Plains).
- Conflicts with: Launch-scope.md, "The World at Launch": Tundra, Swamp and Mesa ship at launch
- Suggest: Name the launch ambient creatures and the three or four signature resources per launch biome, or give each a stub creature file at the Wolf standard.

**BS12. Settlement files are still in a "should" voice and thin** (Medium, reported)
- File: [Structures/Human-settlements.md](Structures/Human-settlements.md), Elven-settlements.md, Dwarven-settlements.md
- Quote: "They should feel adaptable, practical, and socially busy"
- Problem: Opening paragraphs and most sections are proposals ("should offer quests", "should also create strong reasons"). Human Settlements has no layout, service list per tier, or defence pattern; Elven Settlements has no raid or safe-zone rule; Dwarven Settlements has no entrance defence or guard behaviour beyond the goblin paragraph (which is good). They are the hand-built launch settlements, so builders need more. (Dungeons.md is already known.)
- Conflicts with: AGENTS.md, "Write solid, finished text"
- Suggest: Rewrite as settled prose, add service tiers, guard presence and what a player may build near each.

**BS15. Seasons are not reflected in biomes, and map rules leave gaps** (Low, reported)
- File: [Weather-time-and-seasons.md](Weather-time-and-seasons.md) "Seasons"; [Skills/Artisan/Cartography.md](Skills/Artisan/Cartography.md) "Map Items and the Player Economy"
- Quote: "winter ... freezes routes that ran open in summer" / "a form that can be handed to another player"
- Problem: Only Tundra and Desert mention weather; no biome says what winter does (Swamp, Coast, Mountain Range passes). Cartography does not say whether a map item can be copied, whether it goes stale when resource nodes move (Nature Growth, depletion), or whether a looted map is usable by the killer.
- Suggest: Add a seasonal line to each launch biome; state that map items are single-copy, show node positions as of the survey date, and are lootable.

Strong work in this area:

- Magic/Spells/Earth/Fissure.md: a worked, sensory cast with readable tells, real counterplay and upgrades that change delivery rather than damage.
- Biomes/Coast.md: tide, fog, wrecks and Mermaid form one connected hazard loop with settlement patterns that follow from it.
- Structures/Dwarven-settlements.md: the golden goblin grudge is tied to a rule (bounty open to all, no race treatment).

### Art, audio, interface and settings

**AR6. Wall thickness and batter are undefined, but snapping depends on them** (Medium, reported)
- File: [Art-direction/Building-materials/Fieldstone.md](Art-direction/Building-materials/Fieldstone.md) (and Cobblestone, Clay-and-adobe, Fitted-masonry), sections "Look at Eye Level" and "Construction and Joints"
- Quote: "Walls are thick, 0,50 to 0,80 metres, with a sloping face"
- Problem: Cobblestone is 0,40 to 0,60 m, adobe "a full 0,40 metres at the least", fitted masonry is "battered, its face leaning back a few degrees", adobe and fieldstone lean or slope too. The kit has one set of snap points, and walls meet pillars "flush with either of its outer corners", sit on wall foundations "only as thick as a wall", and stack under ceilings and upper walls. A battered face over 3 m shifts the top by about 10 cm or more. No file says how thickness and batter reconcile with one snap grid.
- Conflicts with: Building-system.md "wall foundations, ground-supported like any foundation but only as thick as a wall"
- Suggest: Fix one structural wall thickness for the kit and say that batter, thickness and splay are visual-only on the outer face, or list the thickness per material and the matching foundation.

**AR8. Briefs cover only walls and roofs, not the rest of the kit** (Medium, reported)
- File: [Art-direction/Building-materials.md](Art-direction/Building-materials.md), opening paragraph
- Quote: "the bare wall piece, the frame members that dress it, and the fittings that fill its openings, each its own piece"
- Problem: Building-system.md lists foundations (square and triangular, full and half), wall foundations, pillars, half-width and half-height walls, floors, ceilings, stairs, ramps and ladders. The briefs describe a full wall, a corner and a roof; foundations, pillars, triangular and half pieces, ceilings and stairs have no dimensions or look per material (stairs appear only in Living-wood and Dressed-stone). The briefs also never name the opening types (window, large window, pair, door, double door, gate, hatch) or their left/centre/right positions.
- Conflicts with: Building-system.md "Foundations, square and triangular, in full and half widths"
- Suggest: Add a piece-list table to the hub (piece, size, which brief section describes it) and a per-material line for foundation, pillar and stairs.

**AR11. Surface standard lacks maps for translucent and glowing materials** (Medium, reported)
- File: [Art-direction/Surface-authoring.md](Art-direction/Surface-authoring.md), section "Required Maps"
- Quote: "Every surface carries a base colour map, a tangent-space normal map, and a roughness map."
- Problem: Thatch-and-hide demands hide "translucent when the sun is behind them", Living-wood needs leaves and bark shingles, Warded-stone needs a driven night glow, and Timber-and-plaster needs leaded glass. The standard names no opacity, transmission or subsurface, two-sided foliage, wind or emissive handling.
- Conflicts with: Art-direction/Building-materials/Thatch-and-hide.md "translucent when the sun is behind them"
- Suggest: Add a short section on translucent, foliage and emissive surfaces with the maps and the in-game driver for each.

**AR12. Art-direction gives biome light and colour for four woodlands only** (Medium, reported)
- File: [Art-direction.md](Art-direction.md), section "Light, Colour, and Atmosphere per Region"
- Quote: "Every biome carries its own palette, key light, atmosphere, and colour grade"
- Problem: Only Forest, Ancient Forest, Jungle and Bamboo Jungle get a signature. Plains, Swamp, Tundra, Desert, Mountains, Coast, Deep Caverns and Floating Islands get none here, and the Plains file has no art register either. Night, storm and winter looks per region, which the weather system drives, are not given.
- Suggest: Add a one-paragraph signature (palette, key light, silhouette, survival read) for each remaining biome, and a rule for night and weather per register.

**AR13. No direction for the first-person view, characters, or effects** (Medium, reported)
- File: [Art-direction.md](Art-direction.md), section "Characters and Creatures"
- Quote: "rendered to a high human fidelity, with believable skin, hair, armour, cloth, and the grime and wear of a hard life"
- Problem: The game is first person only, so the player's own hands, arms, held tools and weapons are the most-seen assets, and there is no brief for them. Nothing says how races read at a distance, how armour tiers or guild colours show, or what clothing looks like. Combat VFX (hit sparks, blood, fire, water, weather) get one clause in "Violence Made Real" with no rules for decal persistence or cost. The UI has no visual style (type, icons, frame); UI-and-HUD.md gives only "a dark translucent backdrop with outlined text".
- Suggest: Add sections for the viewmodel, race and armour silhouette, effects, and interface style, each with its own reference list.

**AR15. Launch scope promises shared models; the briefs specify separate geometry** (Medium, reported)
- File: [Art-direction/Building-materials/Fitted-masonry.md](Art-direction/Building-materials/Fitted-masonry.md), section "Construction and Joints"
- Quote: "battered, its face leaning back a few degrees from base to top"
- Problem: Launch-scope.md says "a dwarven wall and a human one differ in their trim and stone rather than in being separate models from the ground up". The fitted wall is battered with a trapezoidal reveal and polygonal coursing, so it cannot share a model or a course-based tiling texture with dressed stone. Surface-authoring.md also requires tiles that cover "a whole number of boards, courses", which the polygonal style has none of.
- Conflicts with: Launch-scope.md "differ in their trim and stone rather than in being separate models"
- Suggest: Say which materials are distinct geometry sets, and state the tiling rule for the polygonal style (trim-sheet or unique sets).

**AR22. Audio direction gives no content a sound team could start from** (Low, reported)
- File: [Audio-direction.md](Audio-direction.md), sections "Sound Design" and "Voice"
- Quote: "Each realm and culture carries its own instrumentation"
- Problem: There is no instrument family per people, no footstep and armour noise by material and weight (stealth and ambush are core in a full-loot world), no building sounds (hits per material, creaks, collapse), no voice chat or proximity rule although Player-settings lists a voice-chat layer, and no language count for "localization load".
- Conflicts with: Player-settings.md "voice chat" layer
- Suggest: Add a footstep and impact table by material, an instrument palette per people, and a voice-chat paragraph.

Strong work in this area:

- Art-direction.md: "The Four Woodlands" gives five dials per biome with a "name it from the trees alone" test; this is directly usable by an artist.
- Art-direction/Building-materials/*.md: every brief separates wall, frame members and fittings and closes with an explicit "avoids" list against other games' kits, which makes the kit buildable and the review checkable.
- Art-direction/Surface-authoring.md: the acceptance check (arm's length, neutral and in-game light, three variants side by side) is concrete and testable.

### Server architecture

**SV1. Per-player bandwidth budget is cited as a commercial limit but does not exist** (High, confirmed)
- File: [Monetization.md](Monetization.md), section "What the Subscription Must Carry" (cited by this lane)
- Quote: "the per-player bandwidth budget in [Dynamic Culling & Render Distance] is treated as a commercial limit as much as a technical one"
- Problem: Dynamic-culling-and-render-distance.md, Server-architecture.md, the technical guide and Server-settings.md contain no per-player bandwidth figure (only the boss presence budgets of about 13 KB/s and 10 KB/s). The cost model ("bandwidth one to three dollars per concurrent player") rests on a number nobody has stated. A player with a 1,5 km relevance radius and a 30 Hz player update rate in a city can see hundreds of entities. The gateway adds a second hop (server to gateway to client) plus routes to neighbour servers, and none of that traffic is costed.
- Conflicts with: Server-settings.md "Every Cluster Unit Server has explicit CPU, memory, bandwidth, entity-count, and replication budgets" (no values anywhere)
- Suggest: add a "Bandwidth per player" section to the culling doc or Server-settings.md: KB/s per player in open country, in a city and in a 200-player battle, including gateway fan-out and neighbour-route traffic. Reconcile it with the 1 to 3 dollar claim.

**SV4. Two mechanisms show neighbour entities to a player, with no stated division** (Medium, reported)
- File: [Server-architecture (Technical).md](<Server-architecture (Technical).md>), sections "6.3 Receiving Ghost Entities" and "7.3 Client Connection Continuity"
- Quote: "Ghost actors still replicate to clients in the receiving region through the ordinary replication pipeline" versus "the fork connects each client only to its primary and to the neighbour servers whose ghosts that player can see"
- Problem: if the gateway holds a route to the neighbour server, that server's real actors reach the player through the proxy, and the ghost on the primary server would show the same entity twice. The acceptance criterion forbids "duplicated actor presentation". Which route renders what, and whether ghosts replicate to gateway-connected clients at all, is undefined. Spec 4.2 says ghosts are "used only to display the entity to its own players", which suggests ghosts only, leaving neighbour routes unexplained.
- Conflicts with: Server-architecture.md section 5.2, "talks to ... the neighbouring servers whose ghosts the player can see"
- Suggest: pick one. Either ghosts serve AI and hit detection only and the neighbour route serves player display (clients never receive ghost actors), or the reverse and drop neighbour routes. Write the choice into both files.

**SV5. Hit claims rewind to the wrong time for what the attacker saw** (Medium, reported)
- File: [Server-architecture (Technical).md](<Server-architecture (Technical).md>), section "9.1 Hit Claims"
- Quote: "ClusterTime: float64, // when the hit landed on the attacker's server" and "rewinds the target to `ClusterTime`"
- Problem: the attacker aimed at a ghost that lags the target by ghost propagation, interpolation delay and client latency. Rewinding the true target to the landing time puts it ahead of the picture the shooter saw, so moving targets across a seam are systematically harder to hit than on one server. That breaks "standing on [the line] gains a player nothing". Half a second of history may also not cover 150 ms client plus ghost delay under jitter.
- Conflicts with: Server-architecture.md section 6.1, "No gameplay rule refers to the region line"
- Suggest: the claim carries the ghost snapshot time the attacker saw, with a stated maximum rewind in Server-settings.md.

**SV6. Consolidation trigger is cheap, the action expensive, no cooldown** (Medium, reported)
- File: [Server-architecture (Technical).md](<Server-architecture (Technical).md>), section "9.2 Seam Consolidation"
- Quote: "by default 20 claims in 10 seconds" ... "60 seconds without cross-region claims"
- Problem: two players trading hits across a seam (2 claims a second) force a whole-region migration with a full snapshot and gateway re-routing for everyone in both regions, which releases after 60 s and can repeat. Two accounts can force this on a city seam at will, a cheap load and griefing attack. There is no rate limit, minimum dwell or per-region migration budget, and the threshold ignores how many entities live in the regions. Spec 6.2 also says the Master "can always do" it, then "bounded by that server's capacity".
- Suggest: weight the trigger by the cost of migrating the regions, add a minimum hold time and a migration budget per region per hour, and fix the "can always do" wording in the spec.

**SV8. Crash-recovery number disagrees with itself, and whole-world crash is unaddressed** (Medium, confirmed)
- File: [Server-architecture (Technical).md](<Server-architecture (Technical).md>), section "8.3 Crash Recovery Flow"
- Quote: "heartbeat timeout (within ~5 seconds)" versus "Players experience a brief pause (< 5 seconds total in a well-tuned system)"
- Problem: detection alone takes about 5 s, before the standby fetches a snapshot, replays deltas and transactions and streams World Partition cells. "< 5 seconds total" cannot hold. In the single-server fallback the crashed process is the whole world, so the standby must restore every region and sleeping character at once; neither the time nor the standby sizing is stated.
- Conflicts with: Server-architecture.md section 7.4 "only a brief pause"
- Suggest: restate as detection time plus restore time per region, give a realistic target (tens of seconds) and size the standby for a whole fallback world.

**SV9. Code sketch contradicts prose: ground entities and forward bias** (Medium, reported)
- File: [Server-architecture (Technical).md](<Server-architecture (Technical).md>), sections "5.4" and "6.2"; [Server-architecture.md](Server-architecture.md) section "4.1"
- Quote: spec: "a fast ground entity is given a forward-elongated volume scaled to its ground speed". Code: "Velocity.GetSafeNormal() * (VisRadius * 0.5f)"
- Problem: the tech default for every entity is a symmetric speed-scaled radius, directional only for fast flyers (5.4 says so), while the spec promises elongation for ground entities. In 6.2 the bias is applied for any non-zero velocity, so a walking player's test box is shifted 0,5 R forward (750 m) and reaches only 0,5 R behind. That contradicts "a stationary or slow entity keeps a symmetric sphere". The box is also a cube of half-side R, so corners overshoot the sphere by up to 1,7 times. The forward shift is added on top of a radius already inflated by Speed x 1,5 s x ModeFactor, so look-ahead counts twice.
- Suggest: scale the bias with speed (zero below a walk threshold), use a sphere or capsule test, remove the double count, and either add the ground-entity directional filter to the tech guide or relax the spec sentence.

**SV10. Value commits versus periodic deltas: inventory and quest state unclear** (Medium, reported)
- File: [Server-architecture.md](Server-architecture.md) section "7.1 Continuous state"; [Server-architecture (Technical).md](<Server-architecture (Technical).md>) sections "8.1" and "8.4"
- Quote: spec: "The persisted data includes player inventories, stats, and affiliation". Tech: "Player: position, survival needs, stats, affiliation, quest flags"
- Problem: spec 7.1 lists inventories among delta-saved data, yet deltas may carry only replayable state. The death transaction moves rows from `victim_inventory`, so the database must hold the true inventory at the instant of death, meaning every pickup, drop, container move, ammo use and equip must commit synchronously, but 7.2 lists only trades, deaths, markets, banks, crafting, gathering and Item Box. "Quest flags" are in the replayable delta while a quest completion is a value event with rewards: a rewound flag re-run gives the reward again unless the event ID is deterministic. Experience is derived once from events (10.3) yet "stats" ride in the delta, so two writers own it.
- Suggest: list every inventory mutation class and mark it synchronous or delta; make outcome event IDs deterministic (character plus quest plus step); name a single writer for experience.

**SV11. Spec and tech disagree on boss region count and the interaction-band count** (Low, confirmed)
- File: [Server-architecture.md](Server-architecture.md) section "4.3"; [Server-architecture (Technical).md](<Server-architecture (Technical).md>) section "6.4"
- Quote: spec: "radius of roughly 5 km covers some eighty regions". Tech: "its disc touches about a hundred 1 km regions"
- Problem: "eighty" is the disc area (78,5 km²); the guide, the culling doc and Server-settings.md all say about a hundred. The tech's "about 12 regions inside the band" for a 1,5 km radius is low (area 7,1 km² plus partial cells gives about 16 to 20), and the culling doc says "a dozen servers".
- Suggest: use "about a hundred" and "about twenty" everywhere and recompute the 10 KB/s full-tier figure.

**SV12. Snapshot sizes do not match the message definition** (Low, reported)
- File: [Server-architecture (Technical).md](<Server-architecture (Technical).md>), sections "6.1" and "6.4"
- Quote: "a presence snapshot of about 64 bytes on the wire" and "160 bytes" for the full tier
- Problem: the listed message has a string `OwnerServer`, a `RegionKey` with a split path, and three double-precision FVectors/rotators (about 72 bytes for transform and velocity alone) plus ids and time. Neither 64 nor 160 bytes is reachable without a defined compact encoding, and the presence tier is described as only "position, pose, and the few states".
- Suggest: define a separate compact presence message (id, quantised position, pose, flags, generation index) and state sizes for each tier.

**SV13. Group handoff can be stalled by membership churn** (Low, reported)
- File: [Server-architecture.md](Server-architecture.md) "5.2 Coordinated transfers"; [Server-architecture (Technical).md](<Server-architecture (Technical).md>) "7.2"
- Quote: "Boarding, leaving, death, or detachment changes that version; commitment requires a matching, revalidated membership snapshot."
- Problem: anyone who steps on and off the deck of a carrier near a border invalidates the snapshot each time, so a mobile base can be pinned at its travel limit by one griefer. No retry limit, lock-out of boarding during preparation or tie-break is defined.
- Suggest: freeze boarding for the carrier during the prepare phase of a transfer, with a short ejected-or-excluded rule for late arrivals.

**SV14. Admission stop at the dilation floor has no priority rule** (Low, reported)
- File: [Server-architecture.md](Server-architecture.md) section "6.3"
- Quote: "does the region stop admitting new arrivals, holding them at its edge behind the same bank of mist that marks an unavailable region"
- Problem: attackers or a crowd that deliberately drive a city or siege region to its floor lock everyone else out, with no stated queue order and no priority for residents, defenders, guards, or sleeping characters returning. The exemption list also omits "hostiles within weapon range", which Server-settings.md and tech 11.3 include.
- Suggest: add an admission order (residents and defenders first, then first come) and make the three lists of never-shed items identical.

**SV15. Master and clock single point of failure; unverified engine claims** (Low, reported)
- File: [Server-architecture.md](Server-architecture.md) section "2"; [Server-architecture (Technical).md](<Server-architecture (Technical).md>) sections "2.1", "2.2", "5.4", "5.5"
- Problem: the cluster clock, which drives weather, every timer and every timeline, lives on the Master, but only node failure is covered. Master and clock failover and clock monotonicity across a Master restart are not stated (7.7 tests a restart mid-transfer, not clock continuity). Unverified claims: `WorldPartitionGridSize` as a key under `[/Script/Engine.WorldSettings]`; `StreamingSource->Radius` on `UWorldPartitionStreamingSourceComponent`; the `UForwardBiasedFilter::IsRelevantTo(ViewLocation, EntityLocation, Velocity)` signature (looks unlike Iris's filter interface); `SetCullDistanceOverride` on the replication system; a dungeon map "loaded alongside the overworld" in one dedicated-server process with its own gravity and clock; a replicated `TimeDilation` applied sensibly on a proxy client that merges several servers' worlds; the "OmniMesh ~500 players in a single seamless battle" figure and the "64–100 players per server" default.
- Suggest: add Master failover and clock persistence to section 3 of the guide; mark the sketches above as pseudocode or verify them at the prototype gate.

Strong work in this area:

- Server-architecture.md section 7.2 "Value never splits": one atomic transaction per value event with idempotency IDs and generation fencing, plus concrete race outcomes (Item Box versus death).
- Server-architecture (Technical).md section 7.2: the cutover is one database row with a fenced generation, and every crash case is settled by reading the row.
- Server-architecture.md section 5.3: combat at an unavailable region follows one clear principle (live owners fight, stale ghosts never target), so the wall is never a shelter.

### Building and settlement generation

**BD14. Distant shell hiding contradicts baked HLODs** (Medium, reported)
- File: [Settlement-generation (Technical).md](<Settlement-generation (Technical).md>), "7.3 Distant Views"
- Quote: "A collapsed lot hides its shell, so a burnt district shows its gaps on the skyline"
- Problem: The shell is "baked into the HLODs" yet must be hidden per lot at runtime; a merged HLOD proxy generally cannot drop one member. Unverified claim: whether World Partition HLOD supports per-actor hiding in a baked cluster.
- Conflicts with: same section, "static silhouette placed in the level and baked into the HLODs"
- Suggest: Prototype it, or keep shells as unmerged per-lot actors on an HLOD layer, or accept the skyline not changing.

Strong work in this area:

- Building-system (Technical).md: the worked example is reproduced exactly in numbers and the two-phase removal pass is clear and correct for integer losses.
- Building-system.md: "Every piece is one simple part" with fittings, finishes and patterns gives a coherent kit logic that the validation table tests.
- Settlement-generation (Technical).md: roll keys per level, server-only rolls and persisted results make rebuilds deterministic and update-safe.

### Movement, melee and wounds

**MV2. Cross-server hits cannot work as written** (High, confirmed)
- File: [Melee-combat (Technical).md](<Melee-combat (Technical).md>), "Research Baseline" and sections 4, 6, 8; [Health-and-wounds (Technical).md](<Health-and-wounds (Technical).md>), section 1
- Quote: "everything below assumes both bodies are simulated by one server."
- Problem: Regions are 1 km², so a fifth of the map lies within about 50 m of an edge, and fights routinely straddle one. The strike runs inside the attacker's move on server A, the rewind history is "of every character" on that server, and `UVitalsComponent` is "server only". A ghost on server A has no hit-volume history, no guard state, no stamina and no vitals, and the block cost goes through `RequestStaminaSpend`, which the defender's own server must apply inside the defender's move. Recoil, stagger and push also have to travel back across the boundary within the same tick budget. Stating "one server" in two guides leaves the central PvP and creature-pack case unspecified.
- Conflicts with: Server-architecture (Technical).md ghost entity protocol (the only cross-boundary state named in Movement (Technical) section 8 is the `FLocomotionView` flags).
- Suggest: Add a section to Melee (Technical) and Health (Technical) fixing who is authoritative for a hit across a boundary (target's server resolves, attacker's server sends a hit claim with view time), what a ghost carries (hit volumes with a short history, guard phase), and what happens to a claim that arrives after a handoff.

**MV9. Wound severity thresholds per kind and region are not given** (Medium, reported)
- File: [Health-and-wounds (Technical).md](<Health-and-wounds (Technical).md>) sections 2 and 7
- Quote: "the other thresholds of a person, and every wolf threshold, are not yet measured"
- Problem: The scratch and grave bleed rules are settled, but the thresholds (`WoundJoules[4][3]`) that decide light, serious or grave are given only for torso crush (grave at 150 J). The rest, for a person and for a wolf, are missing, so "a second light cut raises it to serious" and "one bite leaves a light bleed" cannot be built or tested.
- Suggest: Give the wound thresholds per damage kind and region for a person and for a wolf, in the guide's table.

**MV11. Several spec wound effects have no hook in the technical guides** (Medium, reported)
- File: [Health-and-wounds.md](Health-and-wounds.md) "Wounds"; [Melee-combat (Technical).md](<Melee-combat (Technical).md>) section 9; [Movement (Technical).md](<Movement (Technical).md>) section 9.1
- Quote: "a fractured arm cannot hold a two-handed weapon or bring a shield up against a heavy blow"
- Problem: `ComputeDrive` takes stats and body state but no wound input, and the action slot has no rule that refuses a two-handed ready or a guard on a fractured arm. Health (Technical) section 6 says only "a wounded arm is read by the strike's force". No jump rule exists for the "a jump a gamble" leg wound, no sting rule for burns, and the spec's severely overweight body "risks a stumble on any real slope" while the walk row's `StumbleRiskScale` is zero, so it never stumbles.
- Conflicts with: Movement.md "Severely overweight ... risks a stumble on any real slope"
- Suggest: Add an arm-wound input to `ComputeDrive` and the ready check, a leg-wound jump failure chance, a burn sting cost, and a non-zero stumble scale on the walk row for the over-limit tiers.

**MV15. Ranged combat has no numbers and no technical companion** (Medium, reported)
- File: [Ranged-combat.md](Ranged-combat.md), all sections; [Melee-combat (Technical).md](<Melee-combat (Technical).md>) section 6.1
- Quote: "A shot at twenty metres flies almost flat; a shot at a hundred is lobbed"
- Problem: No draw weights, arrow masses, launch speeds, drag, ranges, reload times or stamina per second held exist, so a bow cannot be tuned or compared with melee energy. Bow draw requirements are in "Melee Force", a stat Player.md defines as strike muscle. The tech guide covers projectiles in one subsection and has no body effect for drawing (walk allowed, no sprint) or the crossbow span. Section 6.1 says the shot is rewound to "the attacker's view time" without saying whether targets are also rewound over the flight, which would let a long arrow hit a body that already left on the server.
- Conflicts with: Player.md "The muscle behind every strike, how quickly a weapon starts and stops"
- Suggest: Add a starting table for one light and one war bow and one crossbow (draw weight, arrow mass, speed, energy at 20 and 100 m), rename or extend the stat's description to cover draw, and state that rewind applies at launch only.

**MV16. Armour has no stop energies or weights per material** (Medium, reported)
- File: [Armour.md](Armour.md), "Materials Against Blows" and "Weight, Breath, and Sound"
- Quote: "A full harness of plate leaves little room for anything else a character might carry before they are over their limit"
- Problem: Noise values and the placing of neck, hands and feet are settled, but Armour names five materials and gives no stop energy per damage kind and no weight for any of them, so the plate sentence cannot be checked against the 40 kg base in Prototype-findings and the wolf example (14 versus 6,7 health through mail) cannot be reproduced from stated data.
- Suggest: Add a starting table (weight, per-kind stop joules, blunt share) for the five materials.

**MV17. Player.md stats with no hook in these systems** (Low, reported)
- File: [Player.md](Player.md) "Stat Point Allocation"; [Health-and-wounds.md](Health-and-wounds.md); [Movement.md](Movement.md) "Noise"
- Quote: "Resistance to cold, heat, illness, poison, and the daze of a blow to the head"
- Problem: Fortitude is said to resist head daze, but the daze rule and `ApplyDaze` use only joules. Perception is said to govern hearing faint sounds and blood trails, but Movement.md gives player hearing of other bodies no range, the tech guide drives footstep sound from animation, and the player's blood tracking has no stat rule.
- Conflicts with: Player.md "How far a character hears faint sounds and how readily they pick out tracks, blood trails, and hidden things"
- Suggest: Add Fortitude as a daze-duration scale in Health-and-wounds, and give Perception a hearing-range multiplier for gait noise and a blood-trail visibility range.

**MV19. Parry angle and thrust have no input** (Low, reported)
- File: [Melee-combat (Technical).md](<Melee-combat (Technical).md>) sections 4.1 and 8; [Melee-combat.md](Melee-combat.md) "Directing a Strike"
- Quote: "a separate input gives a thrust"
- Problem: `FActionInput` carries only the two buttons and the hotbar, so the thrust has no input path (the arc is picked from the mouse gesture). A parry is "angled across the incoming blow", but the guard has no direction input beyond the held secondary button.
- Conflicts with: Actions.md "The secondary button, the right mouse button, raises the guard"
- Suggest: Add a thrust input (a modifier or third button) to `FActionInput` and say the guard's angle comes from the view direction at the moment of contact.

**MV21. Unverified Unreal Engine claims** (Low, reported)
- File: [Movement (Technical).md](<Movement (Technical).md>) "Research Baseline", sections 4.2, 8
- Quote: "in Unreal Engine 5.8 the control rotation stored in a saved move is overwritten with the live view after every replay"
- Problem: Not checked, marked as unverified claim: that behaviour of the saved move's control rotation; that `APawn::RemoteViewPitch` is deprecated in 5.6 for a 16-bit `GetRemoteViewPitch()`; that `NavMovementProperties.bUseAccelerationForPaths` is the "5.5 replacement" of the deprecated property; and the guides' statement that all hooks were "checked against the 5.8 engine headers on 18 October 2026". The reported test figures (2,4 corrections per caught blow, 0,39 s ready) are given without a visible method.
- Suggest: Cite the header or release note beside each, or mark the figures as prototype observations.

Strong work in this area:

- Movement (Technical).md: every validation case is checkable, and the stated arithmetic (vault 0,65 and 0,90 s, mantle 7,3 and 12,0 points, sprint radius 5 m, stopping distances) all comes out.
- Melee-combat (Technical).md: the layered-armour "no cliff" rule with the 120 versus 121 joule example and a monotonicity test is a sharp, buildable fix.
- Health-and-wounds.md: attribution of bleed and fall deaths to the last untreated wounder closes the "flee and die" full-loot escape cleanly and ties to the bounty rule.

### Taming, riding and flight

**TF5. An anchored leviathan with a heavy deck can drain its reserve while the keeper is away** (Medium, reported)
- File: [Flight (Technical).md](<Flight (Technical).md>), sections 11.2 and 11.4; [Flight.md](Flight.md), "Mana-Borne Flight"
- Quote: "every tonne aboard, every second it flies" (drain term) versus "circles the point while its reserve refills"
- Problem: Deck mass drains continuously and the anchor refill is `BaseRefill + LeylineIntensity * LeylineRefill`. Nothing states that refill exceeds a laden deck's drain. If it does not, the reserve empties during a week away, the leviathan "sinks to a low drift height above terrain", and a base meant to be reachable only from the air can be walked into. The away-time catch-up for the reserve is also not given (only the bond's catch-up is).
- Conflicts with: Flight.md: "A drained leviathan cannot surge or climb and sinks to a low, labouring drift".
- Suggest: set an anchored leviathan's drift height floor (it holds its altitude while anchored, paid from a separate anchor upkeep), or make deck mass above a threshold cause a slip. Add the closed-form reserve catch-up.

**TF7. Dive strikes cannot reach a ground target and need a saddle flyers cannot wear** (Medium, reported)
- File: [Flight (Technical).md](<Flight (Technical).md>), sections 5.3 and 12; [Creature-riding (Technical).md](<Creature-riding (Technical).md>), sections 7.1 and 8.2
- Quote: "The margin never reaches 1, so no flyer flies a dive into the ground whatever its rider asks."
- Problem: The instinctive pull-out begins at the height a pull-out needs times a margin above 1 (about 120 m at the default 60 m/s and 2,5 g, from the guide's own formula), so the flight bottoms out above the ground and a strike "at impact" on a ground target cannot occur. Separately, a dive strike "resolves as a charge", and a charge needs `bAllowsCharge`, "which means an armour saddle", yet a flyer's one saddle slot holds the flight saddle.
- Conflicts with: Flight.md, "Diving": "hits a target on the ground or in the air with the force of a lance charge".
- Suggest: define a strike reach and let a target-locked dive hold the margin lower; give the flight saddle `bAllowsCharge` for the dive hook only, or say strikes do not use the charge path.

**TF8. A weaponised carriage's armoured team cannot exist under the one-saddle-slot rule** (Medium, reported)
- File: [Saddles-and-carriages.md](Saddles-and-carriages.md), "Carriages"; [Creature-riding (Technical).md](<Creature-riding (Technical).md>), sections 7.1 and 7.4
- Quote: "drawn by a team wearing armour of its own" (spec); "so a mount wears one kind of saddle at a time" (guide)
- Problem: A harnessed animal has the draught harness in its saddle slot, so it cannot also wear armour-saddle barding. `UCarriageDefinition` only has `BodyArmour` for the body. Launch defers this carriage, but both documents describe it as finished.
- Suggest: give the draught harness its own `Tier` and protection profile, or move team barding to a third slot.

**TF9. Growth stages are missing from the data model for raised dragons and leviathan calves** (Medium, reported)
- File: [Flight (Technical).md](<Flight (Technical).md>), section 2.1; [Taming-and-control (Technical).md](<Taming-and-control (Technical).md>), section 2.1; [Creatures/Highland-dragon.md](Creatures/Highland-dragon.md), "Eggs and Raising"
- Quote: "while it stays near that size it can still make a standing launch from a courtyard" (Highland Dragon)
- Problem: `NativeLaunch`, `EmptyMassKg`, `MaxTakeoffMassKg`, `RestClearance`, comfort band and `StrengthKg` are single per-species values. The Highland Dragon changes from standing to run-up launch, grows from 15 m to 40 m, and its shelter and climate need change after fledging. A leviathan calf cannot leave the islands and cannot be "anchored" or stabled as written, so its bond during months of raising is undefined.
- Conflicts with: Creatures/Flying-leviathan.md, "Young and Adult"; Flight (Technical).md section 5.5 (Held only for an anchored adult).
- Suggest: a growth-stage table on the species asset (size, mass, launch type, needs per stage) and a rule for how a calf is kept while its keeper is offline.

**TF11. The guide contradicts itself on whether wild creatures are persistent individuals** (Medium, reported)
- File: [Taming-and-control (Technical).md](<Taming-and-control (Technical).md>), sections 2.2, 3.3 and 8.1
- Quote: "as every wild creature is a persistent individual under Populations and Spawning" versus "Wild creatures are not, until a handler starts taming one"
- Problem: Section 3.3 relies on a stored `BornAt` for the parental window "the same for every finder", while 8.1 keeps herds as Mass entities with no record until the first care act, and the record comment says found young store "their estimated birth time". If birth time is estimated at promotion, the window is not fixed and can be gamed or re-rolled.
- Suggest: store a deterministic `BornAt` in the Mass entity (or derive it from spawn time), and say so in both sections.

**TF23. Unreal Engine claims to verify (not researched)** (Low, reported)
- File: [Taming-and-control (Technical).md](<Taming-and-control (Technical).md>) sections 2.1, 7.1, 7.5, 7.6; [Creature-riding (Technical).md](<Creature-riding (Technical).md>) section 4.1; [Flight (Technical).md](<Flight (Technical).md>) section 3
- Quote: "The AI Perception component works on a pawn as on a controller"
- Problem: Unverified claim: AI Perception on a pawn; by-name overrides cannot address map entries in 5.8; pawns without preferred navigation data use only matching fly-setting data; a dedicated server does not refresh bone transforms of unrendered meshes; Enhanced Input priority behaviour; `PhysCustom` and `SetNetworkMoveDataContainer` usage. The measured figures (nav build 20 to 112 s, 1182 stimuli, 0,2 to 0,3 s notice time) carry no source.
- Suggest: check each against the 5.8 docs and tag the measurements as prototype results.

**TF24. Carriage body wear and repair are missing from the guide** (Low, reported)
- File: [Saddles-and-carriages.md](Saddles-and-carriages.md), "Making and Mending"; [Creature-riding (Technical).md](<Creature-riding (Technical).md>), section 7.4
- Quote: "a carriage left standing in the open weathers faster than one kept under a roof"
- Problem: `UCarriageDefinition` has no durability, weathering or repair fields; the guide lists durability only for tack.
- Suggest: add `MaxDurability` and an exposure factor.

Strong work in this area:

- Taming-and-control (Technical).md: the closed-form settle with elapsed-time catch-up and its validation cases make absence deterministic and testable.
- Flight.md: the dive-to-glide section turns flight cost into a readable skill with the pull-out failure modes spelled out.
- Saddles-and-carriages.md: the price-of-cargo accounting and "A Wagon at the Ford" vignette make every haul a risk against a reward.

## Resolved or rejected since the reviews ran

- The whole-document read found that reputation was named as the restraint on player killing while being the least specified system. This was settled on 11 November 2026: reputation is standing with NPC factions only, moved by witnessed acts toward their people, and players answer one another with bounties.
- SV3, CR2 and TF18 reported passages that still described the old reputation model in the server documents, the Flying Leviathan entry and the hired-horse rule. They were rewritten on 11 November 2026.
- CR3 reported "one Kraken per region" as a contradiction with the one-square-kilometre server region. It is rejected: the [Glossary](Glossary.md) defines that second, gameplay sense of "region". What remains open is the size of a singleton creature's territory and how a killed one is replaced.

## Settled in the design session of 11 November 2026

These findings were decided with the design's author and written into the documents the same day. Each line gives the decision.

- **Release and world (W2, SV2, SV7, BS1, BS3 in part, CR9, TF10).** There is no hard launch: closed tests, then early access in waves, with wipes that reset world and characters until a declared day begins the persistent world. The world is one map of about 80 by 80 kilometres per cluster, opened area by area, with unfinished ground closed. Until multi-server handoff holds, each map runs on one server under a cap, with no time dilation. The Ancient Forest joins the first release in place of the Tundra, and the Red Deer, the Horse and the Treant join the first-release species.
- **Money (decided alongside).** The subscription is the only thing ever sold. There is no store of any kind, and early access costs a reduced price.
- **Offline raids (W3).** They stay fully open with no timers. A piece has health, repair restores a set amount per action, and only the piece being struck cannot be repaired.
- **Veteran edge (W4) and Item Box (W5).** Both stay as written by decision. A later brake on veterans, or periodic wipes, is parked in the design backlog.
- **Dungeons (W8).** Great dungeons have several thresholds, and a dungeon sends the creatures of the surrounding country at anyone who lingers at its doors.
- **Doors (BD2).** Inside a claim, doors, gates, hatches, shutters and containers open only for those with access. There are no locks or keys.
- **Lured creatures (CR6) and siege magic (BS6).** Luring a creature at a base is intended siege play with stated rules. Casting draws down the mana level of the ground, and the two siege spells consume a charged mana crystal per cast.
- **Magic (BS4, BS5, BS7, BS8, BS9).** A new Mana Recovery stat; every spell file states how it is cast; foundation spells have no cooldown and an advanced spell may carry a recovery period; advanced spells state what unlocks them.
- **Combat (MV1, MV6, MV7, MV20, CR1).** Blocking follows the physical model. A knockdown lasts about two seconds and still allows a guard. Under lag the attacker's view decides the hit and the defender's own screen decides the guard. Perception resists charm and glamour.
- **Taming and mounts (TF1, TF2, TF3, TF4, TF12, TF13, TF16, CR4).** Shelter does not hold a slave bond, and a coerced creature can be chained or penned. An owned creature can be won away only when neglected, in two stages. A Royal Dragon mount comes only from an egg. A panicking mount sheds its packs along its flight, by its kind and its steadiness. There is no count on tamed creatures, bonds of an owner absent for eight weeks release, and a confined creature can starve. A wing-rig descends at a constant angle and costs stamina. A Sandworm casts up a swallowed player's corpse.
- **Voice and consistency (W12 in part, BS2, BS13, BS14, CR10, CR13, CR14, CR18, AR20).** Combat Skills, Thunder, Nature Growth, Dungeons, the race files, eleven creature story hooks and several single sentences were rewritten. The README pillars are still in the older voice.

## Settled in the design session of 15 November 2026

These findings were decided with the design's author and written into the documents the same day. Each line gives the decision.

- **Bases and land (BD3, BD4).** There are no land claims. A base is kept by its upkeep store and keeps a building-exclusion ring clear around it that grows with its size, and a base that loses its store keeps the ring for the length of the attack plus an hour.
- **Outskirts plots (BD9).** A plot has a structure limit, and its containers cannot be restricted, so anyone who can reach a chest on a plot can open it.
- **Guilds, creatures and trade (TF21, TF15, TF17).** Structures and tamed creatures are shared within a guild, and a bond is never traded outside it. A Large Buffalo's goods saddle carries the load of a one-horse cart, and a hatchling bonds to the character who gave it the most care.
- **NPC buildings (BD1, BD10).** An NPC building is an abstract lot until it takes its first damage, and then becomes real pieces of the building system, so it fails as a player's base does.
- **Defences (W9, BD8).** There is no burying of storage. Spiked wall-tops stay in the kit as a fitting, and stone cladding is cut.
- **Melee and wounds (MV8, MV14, MV4, MV11).** A single head blow costing half of maximum health kills outright, and the six-second daze cap belongs to larger bodies. Each weapon has its own speed share, a full war hammer blow to a bare torso wounds gravely without killing, and stagger follows momentum alone. A shield block that staggers its bearer costs stamina dearly, and nothing can be readied while knocked down.
- **Movement and falls (MV3, MV12).** A sprint holds only within 45 degrees of the facing, and fall energy scales with mass and ignores armour.
- **Kill credit (MV10).** A death from bleeding or a fall is credited to the largest contributor among the untreated wounds.
- **Inventory (no finding).** The prototype's inventory findings are accepted and written into a new [Inventory (Technical)](<Inventory (Technical).md>) guide. Belt slots are set by the quality of the belt, the sling is a place of its own, and the inventory figure is lit by neutral studio light.
- **Region edge and settings (AR3, AR4, AR5, AR16, AR17, AR18, AR19).** The edge of an unavailable region is a mist that thickens and turns a body back on a gentle arc, so it can never pin a fleeing player. Every setting has a server-enforced range, with visual floors for fog, darkness, foliage and shadow.
- **Subscription and wipes (W10).** Login needs an account with an active subscription on every server, official or community. Wipes exist only as a server setting.
- **Release scope (W1, BS3, CR5).** If the schedule slips, siege magic and warded stone leave the first release first, and the team size and budget stay parked in the design backlog. The Pixie ships in the first release, and the Highland Dragon and Titan Turtle come later. The Royal Dragon tests nerve, and its display and judgement are written as rules.
- **Building materials (AR1, AR9, AR10).** Fired brick is laid in English bond, a roof takes its look from its wall material alone, and warded stone resists magic passively and without cost.
- **Corrections written into the documents (AR2, AR7, AR14, AR21, AR23, AR24, AR25, BD5, BD6, BD7, BD11, BD12, BD13, BD15, BD16, BD17, BD18, BD19, BD20, MV5, MV13, MV18, CR7, CR15, CR16, TF6, TF14, TF19, TF20, TF22).** Course counts, plinths, delivery levels, glow colour, the palette sources, number style, opening offsets, skirt depth, fitting health, repopulation rate, required-function placement, quota rounding, reroll pins, housing validation, upper-storey snapping, fitting weight in thirds, carrier building rights, beam snapping, injury-cap stamping, breathing range, climb reach, the pixie exits, the goblin leader and horn, hired-horse bolting, carriage terrain, the hire clock, egg warmth and the server-setting list were each made to agree.

## Resolving a finding

Fix the design, then delete the finding from this file; the git history is the record. Check a finding marked "reported" against the file before acting on it. Re-run the review to refresh the list.
