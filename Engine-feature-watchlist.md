# Engine Feature Watchlist

Unreal Engine moves quickly, and several of its newer features could carry parts of this game further than the documents assume today. This watchlist records the engine features that have been reviewed and judged worth a closer look, so they are known and can be evaluated when the work reaches their area. Nothing listed here is a design decision. A feature leaves the list when it is adopted into a design document and its `(Technical)` companion, or when an evaluation rules it out.

## How This List Is Used

Each entry names the feature, its status as Epic labels it, what it could do for this game, and the document it would land in if adopted. Status matters more than anything else on the list: an Experimental feature can change or disappear between engine versions, a Beta one is usable with care, and a Production Ready one can be built on. Statuses were taken from the [Unreal Engine 5.8 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes), the [5.9 Preview release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-preview-release-notes), and Epic's feature pages on 7 December 2026, and rechecked on 11 December 2026 against the plugin descriptors of the installed 5.9.0 engine and the [5.9 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes); a status that names 5.9 was rechecked, one that names 5.8 was not. Where Epic's pages did not state a status, the entry says so, and the status must be checked before the feature is relied on. Features the design has already adopted are tracked in their own documents and not repeated here: Dynamic Wind for foliage in [Wind (Technical)](<Wind (Technical).md>); MegaLights, Lumen Lite, Runtime Virtual Texturing, and Mutable in [Art Direction (Technical)](<Art-direction (Technical).md>); Chaos Destruction for collapsing pieces in [Building System (Technical)](<Building-system (Technical).md#53-collapse-and-falling-rubble>); Control Rig Physics for hit reactions in [Procedural Animation (Technical)](<Procedural-animation (Technical).md#5-hands-reins-heads-and-blows>); and MetaHuman Crowd with Mass and Mass Characters for the crowd level of [Settlement Generation (Technical)](<Settlement-generation (Technical).md#53-simulation-levels>), adopted with a fallback while they are Experimental.

## Rendering and Atmosphere

These features serve the photoreal, high-contrast look of [Art Direction](Art-direction.md) and the grand-scale moments of [The Air in Motion](Art-direction.md#the-air-in-motion).

| Feature | Status | What it could do here | Would land in |
|---|---|---|---|
| Fog Screen Space Scattering | Experimental in 5.8 | Softer, more integrated light scattering in dense fog, smoke, and dust: swamp fog, valley mist, battlefield smoke, a dragon's dust cloud; does not yet work on volumetric clouds | [Fire (Technical)](<Fire (Technical).md#6-smoke>), [Wind (Technical)](<Wind (Technical).md>) |

## Creatures and Bodies

These features would deepen the physical presence of large creatures, which [Procedural Animation](Procedural-animation.md) already solves against the ground and the air.

| Feature | Status | What it could do here | Would land in |
|---|---|---|---|
| Chaos Flesh | Experimental in 5.9 (plugin descriptor; 5.8 added interaction between fat, muscle, and skeleton layers) | Muscle and fat that slide and settle under the hide: a dragon's shoulders rolling as it walks, the hanging folds of the [Highland Dragon](Creatures/Highland-dragon.md) | [Procedural Animation (Technical)](<Procedural-animation (Technical).md>) |
| [ML Deformer](https://dev.epicgames.com/documentation/unreal-engine/ml-deformer-framework-in-unreal-engine) | No Beta or Experimental flag on the framework plugin in 5.9; some of its model plugins are Beta or Experimental | Trains a cheap runtime approximation of an expensive flesh or muscle simulation, so creature deformation looks offline-quality at game cost; pairs with Chaos Flesh | [Procedural Animation (Technical)](<Procedural-animation (Technical).md>) |
| Physics Control | No Beta or Experimental flag in the 5.9 plugin descriptor | Finer control of physically driven bodies than the hit-reaction layer uses: active ragdolls, bodies that brace and stumble under sustained force | [Procedural Animation (Technical)](<Procedural-animation (Technical).md>) |
| Control Rig Dynamics | Experimental (5.9 plugin descriptor) | A lightweight particle solver for cosmetic straps, tack, saddlebags, harness, hair, and fur tufts, reported by Epic as about five times faster than existing physics paths | [Creature Riding (Technical)](<Creature-riding (Technical).md>), [Procedural Animation (Technical)](<Procedural-animation (Technical).md>) |
| [Unreal Animation Framework](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes) | Experimental in 5.9 | A new animation runtime on which 5.9 rebuilds Motion Matching, Choosers, State Tree, Montages, and Layer Stacks; a possible successor to the Animation Blueprint graphs that run the creature solves today, worth weighing once it leaves Experimental | [Procedural Animation (Technical)](<Procedural-animation (Technical).md>) |

## World and People

These features concern how full and varied the world can be at its scale.

| Feature | Status | What it could do here | Would land in |
|---|---|---|---|
| Fast Geometry Streaming | Experimental in 5.9 (FastGeo Streaming plugin) | Faster streaming of static world geometry under World Partition, so fast flyers and long dives over the world see less pop-in | [Dynamic Culling and Render Distance](Dynamic-culling-and-render-distance.md), [Server Architecture (Technical)](<Server-architecture (Technical).md>) |
| [Chaos Modular Vehicles](https://dev.epicgames.com/documentation/en-us/unreal-engine/chaos-modular-vehicles-overview) | Experimental in 5.9 (plugin descriptor) | Client-predicted, server-authoritative vehicles built from parts that can be added or removed at runtime: wagons and carriages, ships under sail, wheeled siege engines | [Saddles and Carriages](Saddles-and-carriages.md), [Creature Riding (Technical)](<Creature-riding (Technical).md>) |

## Behaviour

| Feature | Status | What it could do here | Would land in |
|---|---|---|---|
| [Learning Agents](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/LearningAgents) | Experimental in 5.9 (plugin descriptor) | Machine-learning training of agent behaviour, by reinforcement or imitation, run cheaply at runtime once trained; a research track for creature locomotion, flight steering, or hunting behaviour, never a dependency of a rule | [Taming and Control (Technical)](<Taming-and-control (Technical).md>), [Flight (Technical)](<Flight (Technical).md>) |

## Audio

| Feature | Status | What it could do here | Would land in |
|---|---|---|---|
| [Harmonix plugin](https://dev.epicgames.com/documentation/unreal-engine/harmonix-plugin-in-unreal-engine) | Experimental in 5.9 | Music-aware MetaSound nodes, MIDI sequencing, and audio analysis, as used for Fortnite Festival. They could carry the score's piece families, layer entries, and bar-aligned handovers instead of a hand-built graph on Quartz | [Audio Direction](Audio-direction.md#music-that-flows) |

## Interface

These features concern the screens a player opens over the first-person view.

| Feature | Status | What it could do here | Would land in |
|---|---|---|---|
| [Common UI and Input Routing](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes) | Beta in 5.9 | Activatable widgets that switch the Enhanced Input mode as they open and close, so an inventory, a trade window, or a map takes input from movement and hands it back cleanly; 5.9 also adds an optional gamepad input thread, off by default | [UI and HUD](UI-and-HUD.md) |

## Continue Reading

Continue with [Art Direction](Art-direction.md) for the look most of these features serve, [Server Architecture (Technical)](<Server-architecture (Technical).md>) for the engine baseline every technical guide shares, and [Launch Scope](Launch-scope.md) for what must ship first and what can wait for an engine feature to mature.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
