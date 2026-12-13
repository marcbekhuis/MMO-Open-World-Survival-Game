# Model Reference Prompt Recipes

These recipes come from generating the Royal Dragon reference, where a text-to-3D generator failed repeatedly and a generated reference image followed by image-to-3D succeeded. The rules below record what caused each failure and what fixed it.

## Why an image, not a text prompt

Text-to-3D generators drift toward the shapes they have seen most, which for any creature described with muscles and two legs means a humanoid demon: chest, abs, arms with hands, tiny wings. Long prompts make this worse, because many text-to-3D pipelines read only the first few dozen words. An image generator follows anatomy instructions far better, the result can be checked and corrected before a single 3D credit is spent, and image-to-3D copies what it sees.

The free Tripo plan accepts one input image (no multi-view) and only exports models from its H2.5 model, so the reference has to work as a single view.

## Prompt scaffold

Fill in the angle-bracket parts from the creature file. Keep the section order: the image generator weighs early text most, so anatomy comes before appearance.

```text
Create an image: a photorealistic 3D creature reference for a game model. It will be fed into an image-to-3D generator, so it must show one creature, full body, clearly readable, on a plain background.

Subject: the <Creature Title>, <one-line identity: size class, body plan, overall feel>.

Anatomy (most important, follow exactly):
- <Exact limb count and what each limb is.>
- <Where each limb attaches to the body, e.g. "hind legs at the hips where the tail begins".>
- <Body orientation and stance, using a real-animal anchor, e.g. "body level and horizontal like a crocodile".>
- <What is NOT there, stated as body parts: "no arms, no separate front legs"; plus "clear empty space under the chest" when relevant.>
- <Neck, head, tail, or other major parts and their shape.>

Appearance:
- <Skin, scales, fur, or shell: texture and colour zones.>
- <Head features: horns, crest, ridges, eyes.>
- <Secondary surfaces: membranes, fins, plates.>
- <Age and wear: scars, chips, dust, moss.>
- Feeling: <two or three mood words>.

Pose: <neutral rig pose from the body-plan table below>. Mouth closed, limbs apart, nothing crossing in front of the body.

Image requirements:
- Three-quarter front view (about 45 degrees), camera slightly above the creature, the whole body including every tip (wings, tail, horns, tentacles) in frame with a small margin.
- Every limb clearly visible and separated; no limb hidden behind the body or another limb.
- Plain light-grey background, soft even studio lighting, no cast shadows, no ground scenery, no text, no props, no rider, no saddle.
- Photorealistic rendering, like a high-end game creature model.
```

## Pose and camera per body plan

Riggers want limbs apart and nothing overlapping, which is the same thing a single-view 3D generator needs. Never write "T-pose" for a non-humanoid: the word is bound to human characters and pulls the creature upright into a humanoid stance. Describe the pose instead.

| Body plan | Neutral reference pose |
| --- | --- |
| Humanoid (goblin, minotaur, skeletons, giant) | A-pose: standing straight, arms angled down about 45 degrees away from the body, legs slightly apart, hands open, weapons and shields left out |
| Wyvern (two legs, wings as forelimbs) | Standing on both hind legs, body level like a Tyrannosaurus or a bird with spread wings, both wings fully spread straight out to the sides, neck forward in a gentle curve, tail straight back off the ground |
| Quadruped (wolf, deer, buffalo) | Standing square on all four legs, legs slightly apart, head level, tail relaxed away from the legs; a slightly higher camera so the far legs show |
| Multi-limbed (four-armed primate, spiders) | All limbs spread outward and evenly spaced like a specimen on display, no two limbs touching; camera higher, about 30 degrees above, so every limb is readable |
| Serpentine or worm (sandworm) | Body in a loose S-curve laid out along the ground, head raised slightly, no coils crossing over each other |
| Tentacled (kraken) | Body upright, tentacles spread radially and evenly around it like a star, tips curling outward, none crossing |
| Aquatic with tail (mermaid) | Upright torso in A-pose, fish tail extended straight down and slightly curved, fins spread |
| Amorphous (slime) | Resting shape on the ground, one clear silhouette, any internal objects visible but inside the body |
| Plant or giant (treant, stone giant, titan turtle) | The humanoid or quadruped row that matches, with branches, rocks, or shell growths kept away from the limbs |

## Anatomy wording rules

- State anatomy positively and concretely: the count, the attachment points, and the empty space. "The wings are its only front limbs; clear empty space under the chest" works; "no front legs" alone does not.
- Anchor unusual anatomy on real animals the image generator knows well: bat or pterosaur for wing-forelimbs, Tyrannosaurus or a bird for a level two-legged stance, crocodile for a low horizontal body, octopus for tentacles, gorilla for a heavy primate.
- For non-humanoid creatures avoid human-body vocabulary: chest muscles, abs, broad shoulders, arms, hands, brutish, muscular, standing upright. These words were the trigger that turned the dragon into a humanoid demon.
- Place legs explicitly. Without it, a two-legged creature tends to get its legs under the chest, where front legs would be, which reads as half a quadruped.

## Quality checklist

Check every generated image before accepting it or spending 3D credits on it:

1. Count the limbs and compare with the creature file.
2. Check each limb attaches where it should (hind legs at the hips, wings at the shoulders).
3. Look for merged or leftover limbs: a stump hanging from a shoulder, a limb blending into another. Generators leave these behind after pose changes.
4. Look for hidden limbs. Anything hidden will be invented by the 3D generator.
5. Check that every tip (wingtips, tail, horns, tentacles) is inside the frame.
6. Note overlaps, such as a far wing behind the head. They are the most likely places for the 3D model to fuse parts; if they cannot be avoided, report them.
7. Background plain, no props, no text.

## Fix-prompt library

Send one fix per message and always end with keeping the rest unchanged.

```text
Legs in the wrong place: The legs are placed under the chest, like front legs. Move them back to the hips, where the tail begins, like a Tyrannosaurus or a bird: the torso balances over the hips, with the neck forward and the tail back as counterweight. Leave clear empty space under the chest. Keep everything else identical.
```

```text
Leftover limb: There is an extra limb hanging from the shoulder and merging into the leg. Remove it. Each wing's arm bones must run clearly from the shoulder along the front edge of the wing to the clawed wrist; nothing else hangs down from the shoulder. Keep everything else identical.
```

```text
Humanoid drift: The creature has become humanoid: <arms on the chest / upright stance / human torso>. Remove that. <Restate the anatomy line with the real-animal anchor.> Keep the head, colours and scales identical.
```

```text
Parts too small: The <wings / tail / horns> are too small for this body. Make them <much larger / a wingspan about three times the body length>, realistic enough to <lift its weight>. Change only the <part>; keep everything else identical.
```

```text
Hidden limb: The <near hind leg> is hidden behind the <wing>. Raise the camera slightly and keep both <hind legs> fully visible. Keep everything else identical.
```

```text
Cropped tips: Zoom out so both <wingtips / the whole tail> are fully visible, with a small margin. Keep everything else identical.
```

```text
New pose in the same conversation: Keep this exact creature design from the conversation: same head, horns, scales, colours and proportions. This is a new pose, not an edit of the previous image: <pose from the table>.
```

## Handing the image to the 3D generator

Crop the accepted image so the creature fills the frame with a small margin. If the first 3D result fuses two overlapping parts, try a different seed before editing the image, since results vary a lot between runs. Thin surfaces such as wing membranes and fins often come out as thick slabs or with holes from a single view; that is cheaper to repair in Blender afterwards than to fight in the image.

Check the 3D service's licence terms before a generated model goes into the shipped game; free-plan outputs may be public or restricted to non-commercial use.

## Worked examples

### Highland Dragon

The first reference (bronze, spiky, club tail) predates the Vhagar-based revision of the creature file and is superseded. The second, `highland-dragon-model-reference-v2.png`, has the right head, colour and hide but failed the checklist: both hind legs hang from the near side of the body, the wingspan is only about the body length, the hanging skin forms an even comb of icicle-like spikes along the whole neck, the lichen reads as pasted-on leaf shapes and covers too much, and the tail ends in a sharp point. Regenerate it in a new conversation with the prompt below, then run the quality checklist, counting one hind leg per hip.

`highland-dragon-model-reference-v3.png`, made from the prompt below, passes on wingspan, limb count, colour, lichen and the blunt tail. Two faults remain for reconstruction: the far hind leg stands well forward under the belly, so its thigh does not clearly join the far hip, and both legs are slender for a 70-tonne animal. The jaw flaps also still read as stiff spikes. Fix them in the same conversation, one message each:

```text
Legs: The far hind leg stands too far forward, under the belly, and its thigh does not clearly join the hip. Move it back so both thighs attach side by side at the rear hips where the tail begins, the far foot only slightly forward of the near one. Make both thighs and shins much thicker and more muscular, built to carry a 70-tonne animal like the legs of a Tyrannosaurus. Keep everything else identical.
```

```text
Jaw flaps: The skin under the jaw hangs as stiff, pointed spikes. Make them soft, ragged, leathery flaps of loose skin of uneven length that droop with gravity, like torn folds of an old tortoise's neck. Keep everything else identical.
```

```text
Create one photorealistic full-body creature model reference of a Highland Dragon for single-image 3D reconstruction. Plain neutral light-grey seamless studio background, soft even lighting, realistic organic surface finish. Depict one adult, very old 40-metre wyvern with an open wingspan of 90 metres.

Anatomy is paramount: exactly four limbs total, two hind legs and two wings. The two hind legs are a LEFT-RIGHT PAIR on one pelvis at the rear hips, exactly where the tail begins, like a Tyrannosaurus: the near leg hangs from the near side of the pelvis and the far leg from the far side, with the belly between them. From this camera angle the far leg shows below the body on the far side, its thigh clearly attached to the far hip and its foot planted further from the camera than the near foot, with grey space between the two feet. Never two legs on the same side of the body. Two enormous pterosaur-like bat wings emerge from the shoulders; they are the only front limbs. Trace each wing's bones from the shoulder through the elbow to the hooked wrist claw and the long finger spars that hold the membrane. Leave clear empty grey space under the chest, with nothing hanging from the shoulders.

Wingspan: both wings spread fully to the sides. Each wing on its own is as long as the whole dragon from nose to tail tip, so the span from wingtip to wingtip is about 2.25 times the body length and clearly much wider than the body is long.

Build: long and heavy, lean but well fed, neither fat nor starved. Deep keeled chest and hunched, heavy shoulders, then the body tapers to firm, muscular flanks like an old bull's; no ribs or hip bones show. Thick, powerful thighs. Long thick neck in a gentle arch, head held low and forward and clear of the ground. Tail nearly half the total length, held straight back in a shallow curve, tapering to a heavy BLUNT rounded tip, not a sharp point.

Head: very old, wagon-long skull, blunt and broad with a heavy rounded snout, small deep-set pale green eyes, closed mouth crowded with yellowed uneven forearm-long teeth showing past the lips. No single large pair of horns: a ragged ring of short, thick, backward-curving horns and spines frames the skull and the backs of the cheeks, chipped, broken and asymmetrical. Low worn blunt ridges along the spine, no tall spikes, no crest.

Skin: jowly neck; heavy pendulous folds of loose skin under the jaw, down the throat and along the belly, deep creases at every joint like an ancient tortoise. Only a FEW ragged flaps of torn skin hang from the jaw and throat: irregular in length and spacing, soft and leathery, with bare gaps between them. Not a continuous or evenly spaced fringe, not icicles, not spikes.

Colour: muted dull grey-green hide over the back, neck and tail, deep forest green in shadow and sea green to faded olive in light, with darker mossy patches on the neck and shoulders. Pale grey-tan throat, chest and belly ridged with deep transverse folds like a whale's throat. Bronze only as a faint warm undertone on plate edges. Matte, not shiny.

Crust: a few small clusters of hard grey-white barnacle-like growths on the spine, shoulders and jaw folds. Only three or four small, flat, irregular patches of crusty grey-green lichen on the flanks, shaped like flat crust, not leaves. Most of the hide is bare, creased green skin. Pale healed seam scars, healed punctures and a few missing plates.

Membranes: thick dark grey-green-brown leather, pleated, with raised dark veins, glowing dull red only where thin, a few ragged tears at the trailing edges and one small, paler, thinner regrown patch in one wing.

Pose and camera: neutral reference pose standing level on both hind feet like a theropod, wings extended laterally to both sides at a shallow raised angle, mouth closed. Long-lens, slightly elevated front three-quarter camera, turned just enough toward profile to read the head, body length and complete tail. Keep both wing roots and both complete hind legs visible, one on each side of the body. Wide landscape framing with at least 5 percent clear grey margin beyond both wingtips, the horns, the tail tip and the feet. One creature, subtle contact shading only. No props, text, rider, saddle, landscape, effects or watermark.
```

