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
- State build with both limits, and against a body the generator knows: "lean but well fed, neither fat nor starved, no ribs or hip bones showing", "the build of a fit human soldier". Generators take a single word such as heavy, barrel-chested, or gaunt to its extreme, and a height and weight alone drift.
- State paired limbs as a left-right pair: "the near leg hangs from the near side of the pelvis and the far leg from the far side, with the belly between them". Without it, both hind legs of a two-legged creature can end up on one side of the body.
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
Both legs on one side: Both hind legs hang from the near side of the body. Make them a left-right pair on one pelvis: the far thigh attaches to the far hip, and background shows between the two feet. Keep everything else identical.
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

Each accepted reference has its own file under [examples](examples/), named after its image, with the prompt that made it and what had to be fixed. Read the one nearest in body plan before writing a new prompt, not the whole folder. When an image is replaced, replace its example as well; the older prompt stays in the git history.

The set was made in two ways. Most references come from the built-in image generation, with an earlier reference attached as an anchor for the studio light and finish only. In December 2026 all 32 references were also generated with a local Qwen Image 2.1, as plain text-to-image runs with two seeds each and no fix rounds; nine of those beat the existing image and replaced it. The Horse was made with Qwen as well. The examples of the October set and of the Qwen images say which way was used.

## Pending corrections

Accepted references that still differ from their creature file. Remove an entry once its corrected image is saved.

### Aggressive Slime — core and contents

The core reads as a black hole in the surface, and the bone and rusted plates lie on top of the gel. Show the core as a nucleus deep inside, seen through the gel, and suspend the swallowed matter in it under a continuous smooth skin. Add the large pieces the creature file names, so the body reads at its true size.

### Highland Dragon — head, neck, and hide

Version 6 predates the rewritten creature file: its head is too small and narrow, its neck too thin, and the great fold beneath the jaw is missing. Make a new image from this prompt, without an anchor. A picture of the intended look may be attached for the head, the neck, and the hide only.

```text
Create one photorealistic full-body creature model reference for single-image 3D reconstruction. Plain light-grey seamless studio background, soft even lighting, no cast shadows. One adult, very old, gigantic wyvern, 40 metres long with a 90-metre wingspan.
Exactly four limbs: two thick, powerful hind legs at the hips where the tail begins, and two enormous bat-like wings that are its only front limbs, with a hooked claw at each wrist. No arms, no separate front legs. Long, heavy body with a deep keeled chest and hunched shoulders, tapering to firm flanks like an old bull; lean but well fed, neither fat nor starved, no ribs or hip bones showing. Tail nearly half the body length, ending in a heavy blunt point. The hind legs are a left-right pair on one pelvis: the near leg hangs from the near side and the far leg from the far side, with the belly between them and background visible between the feet.
Head: enormous and blunt, longer than a wagon and nearly as deep as it is long, a boxy block of bone with a tall, square-ended snout and wide nostrils, shaped like the head of an old draught horse or a mastiff, NOT long, narrow or crocodile-like. Heavy brow, small deep-set pale green eyes. The mouth reaches far back with sagging corners, crowded with yellowed, uneven teeth. A ragged crown of short spines on the back of the skull and a fan of longer thin spines sweeping back behind each cheek, many broken, no two sides alike. No large horns, no crest.
Neck: massively thick, almost as thick as the skull, running into it without narrowing, like the neck of a bull. NOT a thin or snaking neck. One single heavy fold of loose skin hangs under the jaw and runs down the throat like the keel of a boat, ragged only along its lower edge. NOT a fringe, not icicles, not strings of tatters.
Hide: deeply wrinkled and creased like the skin of an old elephant over small pebbled scales on the face, neck and shoulders; rows of coarse overlapping scales with lifted, weathered edges only on the throat, chest and front of the thighs. Low, worn ridges along the spine, no tall spikes. Pale healed scars, a few small grey-white barnacle-like clusters on the shoulders and jaw.
Colour: muted grey-green like old weathered bronze, dark forest green in the creases, faint warm bronze on the edges of the largest scales, pale grey-tan belly with deep transverse folds. Matte. Wing membranes are warmer than the body: thick, cracked brown leather between tan and rust, with raised dark veins, glowing dull red where light comes through, a few ragged tears.
Pose: standing level on both hind feet like a Tyrannosaurus, clear empty space under the chest, both wings spread fully to the sides, each as long as the whole dragon, neck forward in a gentle arch, mouth closed, tail straight back off the ground. Three-quarter front view, camera slightly above, every wingtip, spine and the tail tip inside the frame with a 5 per cent margin. Matte, photoreal. No rider, saddle, scenery, text or props.
```

### Red Goblin — ears and armour

Enlarge the ears to the oversized pointed ears of the creature file, and turn the clean, matched armour into overlapping, jagged scrap. The boots and the soldier's build are right; keep them.

### Green Goblin — background colour

The accepted Green Goblin reference sits on a lavender-blue background instead of the plain light grey every other creature reference uses. It does not affect reconstruction, but keep the set consistent: when the image is next edited, finish with this fix.

```text
Background: The background is lavender-blue. Change it to a plain, neutral light grey seamless studio backdrop with no colour cast, matching soft even lighting. Keep the creature, its colours and every other detail identical.
```
