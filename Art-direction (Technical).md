# Art Direction in Unreal Engine 5

A technical design and implementation research guide based on the [Art Direction specification](Art-direction.md), covering the rendering stack and its scalability tiers, light from fire and magic, the marks the world keeps on its ground, how characters, gear, and creatures are composed from parts, and how coloured glass colours the light through it.

## Research Baseline

This guide follows the same Unreal Engine 5.9 baseline as [Server Architecture (Technical)](<Server-architecture (Technical).md>). Engine facts were checked against the [5.8 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes) and Epic's feature pages on 7 December 2026, and each is linked where first used; a fact rechecked against the 5.9 engine on 11 December 2026 says so. The code is an implementation sketch: it shows the shape of the data and the order of the logic, and every API call needs validating against the engine version in use before it becomes production code.

Everything in this guide is presentation. No rule reads a rendered pixel, a composed mesh, or a ground mark; where a mark or a look must match for every player, it is drawn from replicated state, as the wind and fire guides already do. Engine features this guide considered but did not adopt, because they are still Experimental, are kept in the [Engine Feature Watchlist](Engine-feature-watchlist.md).

---

## Table of Contents

1. [The Rendering Stack](#1-the-rendering-stack)
2. [Light from Fire and Magic](#2-light-from-fire-and-magic)
3. [Ground Marks](#3-ground-marks)
4. [Composing Characters, Gear, and Creatures](#4-composing-characters-gear-and-creatures)
5. [Light Through Coloured Glass](#5-light-through-coloured-glass)
6. [Design Validation Cases](#6-design-validation-cases)
7. [Further Reading](#7-further-reading)

---

## 1. The Rendering Stack

The specification's photoreal foundation is [Nanite](https://dev.epicgames.com/documentation/en-us/unreal-engine/nanite-virtualized-geometry-in-unreal-engine) geometry, [Lumen](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-global-illumination-and-reflections-in-unreal-engine) global illumination and reflections, and [Virtual Shadow Maps](https://dev.epicgames.com/documentation/en-us/unreal-engine/virtual-shadow-maps-in-unreal-engine). This guide adds MegaLights for local light and defines the global-illumination tiers that keep the art direction intact across the PCs the game targets.

| Layer | Feature | Status |
|---|---|---|
| Geometry | Nanite, Nanite Foliage for plants ([Wind (Technical)](<Wind (Technical).md#52-trees-shrubs-and-large-plants>)) | Established; Nanite Foliage Experimental in 5.8 |
| Global illumination | Lumen, with Lumen Lite as the medium tier | Established; Lumen Lite Beta in 5.8 |
| Local light | MegaLights | Production Ready in 5.8 |
| Shadows | Virtual Shadow Maps | Established |
| Sky | Sky Atmosphere and Volumetric Cloud ([Wind (Technical)](<Wind (Technical).md#6-clouds>)) | Established; no maturity label on Epic's pages |

Global illumination runs in two tiers chosen by the scalability settings. The high tier is full Lumen. The medium tier is Lumen Lite, which the 5.8 notes describe as global illumination through irradiance fields with probe occlusion, about twice as fast as Lumen's high quality and supported on PC. Both tiers keep the specification's light: dynamic sun and moon, bounce light in a forest clearing, the contrast between a lit hall and the dark outside. A player on the medium tier sees softer, less exact bounce light and the same world. Nothing in the game's look depends on a static lighting bake, because the day, the weather, and fire change the light constantly.

## 2. Light from Fire and Magic

Firelight is the light of this world's nights, and the specification asks that it behave as light does: every flame throws shadows that move with it. [MegaLights](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes) is Production Ready in 5.8 and is the engine's answer to many shadow-casting local lights at once, so the game does not ration shadows among its lights. Every torch, lantern, campfire, brazier, burning building piece, burning patch of [Fire (Technical)](<Fire (Technical).md>), dragon's jet, and light-casting spell is a shadow-casting local light. The 5.8 notes list three further capabilities this game uses: cloud shadows, so a cloud deck darkens the land beneath it; lighting of volumetrics and translucency, so smoke and fog take firelight; and first-person weapon support, so a torch in the player's own hand lights and shadows correctly from the eye.

The light budget is a count per view rather than a ban on shadows. Lights are prioritised by screen contribution: the player's own torch first, then fires in view by size and distance, then the rest. Beyond the budget, the faintest lights stop casting shadows before any light is removed, and a distant burning town keeps its glow on the terrain and its smoke column even when its individual flames no longer cast. The budget and its fallback are scalability settings.

## 3. Ground Marks

The ground keeps a record of what crossed it. Footprints and hoofprints press into mud, snow, and sand, a dragon's landing gouges the turf, a heavy wagon leaves ruts, and the fire of [Fire](Fire.md#how-fire-spreads) leaves black ground that greens over the seasons. These marks are shading on the landscape, drawn with [Runtime Virtual Texturing](https://dev.epicgames.com/documentation/unreal-engine/runtime-virtual-texturing-in-unreal-engine), which Epic describes as GPU-generated, cached shading over large areas and a good fit for landscape shading with decal-like materials. Epic's page carries no Experimental or Beta label.

Two kinds of mark share the virtual texture. Transient marks are drawn by each client from what it sees: the prints of bodies in view, derived from the foot contacts that the ground solve of [Procedural Animation (Technical)](<Procedural-animation (Technical).md#3-the-ground-solve>) already computes, the gouge of a flyer's touchdown, and wheel ruts. They fade over a reference of 10 minutes in mud and sand, and snow keeps them until it next falls. Persistent marks are drawn from replicated state: scorched fire cells come from the region's fire state of [Fire (Technical)](<Fire (Technical).md#22-vegetation-fire-cells>), so every player sees the same burned hillside, and the world's roads and paths are part of the landscape's authored shading. A transient mark is cosmetic and two clients may differ in it. Any mark a rule reads, such as tracks for a tracking skill, must come from replicated server state when that rule is designed; the virtual texture only draws it.

A mark is a decal-like primitive written into the virtual texture with a surface type from the ground's physical material, so a print in snow is a pressed hollow with a darker rim, in mud a filled, glistening hollow, and on rock nothing at all. The shading gives a mark its depth and wetness; true geometric deformation of snow and mud is not part of this guide.

## 4. Composing Characters, Gear, and Creatures

A survival world is full of mismatched gear, worn in every combination, and every piece shows where it has been hit. [Mutable](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes), which left Beta in 5.9 and carries no Beta or Experimental flag in the 5.9.0 plugin descriptor (rechecked 11 December 2026), composes skeletal meshes and textures at runtime from parameters, which is how the game draws that variety without an asset for every combination. The 5.8 notes describe dataless customizable objects whose parameters are evaluated at runtime, optimised for mesh operations and simple texture composition, and a skeletal-mesh pin that works at the level of whole meshes.

Three things are composed this way:

- **Characters.** Character creation sets a body and face for one of the three [Races](Races.md) from parameters, and the character is composed from them once and cached.
- **Gear on the body.** The worn pieces of [Armour](Armour.md) and clothing are composed onto the character, with pieces under others trimmed where they would show through. Each piece's condition from [Inventory (Technical)](<Inventory (Technical).md#7-wear>) drives its texture state in a few bands — clean, worn, damaged, broken — and the locations of damage follow where it was struck, so a dented plate shows the dent. Mud, blood, soot, and scorch from [Fire](Fire.md) are a dirt layer that builds with use and clears when the gear is cleaned or repaired.
- **Creatures and tack.** Individual animals of a species vary within the colour zones and markings their bestiary entry allows, carry their healed scars, and wear the saddle, packs, and armour of [Saddles and Carriages](Saddles-and-carriages.md) composed onto their bodies.

Every input is state the server already replicates — the race and appearance parameters, the equipped item ids and their quantised condition, a creature's variant values, chosen by the server at spawn, its tack — so every client composes the same character. Composition runs when an input changes, never per frame, and composed results are cached by their inputs, so a crowd wearing the same town guard's kit shares one result.

## 5. Light Through Coloured Glass

The specification asks that sunlight through a coloured window take the colour of the glass and lay the window's design across the room, as [Building System](Building-system.md#fittings) describes. The engine does not do this for a moving sun. Epic's page on [coloured translucent shadows](https://dev.epicgames.com/documentation/unreal-engine/using-colored-translucent-shadows-in-unreal-engine) limits them to static lights baked with Lightmass, and to movable lights only in the Path Tracer; Lumen and hardware ray tracing do not support the shadow colour, and [MegaLights](https://dev.epicgames.com/documentation/en-us/unreal-engine/megalights-in-unreal-engine) lights translucent surfaces without tinting the light that passes through them. The 5.9 release notes add nothing that changes this, and the game has no static lights to bake. No shipped game or engine sample found during research does dynamic stained-glass light, so the method below is the game's own and every part of it is a validation case.

The light is projected rather than filtered. Each coloured window that the sun or moon can reach gets a projector on the client: a shadow-casting spot light placed back along the ray toward the sun at a reference 100 metres from the pane, its cone fitted to the window. A [light function](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-light-functions-in-unreal-engine) on the projector samples the window definition's `GlassTransmittance` texture from [Building System (Technical)](<Building-system (Technical).md#22-piece-definitions>), so the light that leaves the window is coloured per pixel by the design and black along the lead. Light functions are greyscale by default; the project sets the Light Function Atlas format to 8-bit RGB colour. Directional lights do not sample the atlas, which is why each window has a spot light of its own rather than a function on the sun. The distance keeps the rays close to parallel, so the pattern on a floor 15 metres inside a nave is about 15 per cent larger than the window, and because the projector casts its own shadows, a neighbouring roof or a hill between the window and the sun puts the window in shade exactly as it would for sunlight. Pews, pillars, and people inside cast shadows in the coloured light.

The projector moves with the sun on a slow update and fades out when the sun or moon is behind the window's wall. Its colour and intensity are the sun's: the light's colour after the atmosphere's transmittance, so the pattern burns warmer at dawn and evening, times the cloud above the window. That term marches the cloud field of [Wind (Technical)](<Wind (Technical).md#61-the-cloud-layout>) along the sun ray from the pane, so a cloud passing over dims the pattern by its density, in step with the cloud shadows outside. The moon drives the same projector faintly at night.

The pane itself must not let the sun through white. A coloured pane casts an opaque shadow for the sun and moon, and the projector must not be shadowed by it. The intended separation is a lighting channel the projector does not share with the pane's shadow; this is unverified. Lumen bounces the coloured patch on the floor into the room as it would any lit surface, so a sunlit nave is faintly tinted by its windows; this follows from how Lumen lights opaque surfaces and is unverified for this case. From outside at night, the pane's material adds an emissive term, its transmittance times the light of the sources within a reference 10 metres behind it, so a candle-lit chapel shows its windows to the street.

Projectors share the light budget of [section 2](#2-light-from-fire-and-magic). They are ranked by the screen area of the pattern they throw, the farthest stop casting shadows first, and beyond the budget a window keeps its glowing pane and loses its pattern. A great temple with a dozen windows in sunlight is the heavy case, and its cost is measured below. Nothing here is replicated: the inputs are the window's definition, the world clock, and the cloud field, so every player in the room sees the same pattern in the same place, and no rule reads it.

## 6. Design Validation Cases

Prototyping should demonstrate each of the following before the system is considered sound:

| Scenario | Expected outcome |
|---|---|
| A night raid on a timber base with thirty torches, two burning walls, and a dragon's jet | Every flame in the budget casts moving shadows; beyond it the faintest lights stop casting first; the frame budget holds on the target PC |
| The same burning base on the medium global-illumination tier | Bounce light is softer and less exact; the contrast between firelight and the dark is preserved |
| A cloud deck drifts over a valley at noon | The cloud's shadow crosses the land and darkens it under the deck |
| A caravan crosses a muddy ford and a snowfield, watched by two players | Both see prints and ruts behind it; the mud prints fade over minutes, the snow prints stay until the next snowfall; a burned hillside looks the same to both and survives a restart |
| A warrior's breastplate takes three heavy blows on the left side, then is repaired | Dents appear where the blows landed and the plate's texture moves to the damaged band; repair restores it |
| Fifty town guards in the same kit and a herd of twenty deer | The guards share one composed result; each deer shows its own markings, the same on every client |
| A chapel with a coloured window, watched from inside from morning to evening, two players present | The design lies on the floor in its colours and black lead, moves and stretches with the sun, warms at evening, and pews and players shadow it; no white sunlight comes through the pane; both players see the same pattern |
| The same chapel as a cloud passes over, then as a neighbouring roof shades the window | The pattern dims with the cloud's density and goes out under the roof's shadow, in step with the shade outside |
| A great temple with twelve coloured windows in full sun on the medium tier | The frame budget holds; beyond the light budget the farthest windows keep their glowing panes and lose their patterns; the room's bounce light is faintly tinted |
| The chapel at night, candles lit inside, watched from the street | The windows glow in their colours from outside |

## 7. Further Reading

- [Unreal Engine 5.8 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes): MegaLights, Lumen Lite, Mutable
- [Unreal Engine 5.9 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes): Mutable leaving Beta
- [Lumen Global Illumination and Reflections](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-global-illumination-and-reflections-in-unreal-engine)
- [Virtual Shadow Maps](https://dev.epicgames.com/documentation/en-us/unreal-engine/virtual-shadow-maps-in-unreal-engine)
- [Using Colored Translucent Shadows](https://dev.epicgames.com/documentation/unreal-engine/using-colored-translucent-shadows-in-unreal-engine): why coloured glass cannot tint a moving sun's light directly
- [Using Light Functions](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-light-functions-in-unreal-engine): the Light Function Atlas and its RGB format
- [MegaLights](https://dev.epicgames.com/documentation/en-us/unreal-engine/megalights-in-unreal-engine)
- [Creating a stained glass light effect in UE5, Unreal Engine forums](https://forums.unrealengine.com/t/creating-a-stained-glass-light-effect-in-ue5/680386), the projector-light approach as practitioners suggest it
- [Nanite Virtualized Geometry](https://dev.epicgames.com/documentation/en-us/unreal-engine/nanite-virtualized-geometry-in-unreal-engine)
- [Runtime Virtual Texturing](https://dev.epicgames.com/documentation/unreal-engine/runtime-virtual-texturing-in-unreal-engine)

## Continue Reading

Continue with the [Art Direction specification](Art-direction.md) this guide implements, [Wind (Technical)](<Wind (Technical).md>) and [Fire (Technical)](<Fire (Technical).md>) for the moving air and flame it lights and draws, [Procedural Animation (Technical)](<Procedural-animation (Technical).md>) for the bodies whose contacts leave prints, and the [Engine Feature Watchlist](Engine-feature-watchlist.md) for features not yet adopted.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