### Pixie

Saved as `Assets/Creatures/Model-references/pixie-model-reference.png`. The initial render passed the anatomy and framing checks. Fine scalp filaments and transparent wing membranes may need cleanup after reconstruction.

```text
Create one photorealistic full-body 3D game creature model reference for single-image image-to-3D reconstruction. Use the attached Wolf reference only for the plain neutral light-grey seamless studio background, soft even lighting and realistic organic materials. Depict one adult Pixie, a fictional 25 cm woodland creature with a slender long-limbed miniature humanoid silhouette, narrow torso and slightly oversized head. It has two arms at the shoulders and two legs at the hips, plus EXACTLY four distinct dragonfly wings. Two narrow blade-shaped wings extend left and two extend right. The upper and lower wing roots are stacked at the shoulder blades. Show four distinct tips with clear negative space between upper and lower wings on both sides. Wings are long, stiff, glass-clear with sharp fine dark reticulated veins, subtle rainbow edge sheen, and a total span about 1.5 times its standing height. Wings are transparent, but their outlines and veins remain readable.

Its skin is pale bark-grey with a hint of forest green, faintly translucent with fine veins at the wrists and temples. The torso and pelvis are smooth and featureless like a naturally formed miniature carved figure. A diffuse muted green-gold light glows just beneath the breastbone and throat with restrained bloom. Fine pale scalp filaments hang like hair. Eyes are glossy solid black from lid to lid, without whites or irises. Closed, long fine mouth seam. Each open hand has exactly four long separated digits with small hooked nails. Long prehensile feet are visible and set apart.

Neutral standing A-pose, arms angled down about 45 degrees from the torso, elbows relaxed, empty open hands with every digit distinct, legs separated and both feet planted. Use a nearly frontal view slightly above eye level, just enough of a turn to show depth while keeping both wing pairs, hands, feet and their outlines clear. Fan the two wing levels slightly apart so they form a readable cross silhouette, with four tips and no crossing over the arms. Entire creature centred with generous clear margin around every tip. Neutral light-grey seamless backdrop, soft even lighting, subtle contact shading only. Photoreal macro material detail, no props, scenery, text, scale figure, effects or watermark.
```

### Royal Dragon

Saved as `Assets/Creatures/Model-references/royal-dragon-model-reference.webp`. Fix rounds needed: wings enlarged, pose changed from wing-knuckle walking (which hid the hind legs behind the folded wings) to spread wings, legs moved from under the chest to the hips, and a leftover shoulder limb removed. Known weak spot: the far wing root overlaps the neck and horns.

Consolidated prompt. The accepted image came from several rounds in one conversation; this merges the original prompt with every fix, and has not yet been run as a single message:

```text
Create an image: a photorealistic 3D creature reference for a game model. It will be fed into an image-to-3D generator, so it must show one creature, full body, clearly readable, on a plain background.

Subject: the Royal Dragon, a massive, heavily muscled wyvern built like a predator, never fat.

Anatomy (most important, follow exactly):
- Exactly four limbs: two thick hind legs and two wings. The wings are its only front limbs, like a bat or a pterosaur; no arms and no separate front legs.
- The hind legs attach at the hips, where the tail begins, like a Tyrannosaurus or a bird: the torso balances over the hips, with the neck forward and the tail back as counterweight. Clear empty space under the chest and shoulders.
- Each wing's arm bones run clearly from the shoulder along the front edge of the wing to the clawed wrist; nothing else hangs down from the shoulder.
- Long thick neck, heavy reptilian head with a deep jaw, long heavy tail.

Appearance:
- Thick, rough, overlapping scales: deep dark crimson on the back, neck, tail and legs, blending to a dull warm gold on the throat, chest and belly. The gold is scale colour, not metal.
- A crown of thick, branching, swept-back horns, ivory at the base and darkening to smoke-black tips. Gold-coloured ridges along the brow and jaw, like a battered war helmet.
- Bright amber, intelligent eyes.
- Wing membranes warm amber near the bones, darkening to deep crimson at the edges, with visible veins.
- Chipped scales and a few pale scars.
- Feeling: ancient, heavy, powerful and proud.

Pose: stands on its two hind legs only, legs slightly apart, both feet flat and fully visible under the hips. Body level and horizontal, like a bird standing with its wings spread. Both wings fully spread straight out to the sides, membranes open, huge, with a total wingspan about two and a half times the body length, realistic enough to lift its weight. Neck extended forward in a gentle curve, head level, mouth closed. Tail extended straight back, off the ground.

Image requirements:
- Three-quarter front view from slightly above, the entire creature including both wingtips and the tail in frame.
- Plain light-grey background, soft even studio lighting, no shadows, no text, no props.
- Photorealistic, like a high-end game creature model.
```


### Full creature reference set — October 2026

The Royal Dragon reference was retained as the studio-style anchor. Birds were skipped at the user's request. Treant, Stone Giant, and Slime hubs reuse their three form references. Each image below is one representative specimen; absolute size remains defined by the Markdown. Limbs were counted visually; locally hidden roots and thin surfaces remain the reconstruction limits noted below. Consolidated prompts include corrections, but have not been rerun as single prompts.

#### Wolf

Saved as `Assets/Creatures/Model-references/wolf-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Fur and the far upper leg attachments may need manual cleanup.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Wolf, real lean long-legged canine 0.85 m at shoulder, 1.6 m nose to rump plus 0.5 m tail. Exactly FOUR walking legs attached in fore and hind pairs; broad paws, deep chest, narrow waist, heavy neck ruff. Grey/brown/charcoal fur, pale belly and leg insides, dark saddle, subtle ear wear and pale scars, yellow eyes. Standing square with all four legs slightly staggered and clearly separated, head level, bushy tail relaxed to one side clear of legs. Use a higher camera to expose the far legs.
```

#### Ancient Deer

Saved as `Assets/Creatures/Model-references/ancient-deer-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Thin antler branches, fur, and blue markings require manual reconstruction.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Ancient Deer, majestic adult tundra deer, 3 m shoulder high and 4.5 m long, large branch-shaped 3 m antler span. Exactly FOUR long cloven-hooved legs, broad split hooves, deep chest, narrow high head. White silver thick coat, pale grey guard hairs, darker joint underfur, frost in mane. Faint blue mana veins along neck and flanks, subtle blue cracks in bone-grey wind-shaped antlers, faint calm blue eyes. Square stance, four legs slightly staggered all visible, tail clear. Entire antler crown visible.
```

#### Large Buffalo

Saved as `Assets/Creatures/Model-references/large-buffalo-model-reference.png`. Fix rounds: 1. Visually checked: 4 limbs/fin appendages. Fix: Forehead is only natural shaggy fur: no bone, scale, eye-like or ornamental growth between horns. Known weak spot: Long fur partly obscures upper legs; horn surface details are fine.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Large Buffalo, monumental yak/bison-shaped bovine, 4 m shoulder height, 6 m nose to rump; exactly FOUR columnar cloven-hooved legs, shoulder hump, low head, tufted tail. Broad horns 4 m tip to tip sweep outward then up and inward crescent, weathered ridges. Long river-damp wind-tangled shaggy fur over neck chest belly legs, muted brown black ochre cream, grey muzzle, mud to knees, gentle dark eyes and wet nose. Square stance, legs staggered far pair visible, shaggy fur not concealing feet, tail clear; entire horn span framed.

Final correction incorporated: Forehead is only natural shaggy fur: no bone, scale, eye-like or ornamental growth between horns.
```

#### Young Stone Giant

Saved as `Assets/Creatures/Model-references/young-stone-giant-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Small crystal seams and finger joints may fuse.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Young Stone Giant, humanoid of living stone 5–15 metres tall. Exactly TWO arms at shoulders and TWO legs at hips, open stone hands, broad torso, block head ridged brow. Coarse grey granite legs and lower body, darker basalt arms shoulders, pale quartz chest bands. Few small blue-white mana crystals along spine and knuckles, bright heart seam slightly above torso midpoint. Upright neutral A-pose, arms 45 degrees away from torso, hands open, legs apart, body stone throughout; no held rocks.
```

#### Adult Stone Giant

Saved as `Assets/Creatures/Model-references/adult-stone-giant-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Dense shoulder/knuckle crystals and layered rock may fuse.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Adult Stone Giant, humanoid of rock 20–50 metres tall. Exactly TWO arms at broad cliff-like shoulders and TWO legs at hips, stone hands. Knobs and ridges on forearms, rough shale and quartz growths on back and shoulders, dark basalt legs, lighter stratified torso, blunt weathered block head. Plentiful large violet and blue-white crystals: spine shoulder seams, knuckle clusters, bright heart band HIGH on upper chest. Upright neutral A-pose, arms 45 degrees out, open hands clear, legs apart; crystal growths clear of joints.
```

#### Elder Stone Giant

Saved as `Assets/Creatures/Model-references/elder-stone-giant-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Terraced shelves and vegetation are likely to become solid masses.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Elder Stone Giant, 60–100 metre mountain colossus retaining exactly TWO arms and TWO legs. Arms are stepped terraced stone buttresses, legs broad pillars and shelf-like feet. Terraced slope back, crag brow, worn hollow face. Layered granite basalt shale quartz, moss alpine grass lichen wind-bent shrubs across back shoulders, light snow on highest ledges. Deep subtle violet blue-white mana seams at spine and chest, buried heart without exposed crystal core. Upright neutral A-pose with arms spread from body and both legs separated. Geological silhouette, whole growths in frame; no separate landscape.
```

#### Treant Sapling

Saved as `Assets/Creatures/Model-references/treant-sapling-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Fine branch fingers, leaf clusters and root toes are fragile.

```text

Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Wiry wooden biped 1–2 m tall, exactly TWO long flexible green-wood bough arms from top of narrow split trunk and TWO long root legs from base. Pale green-brown bark, lighter yellow split joints, leaves at head/shoulders, narrow oval knot-and-crack face with subtle sap glow; thin branch fingers and splayed root toes. Neutral A-pose upright, four limbs separated, fingers open, canopy growth distinct from arms. No held branches.
```

#### Treant Guardian

Saved as `Assets/Creatures/Model-references/treant-guardian-model-reference.png`. Fix rounds: 1. Visually checked: 4 limbs/fin appendages. Fix: Bark nearly black at roots/lower body, fading through dark charcoal brown to grey shoulders. Known weak spot: Branch fingers, root clusters and shelf fungus can fuse.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Heavy wooden biped 3–5 m tall. Exactly TWO heavy shoulder bough arms with long branch fingers and TWO root-column legs ending gripping root feet. Thick twisted split trunk resembles ribcage, low knotted-wood crown head embedded at shoulders with NO neck. Dark furrowed bark near-black roots to grey shoulders, moss shelf fungus old empty nests, subtly glowing sap in face cracks and plate seams. Neutral A-pose, long arms away from torso, legs separated, branch fingers readable.

Final correction incorporated: Bark nearly black at roots/lower body, fading through dark charcoal brown to grey shoulders.
```

#### Treant Elder

Saved as `Assets/Creatures/Model-references/treant-elder-model-reference.png`. Fix rounds: 1. Visually checked: 4 limbs/fin appendages. Fix: Zoom out enough to show the entire leafy branch crown and every twig tip with grey margin. Known weak spot: Leaf crown, hanging moss and hollow wood are difficult to reconstruct.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Ancient wooden giant 8–12 m tall, exactly TWO trunk-thick bough arms reaching knees and TWO flared root-pillar legs. Grey-brown deeply cracked bark, hollows and shelf fungi, hanging shoulder moss, crown of live branches bearing leafy canopy, deep dark facial knots with restrained sap glow. No separate animals. Neutral A-pose with limbs separated, branch crown kept clear of arms, hands open.

Final correction incorporated: Zoom out enough to show the entire leafy branch crown and every twig tip with grey margin.
```

#### Passive Slime

Saved as `Assets/Creatures/Model-references/passive-slime-model-reference.png`. Fix rounds: 0. Visually checked: 0 permanent limbs. Known weak spot: Single-image geometry cannot reproduce transparency or suspended inclusions reliably.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Small resting limbless low rounded gel dome 0.3–0.8 m wide, transparent cool blue-green gel with swallowed pebbles leaves seeds visibly SUSPENDED INSIDE. No face, no eyes, no bones, no permanent limbs, no tentacles. One simple asymmetric dome silhouette, tiny temporary gel lobes at base. Three-quarter slightly above, clear internal inclusions, empty backdrop.
```

#### Neutral Slime

Saved as `Assets/Creatures/Model-references/neutral-slime-model-reference.png`. Fix rounds: 0. Visually checked: 0 permanent limbs. Known weak spot: Transparency and swallowed debris need separate material/interior work.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Resting dense amber gel dome 2 m wide 1.5 m high, orange yellow tones, thick semi-translucent layers with slow bubbles. Swallowed bones hide scraps half-dissolved small gear suspended entirely inside, do not protrude. No face no eyes no permanent limbs. Single heavy connected silhouette, a few SHORT thick gel pseudopod lobes around base separated clearly; no arms/hands.
```

#### Aggressive Slime

Saved as `Assets/Creatures/Model-references/aggressive-slime-model-reference.png`. Fix rounds: 1. Visually checked: 0 permanent limbs. Fix: Every swallowed fragment is entirely submerged beneath continuous smooth red gel, no debris protrudes. Known weak spot: Representative temporary pseudopod shape; internal core and debris need material work.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Resting siege-scale opaque dense red gel mass, at least 3 m wide, black around darker pulsing nucleus visible only as internal shadow. Rusted metal/rib fragments embedded entirely within gel, faint localized corrosion surface haze not obscuring contour. No face eyes bones as skeleton or permanent limbs. Single connected low heavy amorphous silhouette with TWO temporary broad tree-trunk-thick gel pseudopod projections to sides, separated clear; representative resting shape.

Final correction incorporated: Every swallowed fragment is entirely submerged beneath continuous smooth red gel, no debris protrudes.
```

#### Green Goblin

Saved as `Assets/Creatures/Model-references/green-goblin-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Tattered leather, finger gaps and oversized boot openings may fuse.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Single Raider goblin humanoid, 1.4 m tall 35–45 kg. Exactly TWO wiry arms from shoulders and TWO legs from hips, long fingers, sharp shoulders, oversized ears, narrow expressive face, hunched upright silhouette. Mossy grey-brown olive skin; patched leather rope belt mismatched stolen oversized boots, worn small buckles. No held weapons shield packs or props. Neutral A-pose arms 45 degrees away open hands, legs apart; mouth closed, bare head.
```

#### Minotaur


Saved as `Assets/Creatures/Model-references/minotaur-model-reference.png`. Fix rounds: 1. Visually checked: 4 limbs/fin appendages. Fix: Both bull horns sweep outward and distinctly forward; no coiled ram-horn loops. Known weak spot: Near arm-to-torso space is narrow; claws and fur need cleanup.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Bull-headed humanoid beast 2.8 m tall 500–600 kg, exactly TWO long massive shoulder arms ending clawed hands reaching knees and TWO legs ending split impact hooves. Enormous humanoid torso, bull neck head, horns sweeping FORWARD and OUT 1.5 m span. Bare dark brown-grey scarred hide on torso/limbs; short dark fur head neck shoulders; pale ivory horns darkening tips; black claws hooves. No clothes weapons armor equipment. Closed powerful jaw, old horn chips trap scars minor mud. Neutral A-pose hands open, feet apart, usual slight hunch, avoid graphic anatomy.

Final correction incorporated: Both bull horns sweep outward and distinctly forward; no coiled ram-horn loops.
```

#### Skeleton Archer

Saved as `Assets/Creatures/Model-references/skeleton-archer-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Hollow ribcage, individual bones, armour straps and finger bones may fuse.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Humanoid skeleton 1.8 m tall slender build, exactly TWO arms TWO legs, long finger bones, exposed ribs, cracked helm small breastplate forearm guards leather scraps. Cold blue threads through spine and arms, blue glowing eye sockets. Pale long bones of fingers/shins, dark red half-congealed marrow blood staining exposed ribs spine pelvis skull, restrained static residue no spraying. Neutral A-pose open skeletal hands arms angled 45 degrees away, legs apart. OMIT bow arrows quiver and all held props to show anatomy.
```

#### Skeleton Knight

Saved as `Assets/Creatures/Model-references/skeleton-knight-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Armour hides much of the internal skeleton; chainmail and tattered tabard are fine.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Broad armored humanoid skeleton 1.8 m tall, exactly TWO arms TWO legs, yellowed bones bound by thin cold-blue magic cords glowing faintly at joints. Heavy rusted pitted scratched plate over chain and leather, faded blue tabard under breastplate, skull behind visor with faint blue socket glow. Dark red half-congealed marrow residue at skull/rib/spine/pelvis and armor gaps; long arm/leg bones paler. Neutral A-pose open hands arms 45 degrees away, legs apart. OMIT sword shield and all held props.
```

#### Paralyzing Dragon

Saved as `Assets/Creatures/Model-references/paralyzing-dragon-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Far wing root overlaps neck; thin wing membranes need cleanup.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Slim jungle WYVERN 4 m nose-to-tail, tail nearly half length, hip height 1.2 m; exactly FOUR limbs: TWO hind legs at rear hips where tail starts, TWO wing-forelimbs from shoulders, wings are ONLY front limbs like bat/pterosaur. No separate front legs arms hands; clear empty space under narrow chest. Horizontal torso like standing raptor, two feet fully visible, wings spread straight sideways 5.5 m span, whip tail extended back clear, neck forward. Layered greens yellow-brown damp black leaf mottling, thin spear-like long head slit nostrils small jaw vent pores, glassy focused eyes, no invented horn crown. Mouth closed, no gas cloud. Frame entire wings and tail.
```

#### Four-Armed Monkey

Saved as `Assets/Creatures/Model-references/four-armed-monkey-model-reference.png`. Fix rounds: 2. Visually checked: 6 limbs/fin appendages. Fix: Tail descends to floor and runs to one side at toe/ankle level, well below hands with visible background gap. Known weak spot: Tail root is partly obscured at the rump; all four hands are separate.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Small jungle primate 1 m tall, exactly SIX limbs plus prehensile 1 m tail: FOUR equal-length slim arms in TWO stacked pairs (upper pair shoulders, lower pair middle torso just below ribs) and TWO short hind legs at hips. All four arms longer than body. Dark grey-brown short fur on back limbs tail, upright cyan crown crest, magenta cheeks, yellow forearm patches and yellow V chest. Large curious eyes. Upright neutral specimen stance: upper arms angled outward/up 25 degrees, lower arms outward/down 35 degrees, all FOUR open hands distinct, TWO feet planted apart. Tail arcs to side no crossing. Higher camera.

Final correction incorporated: Tail descends to floor and runs to one side at toe/ankle level, well below hands with visible background gap.
```

#### Bamboo Spider

Saved as `Assets/Creatures/Model-references/bamboo-spider-model-reference.png`. Fix rounds: 0. Visually checked: 8 limbs/fin appendages. Known weak spot: Far leg roots overlap locally; fibrous underside and thin leg joints need cleanup.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Eight-legged spider 6 m tall, exactly EIGHT extremely long 7 m slender segmented legs, ALL attach to small forepart cephalothorax, rise steeply outward then bend down to ground; body perched HIGH at top of cage. Raised bamboo-node ring joints muted green-yellow with dark scars and fine leaf-fibre bristles. Two-part compact body forepart 1.5 m long and round abdomen slightly longer; dark lacquered green brown pale straw mottled carapace. Small low eyes under ridge, compact mouthparts NO extra pincer arms. Fringe of PALE fibrous short coiled tendrils under abdomen, soft fibres distinct from eight rigid legs. Radial spread specimen pose with 4 legs left and 4 right, every leg visible separately, camera high 30 degrees, entire tall leg tips framed.
```

#### Swamp Spider

Saved as `Assets/Creatures/Model-references/swamp-spider-model-reference.png`. Fix rounds: 1. Visually checked: 8 limbs/fin appendages. Fix: Use high oblique camera about 55 degrees and fan four legs on each side; show every root-to-tip path with gaps. Known weak spot: Small mouthparts, sensory hairs and underside organ shadows are difficult.

```text

Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Mature pale cave spider, 1.8 m high at swollen abdomen, 4 m leg span 150 kg. Exactly EIGHT ivory long segmented legs ALL attached to SMALL front cephalothorax, swollen abdomen behind, dark small gripping claws at feet. Chalk-pale bite-scarred shell sparse irregular black wet needle sensory hairs at joints back and mouthparts. Glassy mismatched eye cluster over pale mouthplates, thin underside with bruised organ/egg shadows. No hatchlings external prey or egg props. Spread all eight legs radially, FOUR left FOUR right, higher 30-degree camera, clearly separate and countable.

Final correction incorporated: Use high oblique camera about 55 degrees and fan four legs on each side; show every root-to-tip path with gaps.
```

#### Kraken

Saved as `Assets/Creatures/Model-references/kraken-model-reference.png`. Fix rounds: 0. Visually checked: 10 limbs/fin appendages (eight arms and two feeding tentacles). Known weak spot: Some radial arm roots overlap locally; sucker cavities and feeding-pad hooks need cleanup.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Colossal plated cephalopod, 20 m long mantle; exactly TEN appendages attach in a ring BELOW head/eyes: EIGHT thick 35 m sucker-and-hook arms AND TWO slimmer longer 50 m feeding tentacles tipped broad hooked pads. Two large dark eyes; central hooked beak under head. Blue-black oil-slick skin pale scars shell mineral crust plated barnacled ridges, subtle bioluminescent lines. Omit external ropes wreckage harpoons for clean anatomy. Upright mantle, all TEN appendages spread RADIAL around base like specimen star, tails curling outward without crossings, distinct two longer thin clubbed tentacles. Camera high enough to count ten attachments, entire tips framed.
```

#### Flying Leviathan

Saved as `Assets/Creatures/Model-references/flying-leviathan-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Far small fin root is partly obscured; thin wing-fin edges need cleanup.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Air-adapted whale 80 m long, 110 m wing-fin span, broad back relatively flat. Exactly FOUR separate fin appendages: TWO immense broad shoulder WING-FINS and TWO much SMALLER pectoral steering fins farther FORWARD near head, PLUS a tail ending HORIZONTAL fluke. NO legs arms horns reptilian scales. Broad blunt whale head wide mouth line, tapering whale body. Pearl grey/pale blue cloud-white back upper wing-fins, faint luminous constellation mana markings belly, embedded crystals at throat spine fin roots, subtle wind scars. Floating horizontal neutral pose, wing-fins fully extended sideways, two small forward steering fins separately spread clearly forward of wing roots, tail extended rear at slight side angle so fluke readable. Slightly elevated three-quarter front camera.
```

#### Sandworm

Saved as `Assets/Creatures/Model-references/sandworm-model-reference.png`. Fix rounds: 0. Visually checked: 0 permanent limbs. Known weak spot: Long body is foreshortened; inter-ring recesses and mouth interior need cleanup.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Colossal limbless segmented tube 150 m long and 12 m diameter, 10 m blunt head/mouth, tapering narrow tail. ZERO limbs, ZERO eyes, no horns. Overlapping sun-baked sandy tan scarred ridged armor rings, pale raw skin in inter-ring gaps. Circular mouth lined with broad grinding plates NOT needle teeth. FULL body lying in loose elongated S curve with no crossing coils, head slightly raised mouth relaxed partly open JUST enough to show grinding plates (override closed mouth). Entire extreme length and tail in frame, elevated camera, no dunes sand effects or scenery.
```

#### Mermaid

Saved as `Assets/Creatures/Model-references/mermaid-model-reference.png`. Fix rounds: 1. Visually checked: 2 limbs/fin appendages. Fix: True upper body and face humanlike, slick grey amphibious skin, pale lidless eyes, wide closed fine-toothed mouth; no reptilian facial muzzle or full-body scale covering. Known weak spot: Thin head/arm/tail fins and gill slits may fuse or thicken.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: TRUE physical form of adult Mermaid sea predator 2.5 m head to tail. Humanoid lean upper torso with exactly TWO arms, no legs no wings, joined to ONE long muscular fish tail with spread tail fin. Slick GREY skin, wide CLOSED fine-toothed mouth, pale lidless eyes, gill slits at chest sides, long curved finger claws, thin fin frills on both head sides, dull cold scales on tail. No glamour rainbow colours jewelry or shells. Nonsexual creature anatomy with smooth neutral chest plates/scales, no human sexual detail. Upright hovering neutral A-pose arms 45 degrees away, clawed hands open, tail extends down gentle single curve no coils, all fins separated.

Final correction incorporated: True upper body and face humanlike, slick grey amphibious skin, pale lidless eyes, wide closed fine-toothed mouth; no reptilian facial muzzle or full-body scale covering.
```

#### Titan Turtle

Saved as `Assets/Creatures/Model-references/titan-turtle-model-reference.png`. Fix rounds: 0. Visually checked: 4 limbs/fin appendages. Known weak spot: Far rear leg upper attachment is hidden by shell; shell vegetation is unlikely to remain distinct.

```text
Create a photorealistic high-end game-creature 3D model reference: ONE creature, full body, neutral rig-friendly pose. Use the attached Royal Dragon ONLY as an anchor for photographic rendering, plain light-grey studio background and soft even lighting; do not copy dragon anatomy or colours. Every appendage fully inside frame with 5% margin, every limb visible separately with negative space, three-quarter front view from slightly above (adjust higher for many limbs). No scenery, no people, no scale markers, no text, no weapons or external props, no hard cast shadows. Mouth closed unless mouth anatomy otherwise cannot be shown.

Subject: Colossal ancient LAND TORTOISE, 50 m tall shell 90 m long. Exactly FOUR thick columnar legs with broad feet heavy blunt toes, short tail at rear, fixed nonretractile head thick neck. NOT sea turtle no flippers. Grey-green fissured stone-like skin moss mud barnacle growths joints, dark weathered brown-green dome shell plates with earth trapped between scutes, grass shrubs tree roots and small trees covering upper shell, small rainwater basin. NO settlements buildings people props waterfall scenery. Square quadruped stance, all four legs visible with gaps beneath shell, head forward level, short tail visible off-side, elevated camera shows shell-top vegetation and both far legs.
```

### Horse — December 2026

Saved as `Assets/Creatures/Model-references/horse-model-reference.png`. Generated without a style anchor image, as a plain text-to-image run of Qwen Image 2.1 (25 steps, cfg 1, 16:9 at 1,6 megapixels), picked from three seeds. Fix rounds: 0. Visually checked: 4 legs, each with a single hoof, all separated. The prompt asked for one white sock and the accepted image shows two, which the file allows. Known weak spot: the thin lower legs and the long tail hair will need cleanup after image-to-3D.

```text
A photorealistic 3D creature reference for a game model, to be fed into an image-to-3D generator: one creature, full body, clearly readable, on a plain light-grey studio background.

Subject: a wild horse, a bay stallion, a real long-legged, deep-chested grazing horse 1,5 metres at the shoulder and 2,4 metres from nose to rump.

Anatomy: exactly four long legs in a front pair and a hind pair, each leg ending in a single solid uncloven hoof. Front legs attach under the shoulders, hind legs at the hips. Deep girth, long arched neck with a thick crest, head about 0,6 metres long with large eyes set on the sides of the head and ears pricked forward. Coarse long mane along the neck and a long hair tail of 0,75 metres.

Appearance: warm brown bay coat, black mane, black tail and black lower legs, paler muzzle and belly hair, a white blaze down the face and one white sock on the near hind leg. Short glossy summer coat with visible muscle definition. Wild, unshod, no tack. Feeling: alert, powerful, wary.

Pose: standing square on all four legs, legs slightly apart and slightly staggered so all four are clearly separated, head level, mouth closed, tail hanging relaxed and held slightly away from the hind legs.

Image requirements: three-quarter front view at about 45 degrees, camera slightly above the horse so the far legs show, the whole horse including ears, hooves and the tail tip inside the frame with a small margin. Every leg clearly visible and separate. Plain light-grey background, soft even studio lighting, no cast shadows, no ground scenery, no text, no props, no rider, no saddle, no bridle. Photorealistic rendering like a high-end game creature model.
```

### Qwen Image 2.1 replacements — December 2026

All 32 references were regenerated as plain text-to-image runs of Qwen Image 2.1 (25 steps, cfg 1, about 1,6 megapixels at the aspect ratio of the image it would replace, two seeds each, no anchor image and no fix rounds) and compared with the existing set against the creature files. The nine below beat the existing image and replaced it; the other references were kept. Prompts are as run.

#### Aggressive Slime

Saved as `Assets/Creatures/Model-references/aggressive-slime-model-reference.png`, seed 202. Fix rounds: 0. Known weak spot: The bones and rusted plates sit on the surface of the gel rather than suspended inside it.

```text
Create a photorealistic high-end game-creature 3D model reference for single-image image-to-3D reconstruction: one creature, full body, neutral resting pose, three-quarter front view from slightly above, plain light-grey studio background, soft even studio lighting, no cast shadows. Every part fully inside the frame with a 5 percent margin. No scenery, no people, no scale markers, no text, no weapons or props. Subject: an Aggressive Slime, a resting siege-scale mass of opaque, dense red gel at least 3 metres wide, low and heavy with one single connected amorphous silhouette. It has no face, no eyes, no bones and no permanent limbs. A darker nucleus pulses inside it, black around the core and visible only as an internal shadow through the gel. Exactly TWO temporary broad pseudopods, each as thick as a tree trunk, extend to the sides, clearly separated from the main mass, as a representative resting shape. Swallowed rusted metal fragments and rib bones are entirely submerged beneath continuous smooth red gel; nothing protrudes through the surface. A faint localised corrosion haze sits on the surface without obscuring the contour. Glossy wet gel surface, red at the edges deepening to black near the core. Photoreal material rendering.
```

#### Ancient Deer

Saved as `Assets/Creatures/Model-references/ancient-deer-model-reference.png`, seed 202. Fix rounds: 0. Known weak spot: The thin antler tines and the long winter coat will need cleanup after image-to-3D.

```text
Create a photorealistic high-end game-creature 3D model reference for single-image image-to-3D reconstruction: one creature, full body, neutral rig-friendly pose, three-quarter front view from slightly above, plain light-grey studio background, soft even studio lighting, no cast shadows. Every appendage fully inside the frame with a 5 percent margin and every limb visible separately with negative space. No scenery, no people, no scale markers, no text, no weapons or props. Subject: an Ancient Deer, a majestic adult tundra deer, 3 metres at the shoulder and 4,5 metres long. Anatomy: exactly FOUR long legs, each ending in one broad hoof split into two toes, deep chest, long neck and a narrow high head, a short tail clear of the legs. Both sexes carry antlers: a large branch-shaped crown of bone-grey, wind-shaped antlers spanning about 3 metres, the entire crown fully visible. Appearance: a thick white and silver coat with pale grey guard hairs, darker underfur around the joints, and frost caught in the mane. Faint blue mana veins run along the neck and flanks, subtle blue glowing cracks line the antlers, and the eyes glow a faint calm blue. Pose: standing square with all four legs slightly staggered and clearly separated, head level, mouth closed. Photoreal fur detail.
```

#### Bamboo Spider

Saved as `Assets/Creatures/Model-references/bamboo-spider-model-reference.png`, seed 202. Fix rounds: 0. Known weak spot: The eight long, thin legs are the likeliest parts to break or fuse in reconstruction.

```text
Create a photorealistic high-end game-creature 3D model reference for single-image image-to-3D reconstruction: one creature, full body, neutral rig-friendly pose, plain light-grey studio background, soft even studio lighting, no cast shadows. Every appendage fully inside the frame with a 5 percent margin and every limb visible separately with negative space. No scenery, no people, no scale markers, no text, no weapons or props. Subject: a Bamboo Spider, 6 metres tall. Anatomy: exactly EIGHT extremely long, slender, segmented legs of about 7 metres each, ALL attached to the small forepart (cephalothorax) of the body. They rise steeply outward and then bend down to the ground, so the body is perched HIGH at the top of a tall cage of legs. Raised ring joints like bamboo nodes, muted green-yellow with dark scars and fine leaf-fibre bristles. The body is two compact parts: a forepart about 1,5 metres long and a round abdomen slightly longer, in dark lacquered green and brown mottled with pale straw. Small eyes set low under a forward ridge, compact precise mouthparts, NO extra pincer arms. A fringe of pale fibrous tendrils, each as thick as an arm and several metres long, hangs coiled under the abdomen, soft fibres distinct from the eight rigid legs. Pose: radial specimen spread, four legs to the left and four to the right, every leg visible separately from root to tip with gaps, camera high at about 30 degrees above, the entire tall leg tips in frame. Photoreal.
```

#### Golden Goblin — Gleaner

Saved as `Assets/Creatures/Model-references/golden-goblin-model-reference.png`, seed 202. Fix rounds: 0. Known weak spot: The flaking paint is surface detail that image-to-3D will flatten into the texture.

```text
Create ONE photorealistic high-end fantasy game-creature model reference for single-image image-to-3D reconstruction, full body, neutral standing A-pose, three-quarter front view at about 30 degrees, slightly above. Plain light-grey seamless studio background with no colour cast, soft even lighting, no cast shadows, subtle contact shading only. Entire figure centred with at least 8 percent clear margin around ear tips, fingertips and toes. No scenery, treasure, people, scale markers, text, weapons or props. Subject: an adult Golden Goblin Gleaner, a pale emaciated cave scavenger 1,40 metres tall and 25 to 32 kilograms. Anatomy: exactly TWO arms from the shoulders and exactly TWO legs from the pelvis, no extra appendages, each arm tracing shoulder, elbow, wrist and a long-fingered hand, each leg tracing hip, knee, ankle and a long-toed bare foot. Skeleton-thin limbs, protruding knuckles, visible ribs, a slightly distended lower belly, and a permanent stoop with rounded upper back and head carried low and forward, still standing with both feet flat and knees softly bent, not crouching. Large pointed ears, huge dark wet eyes, narrow sunken face, closed wide mouth. Skin: sickly pale white, almost translucent, with a cold grey-blue undertone and clearly visible fine blue veins at temples, wrists and chest; not beige, not pink. Gold is only surface paint: gritty pyrite and mica flakes in greasy tallow as streaks, handprints and daubs with cracked flaking edges and small metallic glints, matte overall, majority of pale skin still visible. A short ragged cloth wrap at the hips; cheap brass buttons, buckles and glass scraps on cords at neck, wrists and ears. Pose: arms out and down about 45 degrees, elbows nearly straight, both hands empty and open with five fanned fingers, palms slightly toward the camera, legs shoulder-width apart, clear gaps along every limb. Photoreal.
```

#### Highland Dragon

Saved as `Assets/Creatures/Model-references/highland-dragon-model-reference-v6.png`, seed 101. Fix rounds: 0. Known weak spot: The mouth is slightly open, against the pose rule, and the torn wing membranes will come out as holes or slabs.

```text
Create one photorealistic full-body creature model reference of a Highland Dragon for single-image 3D reconstruction. Plain light-grey seamless studio background, soft even lighting, no cast shadows. One adult, very old 40-metre wyvern with an open wingspan of 90 metres. Anatomy is paramount: exactly four limbs, two hind legs and two wings. The two thick hind legs are a left-right pair on one pelvis at the rear hips where the tail begins, like a Tyrannosaurus: the near leg hangs from the near side of the pelvis and the far leg from the far side, with the belly between them, both thighs clearly attached to their hips, much thicker and more muscular than a lizard's, built to carry 70 tonnes. Two enormous pterosaur-like bat wings emerge from the shoulders as the only front limbs, their bones running from the shoulder through the elbow to a hooked wrist claw and long finger spars. Clear empty space under the chest. Both wings spread fully to the sides, each as long as the whole dragon, a span of about 2,25 times the body length. Build: long and heavy, lean but well fed, deep keeled chest, hunched shoulders, firm tapering flanks, no ribs or hip bones showing; long thick neck in a gentle arch, head low and forward; tail nearly half the body length ending in a blunt rounded tip. Head: blunt, broad, wagon-long skull, small deep-set pale green eyes, closed mouth with uneven yellowed teeth showing, a ragged ring of short chipped backward-curving horns, low worn ridges on the spine, no crest. Skin: jowly neck with heavy folds under the jaw, throat and belly, and only a few soft, ragged, leathery flaps of uneven length hanging from the jaw. Colour: muted dull grey-green hide, deep green in shadow and faded olive in light, pale grey-tan pleated belly, a few small grey-white barnacle-like clusters, only three or four small flat lichen patches, healed scars. Membranes thick dark grey-green-brown with raised veins and a few ragged tears. Pose: standing level on both hind feet, mouth closed, long-lens slightly elevated three-quarter view with at least 5 percent margin beyond every tip. Matte, photoreal.
```

#### Red Deer

Saved as `Assets/Creatures/Model-references/red-deer-model-reference.png`, seed 101. Fix rounds: 0. Known weak spot: The antler tines are thin and close together.

```text
A photorealistic 3D creature reference for a game model, to be fed into an image-to-3D generator: one creature, full body, clearly readable, on a plain light-grey studio background with soft even studio lighting and no cast shadows. Subject: a Red Deer stag, a real long-legged, deep-chested woodland deer 1,25 metres at the shoulder and about 2 metres from nose to rump, with a short 0,15 metre tail. Anatomy: exactly four long legs in a front pair and a hind pair, each ending in a narrow two-toed cloven hoof; front legs under the shoulders, hind legs at the hips. A slim neck, a fine head, and large mobile ears pricked outward. Antlers: hard, bone-brown, up to six points on each side, a span of about 0,9 metres, all tines clearly separated, with a shaggy darker mane on the neck. Appearance: warm reddish-brown summer coat over back, flanks and neck, shading to pale buff on the belly and inside the legs, a cream patch on the rump, dark nose and eyes, short glossy hair with visible muscle definition. Feeling: alert, graceful, wary. Pose: standing square on all four legs, legs slightly apart and slightly staggered so all four are clearly separated, head level and slightly raised, mouth closed, tail visible. Three-quarter front view at about 45 degrees, camera slightly above the animal so the far legs show, the whole deer including antler tips, hooves and tail inside the frame with a small margin. No scenery, no people, no scale markers, no text, no props. Photorealistic, like a high-end game creature model.
```

#### Red Goblin — Grunt

Saved as `Assets/Creatures/Model-references/red-goblin-model-reference.png`, seed 202. Fix rounds: 0. Known weak spot: The ears are smaller than the file's oversized goblin ears.

```text
A photorealistic 3D creature reference for a game model, to be fed into an image-to-3D generator: one creature, full body, clearly readable, on a plain light-grey studio background with soft even studio lighting and no cast shadows. This is a humanoid creature, not an animal. Subject: an adult Red Goblin Grunt, a war goblin with the proportions of an adult human soldier, 1,8 metres tall and 78 kilograms. Proportions: about 7,5 heads tall, a normal-sized head on a full-length torso and long legs, like a man-at-arms; only the oversized pointed ears, narrow angular jaw, slightly long arms and large hands mark it as a goblin. Build: fit soldier, square shoulders, solid chest, strong forearms, normal neck and waist; not wiry, not hulking. Anatomy: exactly two arms at the shoulders and two legs at the hips, four limbs in total, five clearly separated fingers on each open empty hand, no horns, tail or wings. Appearance: matte brick-red skin fading to dark rust on the back, shoulders and scalp, paler warm red on the chest and inner arms, pale healed scar lines, small deep-set yellow eyes, coarse black hair in a single topknot, a closed mouth and a severe, narrow, angular face. Armour: forge-blackened mismatched scrap-iron plates riveted on leather, covering the chest and stomach, spiked shoulder guards, a plated leather hip skirt, bracers and greaves, and heavy hobnailed leather boots fitted to the feet, capped with scrap plate at toe and shin, not oversized. No helmet, no weapon, no shield. Pose: neutral A-pose with a slight forward lean, both arms angled about 45 degrees away from the body, nearly straight elbows, open hands with fingers fanned apart, legs shoulder-width apart, both boots flat and separated. Three-quarter front view at about 30 degrees, camera slightly above, the whole figure including topknot, spike tips, fingers and boots inside the frame with a margin of at least 5 percent. No scenery, no people, no text, no props. Photoreal skin pores, hammered iron and leather stitching, like a high-end game asset.
```

#### Skeleton Archer

Saved as `Assets/Creatures/Model-references/skeleton-archer-model-reference.png`, seed 101. Fix rounds: 0. Known weak spot: The open ribcage and thin bones are hard for a single-view generator.

```text
A photorealistic 3D creature reference for a game model, to be fed into an image-to-3D generator: one creature, full body, clearly readable, on a plain light-grey studio background with soft even studio lighting and no cast shadows. This is a humanoid creature. Subject: a Skeleton Archer, an undead humanoid skeleton 1,8 metres tall with a slender build. Anatomy: exactly two arms and two legs, four limbs in total, with long finger bones on open skeletal hands, exposed ribs, spine and pelvis, and shoulders pulled slightly back. Armour is partial: a cracked helm, a small breastplate, forearm guards and scraps of leather. Appearance: pale yellowed long bones of the fingers and shins; cold blue magic threads through the spine and arms and glow in the eye sockets. Dark red, half-congealed blood stains the exposed ribs, spine, pelvis and skull, with a restrained static residue and no spraying. Feeling: fragile, wrong, hollow. Pose: neutral A-pose, arms angled down about 45 degrees away from the body with open empty hands and separate bones, legs slightly apart, both feet flat and visible. No bow, no arrows, no quiver and no held props, so the anatomy is clear. Three-quarter front view at about 45 degrees, camera slightly above, the whole figure including the helm, fingers and feet inside the frame with a small margin. No scenery, no people, no scale markers, no text. Photorealistic bone, rusted metal and worn leather, like a high-end game creature model.
```

#### Treant Sapling

Saved as `Assets/Creatures/Model-references/treant-sapling-model-reference.png`, seed 101. Fix rounds: 0. Known weak spot: The root-toes and twig fingers are thin and splayed.

```text
A photorealistic 3D creature reference for a game model, to be fed into an image-to-3D generator: one creature, full body, clearly readable, on a plain light-grey studio background with soft even studio lighting and no cast shadows. Subject: a Treant Sapling, a wiry wooden biped 1 to 2 metres tall, made entirely of living wood. Anatomy: exactly two long flexible green-wood bough arms growing from the top of a narrow split trunk torso, and exactly two long root legs growing from the base, four limbs total. Thin branch-fingers on each hand, splayed root-toes on each foot. The head is a narrow oval of knots and cracks with a faint amber sap glow in the cracks of the face. Clusters of leaves grow from the head and shoulders like loose hair, kept clear of the arms. Appearance: fresh pale green-brown bark, lighter yellow wood showing where the bark splits at the joints; a face made of bark cracks and knots, never carved or painted; no held branches, no props. Feeling: quick, watchful, young. Pose: neutral A-pose, standing upright, arms angled down about 45 degrees away from the trunk with branch-fingers open and distinct, legs slightly apart, root feet planted, all four limbs separated with background gaps between them. Image requirements: three-quarter front view at about 45 degrees, camera slightly above, every leaf tip, finger and root-toe inside the frame with at least a 5 percent margin. No scenery, no ground, no people, no scale markers, no text. Photorealistic rendering like a high-end game creature model.
```

### Mermaid — charmed appearance revision

Saved as `Assets/Creatures/Model-references/mermaid-model-reference-v2.png` and now embedded in the Mermaid entry. This supersedes the earlier accepted reference for the displayed model image: the user requested the beautiful feminine glamour appearance, not the grey predatory true form. Generation used the Wolf only as a neutral studio-render anchor to avoid reptilian surface drift. Fix rounds after regeneration: 0. Visually checked: two arms, one fish tail, no legs or wings, every tip in frame. Known weak spots: long hair overlaps the far shoulder/upper arm; thin tail fins and attached pearl strands may fuse in image-to-3D reconstruction.

```text
Create a photorealistic high-end game model reference of ONE Mermaid in her CHARMED / GLAMOUR appearance, as seen by an enchanted observer. This appearance is an idealized BEAUTIFUL ADULT WOMAN with a fish tail. Use the attached Wolf reference ONLY for plain light-grey studio backdrop, soft even lighting and realistic surface quality; do not borrow its subject or anatomy.

Anatomy: ordinary human-sized FEMALE upper body with a clearly feminine human face, graceful natural proportions, soft shoulders and slender arms. Exactly TWO human arms at shoulders, open human hands. One long muscular fish tail replaces the entire lower body, ending in a broad elegant spread fish fin. NO legs, no wings, no masculine bodybuilder torso, no reptile head, no monstrous claws or facial spines. Total head-to-tail-fin length approximately 2.5 metres.

Appearance from the document: beautiful adult woman's face, long DARK hair, luminous healthy human skin, rainbow-bright iridescent fish scales catching light beautifully. Small pearl strings and a small crown of natural shells sit in the hair; pearls at the throat. Keep attached adornments delicate. Hair flows behind shoulders leaving both arms and the torso silhouette clear. A modest seamless covering of iridescent scales over the chest, tasteful nonsexual fantasy concept art; exposed arms and shoulders are smooth luminous human skin. Tail scales shimmer across the rainbow naturally, rich aquatic iridescence rather than metal armour. Gentle inviting expression, mouth closed, elegant feminine beauty. She should look entirely beautiful and human above the tail to an enchanted viewer, with no hint of the grey predatory true form.

Pose: upright hovering neutral A-pose, both arms angled down about 40 degrees away from body, open hands fully visible and separate. Tail extends down into a single gentle side curve, no coils, fin fully spread. Entire body, hair, fingers and every fin tip inside frame with 5% plain margin. Three-quarter front view about 35–45 degrees, camera just slightly above. ONE standalone subject, no water, rock, scenery, other characters, text, border or harsh cast shadow. Photorealistic human skin, individual dark hairs, nacre pearls and detailed rainbow fish scales; high-end realistic game creature render.
```

### Mermaid — feminine uncharmed form

Saved as `Assets/Creatures/Model-references/mermaid-model-reference-v3.png`, embedded alongside the approved charmed version. The approved charmed image anchored the feminine face and proportions; the old rejected true-form design was not reused. One visual correction widened the fine-toothed mouth. An initial generation was rejected by the image safety system, then regenerated with an opaque grey torso wrap; the wrap is presentation coverage, not a change to the canonical physical description. Visually checked: two arms, one fish tail, no legs or wings, separated hands, all tips in frame. Known weak spots: far head-frill root and shoulder overlap dark hair; fine claws and thin fins may fuse, and the wrap hides part of the chest-side gills.

Consolidated prompt (includes the mouth correction; not rerun as one prompt):

```text
Generate one full-body photorealistic game-creature reference of an ADULT FEMALE MERMAID in her uncharmed true form. Use the attached Mermaid ONLY as a reference for the feminine face proportions, slim shoulders, silhouette, neutral arm pose, long fish-tail shape, plain grey backdrop and studio lighting. Change the appearance to an eerie aquatic predator. The character is fully clothed across the torso: an opaque, plain matte-grey sleeveless fitted wrap covers from the collarbones continuously through the waist, without cutouts, sheer fabric, cleavage or bare abdomen. This is a practical neutral creature modelling reference.

Anatomy: lean humanlike upper body with a feminine face and narrow natural shoulders, exactly TWO arms with open hands and long curved dark finger claws, ONE muscular fish tail ending in a spread fin. No legs or wings. No bodybuilder musculature or masculine jaw, no reptilian muzzle.

True appearance: smooth slick cold GREY skin on face and arms. Humanlike feminine facial structure, subtly wide mouth with rows of fine sharp teeth just visible at slightly parted lips, pale lidless grey-white eyes, cold watchful expression. A thin translucent grey fin frill spreads from each side of the head. Damp long dark hair swept back clear of both frills and shoulders. Small gill slits visible on either flank just below the arms at the edge of the wrap. The tail has dull cold grey-blue scales, a pale underside and strong swimming mass. No rainbow sheen or gold. Remove the pearls, shell crown and jewelry.

Maintain the upright neutral hovering A-pose, arms down/out at about 40 degrees with fingers separate, tail extended down and then a gentle side curve, all fins and claws fully visible within frame. Entire subject with small margin, three-quarter front view slightly above. Plain light-grey seamless studio background, even soft light, realistic wet skin and dull fish scales, high-end game render. No scenery, water, props, text, other characters, harsh shadows.

Mouth refinement: widen the mouth horizontally to about one and a half times its ordinary human width, extending its corners subtly toward the cheeks. A cold predatory slit just parted to show many tiny fine pointed teeth; retain feminine cheeks, chin and nose. No large fangs or smile.
```

### Mermaid — frightening uncharmed revision

Saved as `Assets/Creatures/Model-references/mermaid-model-reference-v4.png`. Replaces v3 in the Mermaid entry; the approved charmed v2 stays alongside it. The user found v3 too beautiful and human, so one redesign transformed the head and upper-body surfaces into an inhuman aquatic predator while retaining lean feminine proportions: large pale lidless eyes, reduced nose, broad fine-toothed jaw, mottled slick grey skin, prominent chest-side gills, head frills and long curved claws. Fix rounds: one upper-body redesign; no further corrections. Visually checked: two arms, one fish tail, no legs or wings, separated hands and all tips inside frame. Known weak spots: the far head-frill root partly overlaps the head; hair, thin fins, teeth and claws may fuse. The opaque torso wrap remains presentation coverage rather than a change to the creature's canonical description.

Final prompt:

```text
Redesign the UPPER BODY AND HEAD of this uncharmed Mermaid into a frightening, unmistakably INHUMAN deep-sea predator. The current image still looks like a beautiful woman in grey makeup; completely replace that pretty human face and healthy-looking skin. Keep the lower fish tail, overall full-body framing, neutral separated-arm reference pose, studio lighting and grey background identical. This species is female, so retain a SLENDER narrow-shouldered female skeletal silhouette, but beauty is gone. No masculine bodybuilder anatomy.

Upper form: gaunt, forward-reaching neck; lean sinewy arms and narrow torso; slippery cold grey amphibious skin with mottled slate undertones, pallid marbling and visible fine dark veins. Angular sunken cheek hollows and an eerie almost-fish skull. Humanlike underlying upper-body skeleton, visibly alien surfaces and proportions. The torso remains fully covered by a plain opaque dark-grey practical wrap from collarbones to waist, with no cleavage, bare abdomen or transparent material. No elegant dress styling or jewellery.

Face is the key: TWO large milky PALE LIDLESS fishlike eyes set in raw-looking but intact socket rims, absolutely no eyelashes, eyelids, makeup or attractive eyebrows. A flattened reduced nose with small breathing slits rather than a lovely human nose. An unnaturally WIDE horizontal jaw opening across almost the entire lower face, corners extending toward ears; thin barely-there lips, dense rows of very fine needlelike teeth clearly visible in the slightly OPEN mouth. Hungry animal expression, no smile, no large vampire fangs. A small narrow chin beneath the terrifying wide mouth, sunken facial planes; not a male humanoid, not a glamorous vampire or elf, not a reptile snout. No blood, open wounds or gore.

Thin translucent grey fin FRILLS flare from BOTH SIDES of the head, ragged weathered edges and visible cartilage spokes. Replace the styled lush hair with only sparse stringy wet DARK strands swept backwards, exposing the head and fin roots. Multiple pronounced dark GILL SLITS along each side of the ribcage beneath the arms, very clearly readable beside the opaque wrap. Hands: long slender segmented-looking fingers tipped in long curved BLACK CLAWS, all fingers separated, two hands only. The grey scaled tail stays dull and strong, no rainbow colour.

ONE complete adult creature, exactly TWO arms and ONE fish tail, no legs or wings. Photorealistic horror game creature reference, neutral A-pose with every claw and fin tip inside frame and margin. Keep the tail shape, fin spread, background, camera and full-body composition from the input. The result should feel like an alien aquatic hunter whose beautiful appearance was an illusion, rather than a human actress with accessories.
```

### Mermaid — gill anatomy correction

Saved as `Assets/Creatures/Model-references/mermaid-model-reference-v5.png`, replacing v4 in the Mermaid entry beside charmed v2. Fix rounds for this revision: two. The first soft-flap edit still looked like stacked ribs; restoring continuous flank skin and using a compact bank of four narrow near-vertical curved shark-like slits removed the exposed-rib reading. Visually checked: two arms, one fish tail, no legs or wings, all tips in frame, visible gills set into intact grey skin. Known weak spots: the far-side gills and head-frill root are partly occluded; gill recesses, fine claws and fin membranes may need manual reconstruction.

Consolidated prompt, preserving the v4 design with the final gill correction (not rerun as a single prompt):

```text
Redesign the UPPER BODY AND HEAD of this uncharmed Mermaid into a frightening, unmistakably INHUMAN deep-sea predator. The current image still looks like a beautiful woman in grey makeup; completely replace that pretty human face and healthy-looking skin. Keep the lower fish tail, overall full-body framing, neutral separated-arm reference pose, studio lighting and grey background identical. This species is female, so retain a SLENDER narrow-shouldered female skeletal silhouette, but beauty is gone. No masculine bodybuilder anatomy.

Upper form: gaunt, forward-reaching neck; lean sinewy arms and narrow torso; slippery cold grey amphibious skin with mottled slate undertones, pallid marbling and visible fine dark veins. Angular sunken cheek hollows and an eerie almost-fish skull. Humanlike underlying upper-body skeleton, visibly alien surfaces and proportions. The torso remains fully covered by a plain opaque dark-grey practical wrap from collarbones to waist, with no cleavage, bare abdomen or transparent material. No elegant dress styling or jewellery.

Face is the key: TWO large milky PALE LIDLESS fishlike eyes set in raw-looking but intact socket rims, absolutely no eyelashes, eyelids, makeup or attractive eyebrows. A flattened reduced nose with small breathing slits rather than a lovely human nose. An unnaturally WIDE horizontal jaw opening across almost the entire lower face, corners extending toward ears; thin barely-there lips, dense rows of very fine needlelike teeth clearly visible in the slightly OPEN mouth. Hungry animal expression, no smile, no large vampire fangs. A small narrow chin beneath the terrifying wide mouth, sunken facial planes; not a male humanoid, not a glamorous vampire or elf, not a reptile snout. No blood, open wounds or gore.

Thin translucent grey fin FRILLS flare from BOTH SIDES of the head, ragged weathered edges and visible cartilage spokes. Replace the styled lush hair with only sparse stringy wet DARK strands swept backwards, exposing the head and fin roots. Multiple pronounced dark GILL SLITS along each side of the ribcage beneath the arms, very clearly readable beside the opaque wrap. Hands: long slender segmented-looking fingers tipped in long curved BLACK CLAWS, all fingers separated, two hands only. The grey scaled tail stays dull and strong, no rainbow colour.

ONE complete adult creature, exactly TWO arms and ONE fish tail, no legs or wings. Photorealistic horror game creature reference, neutral A-pose with every claw and fin tip inside frame and margin. Keep the tail shape, fin spread, background, camera and full-body composition from the input. The result should feel like an alien aquatic hunter whose beautiful appearance was an illusion, rather than a human actress with accessories.

Final gill anatomy: override any rib-like treatment with SOLID smooth grey flanks and a compact bank of four slender near-vertical crescent-shaped gill slits on each upper flank below the arm, arranged side by side rather than stacked down the torso. Narrow supple skin lips, flat continuous skin between slits, no white bars, raised ribs, exposed skeleton or large holes. Keep the lower flank intact. Keep every other part identical.
```


### Goblin model-reference refresh — 10 October 2026 (historical; superseded below)

One representative of each goblin people: Raider, Grunt and Gleaner. Built-in image generation; no correction rounds after the initial generation. The previous Green Goblin anchored studio presentation only; the Wolf anchored Red and Golden presentation only. All three were visually checked for two arms, two legs, separated limbs, complete framing and a plain background. Absolute size remains defined by the creature Markdown.

#### Green Goblin — Raider

Saved as `Assets/Creatures/Model-references/green-goblin-model-reference.png`. Fix rounds: 0. Known weak spots: Finger tips and layered leather edges may fuse; the shoulder plate covers part of the upper arm attachment.

Consolidated prompt:

```text
Create ONE photorealistic high-end game creature MODEL REFERENCE, full body, neutral rig-friendly pose, intended for single-image image-to-3D reconstruction.
Input image role: attached old goblin model reference is ONLY a studio lighting, background and photographic material finish anchor. Build anatomy and colours freshly from the written description below. Especially replace its tan/brown skin with unmistakable dull OLIVE GREEN.

Subject: adult Green Goblin, representative Raider, hunched wiry humanoid 1.40 metres tall, 35–45 kilograms.
Anatomy most important: exactly TWO arms attached at sharp shoulders, TWO legs at hips, four limbs total. Lean wiry long arms and legs, long fingers with five distinctly separated digits per hand, oversized pointed ears, narrow restless suspicious face, angular shoulders. A compact lightly hunched upright body, neck subtly forward; not muscular bodybuilder, not dwarf. Natural humanoid joints, clear gaps between arms and ribcage and between both legs. No horns, no wings, no tail.
Appearance: dull olive-green skin, darker mossy green-brown on back and outer shoulders, muted paler olive inside arms and abdomen. Realistic pores, subtle dirt, uneven pigmentation. Face should remain a narrow cunning goblin, pronounced ear cartilage and nose, closed mouth. Sparse unkempt hair. Raider clothing: patched fitted leather shoulder protection, sparse worn leather chest straps leaving substantial green torso visible, rope belt with a few mismatched stolen buckles, short ragged cloth/leather hip covering and mismatched oversized stolen boots. One small battered hammered-pot armour plate secured to a shoulder; do not obscure elbow or shoulder attachment. Attached clothing only, no loose scavenged objects.
Pose: neutral A-pose, both arms angled down about 45 degrees OUT from torso, elbows gently straight, EMPTY open hands, fingers spaced. Legs slightly apart, both boots flat visible separately. Retain species' mild hunch but no deep crouch, gesture, action or held weapon.
Camera and presentation: three-quarter front view roughly 30–40 degrees, camera slightly above, sufficient separation to see both complete arms, both hands and both legs. All ear tips, fingers and boots inside frame with 5% margin. Plain LIGHT GREY seamless studio background, very soft even neutral lighting, no strong cast shadow, no scenery, text, labels, scale silhouette, border, books, weapons or shields. Photorealistic detailed skin, worn real leather and fabric, realistic high-end game model; never ink illustration, cartoon or metallic statue. ONE creature only.
```

#### Red Goblin — Grunt

Saved as `Assets/Creatures/Model-references/red-goblin-model-reference.png`. Fix rounds: 0. Known weak spots: Overlapping scrap plates, shoulder spikes and knuckle guards may merge into solid geometry; armour conceals some underlying anatomy.

Consolidated prompt:

```text
Create ONE photorealistic high-end game creature MODEL REFERENCE, full body, neutral rig-friendly pose, intended for single-image image-to-3D reconstruction. This is a NEW humanoid creature, not the animal in the reference.
Input image role: attached wolf is ONLY a studio finish anchor: plain light-grey seamless background, soft even neutral lighting, realistic photographic material detail. Do not borrow wolf anatomy, fur or posture.

Subject: adult RED GOBLIN GRUNT, a heavily muscular human-sized war goblin, 1.75–1.85 metres tall, 85–110 kilograms, NOT a small green goblin.
Anatomy: exactly TWO humanoid arms at shoulders and TWO legs at hips, four limbs total. Thick neck, deep chest, very heavy shoulders, long powerful arms, large hands and muscular forearms. Slight forward lean, otherwise upright balanced neutral pose. Narrow goblin jaw and oversized POINTED EARS, not a broad tusked orc head. Five distinct separated fingers on each empty open hand. Both complete legs, feet and hands clearly visible with negative space between limbs and torso. No horns, tail, wings or extra appendages.
Appearance: matte BRICK RED to DARK RUST skin, deeper on upper shoulders scalp and back, paler warm rust-red on chest and inner arms, pale old healed scar lines. Small deep-set YELLOW eyes, coarse BLACK hair in a single TOPKNOT. Narrow angular face, closed mouth, severe expression. Armour: forge-blackened mismatched scrap iron overlapping jagged plates riveted onto worn leather, shoulder spikes and small knuckle plates, made from stolen pots cart fittings broken blades and battlefield helmets. Functional crude armour rather than polished fantasy knight plate. Keep neck and face exposed, substantial red upper arms and forearms visible, clear joint articulation. Compact scrap shoulder guards, open neckline, riveted torso plates and leather straps, short plated leather hip skirt, separated arm bracers and greaves; complete foot coverings. Helmet left off to reveal facial anatomy. No shield or held weapon.
Pose: neutral A-pose, both arms angled down about 45 degrees away from body, straight relaxed elbows, EMPTY open hands with separated fingers, palms slightly forward. Legs slightly apart, feet flat, slight species forward lean without action or deep crouch. Nothing crossing in front of torso.
Camera: three-quarter front view about 35 degrees, slightly above, entire figure including topknot shoulder spike tips fingers and toes in frame with 5% margin. Frame closely enough that limb joints and face are readable. Plain light-grey seamless background, soft even studio illumination, minimal contact shading and no strong cast shadows. No text, labels, human scale marker, scenery, pedestal, props, weapon, shield, blood, book, logo or watermark. ONE character only, realistic skin pores and scars, hammered black iron, leather stitching, high-end photoreal game asset render, no cartoon or illustration.
```

#### Golden Goblin — Gleaner

Saved as `Assets/Creatures/Model-references/golden-goblin-model-reference.png`. Fix rounds: 0. Known weak spots: Thin fingers, toes, ear edges and attached trinket cords may fuse. Gold paint should be reconstructed as a surface material rather than raised armour.

Consolidated prompt:

```text
Create ONE photorealistic high-end game creature MODEL REFERENCE, full body, neutral rig-friendly pose, for single-image image-to-3D reconstruction. NEW HUMANOID creature, not the animal in attached reference.
Input image role: attached wolf is ONLY an anchor for photographic finish, soft even neutral studio light, and plain LIGHT GREY background. Do not copy its anatomy, fur, colours or posture.

Subject: adult GOLDEN GOBLIN GLEANER, pale emaciated cave scavenger with flaking gold paint. 1.40 metres tall, 25–32 kilograms, far thinner than a Green Goblin; NOT a bloated king, muscular goblin, solid-gold statue or armoured warrior.
Anatomy most important: exactly TWO arms at narrow shoulders and TWO legs at hips. Starved-looking even when healthy, clearly visible ribs and knuckles, thin sticklike limbs, slightly distended belly, spine curving into a permanent mild STOOP. Long grasping fingers and toes, five clearly separated fingers per empty hand, long mobile pointed ears. Huge DARK WET EYES with dilated pupils. Wide mouth, SMALL crowded teeth mostly concealed by closed lips. Narrow gaunt face with sunken cheeks. Humanoid skeleton with very light lean physique, clear limb attachment and negative space around arms and between legs. No horns, wings, tail or extra limbs.
Skin and materials: base skin SICKLY PALE WHITE, almost translucent, with delicate BLUE VEINS visible at temples, wrists and chest. GOLD IS ONLY PAINT applied ON TOP OF PALE SKIN. Separate irregular streaks, handprints and daubs of dull flaking metallic pyrite/mica gold mixed into greasy tallow; edges visibly cracked and worn. Large areas of bare pale-white skin remain visible on face, chest, forearms and thighs, worn pale patches at elbows and knees. Make gold look like thin gritty paint on living skin, never a smooth gold metal body. Small sparse attached cords around neck and wrists with buttons, brass buckles, a few coins, polished nails and small mirror/glass fragments; irregular scavenged trinkets, not luxurious heavy chains. Small simple earrings of shiny junk. Clothing minimal ragged cloth/leather shorts or an opaque short loincloth covering groin completely; bare torso, bare long-fingered hands, bare grasping feet. Nothing held in hands, no scavenger bag or detached objects.
Pose: neutral upright A-pose while retaining modest species stoop, not all-fours or deep crouch. Both arms extend out/down about 45 degrees away from narrow torso, relaxed elbows, both EMPTY hands OPEN with separated fingers. Legs slightly apart, knees only softly bent, feet flat with long toes visible. All four limbs clearly separated, nothing crosses body.
Camera: three-quarter front about 30–35 degrees from slightly above, entire head ears fingertips toes in frame with 5% margin, closely framed for anatomical readability. Plain light-grey seamless backdrop, very soft even neutral illumination; subtle contact shading only, no strong cast shadows, no torch scene, cave, treasure heap, other character, scale silhouette, border, title, labels, weapons, throne or props. Realistic pale translucent skin, fine veins, ragged cloth and granular flaky gold paint, like a high-end photorealistic horror-fantasy game model. Closed mouth, neutral watchful expression, no gore. ONE full creature only.
```

### Goblin model-reference refresh — corrected 10 October 2026

These references supersede the earlier goblin refresh. One representative per species: Raider, Grunt and Gleaner. Built-in image generation from current Markdown; the existing Green Goblin anchored studio presentation only, then its corrected render anchored the Red and Golden references. Every accepted image was visually checked for two arms, two legs, correct attachments, separated open hands, full framing and a plain background. Absolute sizes remain defined by the creature files. The consolidated prompts include the framing and hand corrections, and have not been rerun as single prompts.

#### Green Goblin — Raider

Saved as `Assets/Creatures/Model-references/green-goblin-model-reference.png`. Fix rounds: 2. Hands opened and fingers separated; framing expanded. Known weak spots: Fine fingers and layered leather edges may fuse; the small shoulder plate conceals part of the shoulder surface.

Consolidated prompt:

```text
Create ONE photorealistic high-end game creature MODEL REFERENCE, full body, for single-image image-to-3D reconstruction.
Input image role: use attached old goblin ONLY for light-grey studio background, soft even light and photographic material finish. The NEW body and pose must follow the text below; do not copy the old skeletal build or clawing hands.

Subject: adult GREEN GOBLIN RAIDER, 1.40 metres tall and 40–50 kg. Compact, lean but SOLID and firm, tough ropy muscle over upper arms, forearms, thighs and calves, solid trunk with flesh covering ribs and sternum. Not starved, no exposed rib cage, not bulky bodybuilder.
Anatomy: exactly TWO humanoid ARMS attached at shoulders and TWO LEGS attached at pelvis. Arms end in open hands; legs end in feet in boots. Natural separate shoulder/elbow/wrist and hip/knee/ankle joints. Long fingers, five clearly separated fingers per hand. Oversized pointed ears, sharp shoulders, narrow angular suspicious goblin face, sparse messy hair. Retain a MILD upper-back hunch and forward neck while standing upright in a neutral pose. No horns, tail or wings.
Skin: unmistakable dull OLIVE GREEN, deeper mossy green-brown shoulders and back, muted paler olive inner arms and abdomen, realistic pores and subtle dirt.
Clothing: representative Raider in sparse patched fitted leather straps leaving substantial torso visible, rope belt, mismatched stolen buckles, short ragged cloth/leather hip covering, mismatched oversized stolen boots. One SMALL battered cooking-pot scrap plate on shoulder, fitted without hiding the upper arm outline. Attached clothing only, no loose objects, no held blades, no shields, no packs.

POSE is essential: neutral A-pose, both upper arms straight out/down at roughly 45 degrees from torso, elbows relaxed and NEARLY STRAIGHT. Hands EMPTY and OPEN, fingers extended with clear gaps, palms oriented visibly towards camera. No curled clawing gestures. Legs shoulder-width apart, knees only softly bent, both boots flat. Visible negative-space gaps between each arm and torso, each hand and thigh, and both legs. Absolutely no limb merging, action pose, squat or arm crossing.
Camera: near three-quarter FRONT view about 30 degrees, slightly above, favour visibility of both arms/hands/legs. Portrait composition, ONE full character, every ear tip, fingertip and boot inside frame with at least 5 percent clear margin.
Plain LIGHT GREY seamless studio background, soft neutral even lighting, only very subtle contact shading. No hard shadows, scenery, text, scale person, labels, weapons, props, pedestal, book, logo or watermark. Photoreal living green skin, real worn leather, metal and stitching, not illustration.

Final corrections consolidated: Both hands fully open with five extended slightly fanned fingers and palms facing slightly towards camera. Entire character centred with at least 5 percent clear margin above highest hair and below boots; no cropped tips.
```

#### Red Goblin — Grunt

Saved as `Assets/Creatures/Model-references/red-goblin-model-reference.png`. Fix rounds: 1. Framing expanded; soldier physique correct in initial generation. Known weak spots: Overlapping scrap plates and small spikes may merge; armour conceals the covered torso surfaces.

Consolidated prompt:

```text
Create ONE NEW photorealistic high-end game creature MODEL REFERENCE, full body, neutral A-pose, for single-image image-to-3D reconstruction.
Attached Green Goblin is ONLY a studio presentation anchor: copy its plain light-grey background, even soft lighting, realistic materials, open empty hands and clear separated-limb reference pose. Do NOT copy green colour, small size, green face or Raider outfit. Build the NEW Red Goblin from this text.

Subject: adult RED GOBLIN GRUNT, 1.75–1.85 metres tall, 70–85 kg, proportions of a FIT HUMAN SOLDIER. Square but normal shoulders, solid chest, strong functional forearms, NORMAL-width neck and waist, lean marching soldier thighs/calves. Athletic 1.80 m, 78 kg man-at-arms build, NOT hulking orc, NOT bodybuilder, NO swollen neck/trapezius, bulging arms or barrel torso.
Anatomy: exactly TWO arms at shoulders and TWO legs at hips, four limbs total. Somewhat long arms, large hands, oversized pointed ears, NARROW goblin jaw and angular face, no giant tusks. Separate complete shoulder/elbow/wrist/hand chains and hip/knee/ankle/foot chains. Slight forward lean but balanced standing upright. Five clearly separated extended fingers per open hand. No horns, wings, tail or extra appendages.
Skin: matte BRICK RED fading to dark rust on back, shoulders and scalp, lighter rust-red chest and inner arms, fine pale healed scars. Small deep-set YELLOW eyes. Coarse black hair in a single topknot, CLOSED mouth, severe watchful expression. Realistic living skin, pores and uneven pigmentation.
Outfit: forge-blackened mismatched jagged scrap IRON PLATES riveted on worn leather, made from stolen pots, cart fittings, broken blades and helmets. Compact spiked shoulder guards, open neck, fitted riveted torso plates, short plated leather hip skirt, separate bracers/greaves and complete worn foot coverings. Resize plates to the NORMAL soldier build. Substantial upper arm skin and elbow joints remain visible. No helmet to hide face. No oversized armour making a huge silhouette. No weapons or shields, nothing held, no trophy standard.

POSE: neutral A-pose, arms angled out/down about 45 degrees away from torso, elbows nearly straight, both EMPTY hands FULLY OPEN, fingers extended and fanned with visible gaps, palms slightly toward camera. Legs shoulder-width apart, both feet flat and separated, knees only softly bent. Clear empty background gaps between each arm and torso, hands and thighs, and between legs. No limb crossing or fusing, no action or squat.
Camera: near three-quarter front about 30 degrees, slightly above, entire body including topknot, ear and spike tips, fingers and boots visible. Centre figure with AT LEAST 5 percent clear background margin on ALL edges. One character only.
Plain light-grey seamless backdrop and neutral soft even studio light, only subtle contact shading, no hard shadows, scenery, scale figure, text, labels, title, pedestal, props, blood, book, logo or watermark. High-end photoreal game asset with hammered iron, leather stitching and skin detail.

Final correction consolidated: Full character centred vertically with at least 5 percent clear margin above topknot and below boots, all spike and finger tips inside frame.
```

#### Golden Goblin — Gleaner

Saved as `Assets/Creatures/Model-references/golden-goblin-model-reference.png`. Fix rounds: 1. Framing expanded; stoop, distended belly and separate limbs present in initial generation. Known weak spots: Thin fingers, toes and trinket cords may fuse; paint should be a surface material, not raised metal geometry.

Consolidated prompt:

```text
Create ONE NEW photorealistic high-end fantasy game creature MODEL REFERENCE for single-image image-to-3D reconstruction.
Attached Green Goblin is ONLY an anchor for grey studio background, soft neutral lighting, photoreal surface finish, open empty hands and separated-limb rig pose. Do NOT copy its solid body, green colour, clothing, boots or face. NEW subject below:

Adult GOLDEN GOBLIN GLEANER, pale emaciated cave scavenger 1.40 metres tall and 25–32 kg. Not a bloated king. Four limbs: exactly TWO arms attached at SHOULDERS and TWO legs attached at PELVIS. Each arm separately traces shoulder -> elbow -> wrist -> long-fingered open hand. Each leg separately traces hip -> thigh -> knee -> calf -> long-toed bare foot. Absolutely no blending of arm with leg, no extra appendages.
Physique: starved-looking skeleton-thin arms/legs, protruding knuckles and visible ribs, slightly DISTENDED LOWER BELLY below ribs. Back rounded into a PERMANENT STOOP: shoulders rolled forward, upper back visibly curved, neck extends forwards, head carried LOW and FORWARD of chest. It remains a standing A-pose reference with both feet flat and knees softly bent, NOT crouched down or on all fours and NOT straight-backed upright. Long grasping fingers and toes, oversized pointed ears, huge dark wet eyes and dilated pupils, narrow sunken face, wide mouth CLOSED with small crowded teeth concealed. No horns, tail, wings or armour.

Skin/material: base colour is SICKLY PALE WHITE with a faint cold grey-blue undertone, almost translucent, with fine BLUE VEINS at temples, wrists and chest. NOT flesh-pink or tan. Gold is only surface PAINT: irregular streaks, handprints, daubs of DULL granular flaking pyrite/mica powder in greasy tallow, small subdued glints, visibly cracked edges and worn spots at elbows/knees. Majority of living pale white skin still visible. Not a smooth gold metal statue, not raised gold leaf or bright polished gold skin.
Minimal modest clothing: opaque short ragged cloth/leather hip wrap fully covering groin, bare torso, arms, legs and grasping bare feet. Sparse small junk ornaments fixed close on cords: brass buttons, buckles, cheap coins, small mirror/glass scraps around neck and wrists and in ears. No luxurious real-gold royal chains, no weapon, bag or throne, no detached objects.

Pose: arms extend outward/down about 45 degrees from torso, elbows nearly straight, both hands EMPTY and fully OPEN with five extended slightly fanned fingers and visible background gaps between all digits. Palms slightly towards camera. Legs shoulder-width apart, feet separated with readable long toes. Clear empty background gaps all along arm/torso, hand/thigh and leg/leg contours. Preserve rounded upper back and forward low head in this neutral standing A-pose. No limbs overlap, no curled claws or action gestures.
Camera: three-quarter FRONT view around 30 degrees, slightly elevated, choose angle so both shoulder attachments, hands and legs visible. Entire figure centred, ears/hair/fingertips/toes INSIDE A GENEROUS 8 percent clear background border on all edges. ONE creature only, full body.
Plain LIGHT GREY seamless studio background, neutral soft even light, subtle contact shading only. No cast shadows, cave, scenery, treasure, scale person, pedestal, book, labels, readable text, weapons, props, logo or watermark. Photoreal high-end game model: pale living veined skin, thin ragged fabric, gritty flaking paint, unsettling but no gore.

Final correction consolidated: Entire character centred vertically with at least 5 percent clear margin around highest hair, ear tips, fingertips and toes; preserve stooped back and visible independent arm and leg outlines.
```

### Goblin model-reference corrections — pending (reviewed 10 October 2026, second round; updated December 2026)

The Red Goblin and Golden Goblin corrections were resolved by the Qwen Image 2.1 replacements above. One fix remains. Remove this entry once its corrected image is saved and its fix round is recorded above.

#### Green Goblin — background colour

The accepted Green Goblin reference sits on a lavender-blue background instead of the plain light grey every other creature reference uses. It does not affect reconstruction, but keep the set consistent: when the image is next edited, finish with this fix.

```text
Background: The background is lavender-blue. Change it to a plain, neutral light grey seamless studio backdrop with no colour cast, matching soft even lighting. Keep the creature, its colours and every other detail identical.
```
