# Prompt Recipes

Use this reference to build creature bestiary plates in the established style. The style lives here; the creature itself always comes from its Markdown file under `Creatures/`, which is the source of truth for anatomy, size, colour, and behaviour. Never reuse subject details from an older prompt or an older image: build them fresh from the current Markdown every time.

## Core Prompt Scaffold

Use this scaffold for each creature, filling in the subject from the creature file and the adventurer hand, mood, and palette from the style assignments below:

```text
Use case: stylized-concept
Asset type: creature bestiary concept plate for a Markdown game design document
Primary request: Create a colorful hand-drawn bestiary entry image for the creature "<Creature Title>" as an actual opened book spread, with pages visible on both sides of the central fold.
Scene/backdrop: an aged parchment field journal or bestiary lying open, with worn edges, stains or creature-appropriate debris, ink smudges, and a visible book gutter.
Subject: <built from the creature file, see "Building the subject" below>
Style/medium: hand drawn naturalist bestiary page, ink linework, watercolor washes, colored pencil or gouache accents; vary the hand as if a different adventurer drew this page.
Composition/framing: wide landscape image of an open book spread; the left page has the main full-body creature illustration large and unmistakable, the right page has secondary sketches, anatomy or behavior details, a small scale comparison with a human silhouette, and decorative field-note lines; central fold clearly visible.
Lighting/mood: <creature-specific mood and environment>
Color palette: parchment tans plus <creature-specific colors and accent glows>
Text: The only clearly legible title should be "<Creature Title>"; other handwriting may be decorative marks and short unreadable note strokes.
Constraints: creature must be clearly visible and not hidden by text, darkness, weather, water, or camouflage; make it look like an actual physical book opened to a two-page entry; no modern UI, no watermark, no logo.
```

## Building the Subject

Read the creature file's opening paragraph and `Appearance and Visual Design` section, plus any movement or encounter section that describes how it looks in action. Turn them into the Subject line in this order, because image generators weigh early details most:

1. Body plan first: the exact limb count and what each limb is, where limbs attach, and posture. State absent parts as body parts ("the wings are its only front limbs; no arms") rather than relying on "no X" alone.
2. Size from the file's metric numbers, expressed as a comparison the drawing can show ("about 6 metres tall, three times the height of the human silhouette beside it").
3. Silhouette, build, colour zones, and materials, in the file's own words. State build with both limits ("lean but solid, neither fat nor starved"), because generators take a single word such as heavy, barrel-chested, or gaunt to its extreme.
4. Two to four secondary sketches for the right page, taken from what the file says players should notice: the tell before an attack, tracks, a weak point, a drop, a life stage.
5. Habitat cues from the creature's biome file.

Leave out lore, story, and gameplay numbers that have no visual form. If the file has an `## Inspiration` section, use it only to understand the intended look; never name the source work in the prompt.

## Species Hubs and Tiers

Some species are split into a hub file and tier files: [Treant](../../../../Creatures/Treant.md) (Sapling, Guardian, Elder), [Stone Giant](../../../../Creatures/Stone-giant.md) (Young, Adult, Elder), and [Slime](../../../../Creatures/Slime.md) (Passive, Neutral, Aggressive). The hub plate is stored under the hub's slug and embedded in the hub file. Its main portrait shows the middle tier (Treant Guardian, Adult Stone Giant, Neutral Slime), and the right page lines up all three tiers side by side at true relative scale with a human silhouette, built from each tier file. Each tier file also gets its own full plate, built from that tier file alone, with the tier as the main portrait and right-page sketches of what is specific to it. A tier plate is drawn in the same adventurer hand as its hub, as if the same researcher studied the whole family, so the four plates of a species read as one set.

## Style Contract

- Always render an opened physical book, not a flat parchment poster.
- Make the center fold/gutter visible and let the two pages feel dimensional.
- Use parchment, stains, edge wear, field debris, and marginal sketches to sell a real adventurer's book.
- Put the main readable creature portrait on the left or across the spread, with smaller study sketches on the other page.
- Preserve creature anatomy exactly from the source text. A wyvern-like creature has two hind legs and two wings whose wing bones serve as forelimbs, four limbs total, with no separate front legs. A wyvern may be shown in flight, landing, rearing on its hind legs, or grounded on its hind feet and folded wing wrists like a walking bat; in a grounded pose the folded membrane must be visible along each forelimb, with a wrist claw where a foot would be, so the image cannot read as four legs plus wings.
- Show scale honestly. Every plate carries a small human silhouette somewhere on the spread, drawn to the size the creature file states.
- Keep color interesting. Use watercolor, ink, colored pencil, gouache, pigment flecks, magic glows, or weather washes.
- Let different entries feel drawn by different adventurers while preserving the same bestiary family: hunter, druid, cartographer, miner, alchemist, delver, desert guide, noble illuminator, sailor, frontier scout, skywright, naturalist, bamboo-cutter, tundra wanderer.
- Avoid readable lore text inside the image except the creature title. The real lore belongs in Markdown.

## Creature Style Assignments

Only the adventurer hand, the mood, and the palette accents are fixed here, so the set keeps a consistent family of hands. Everything about the creature's body comes from its file.

| Creature (file) | Image file | Adventurer hand | Mood and palette accents |
| --- | --- | --- | --- |
| Ancient Deer (`Ancient-deer.md`) | `ancient-deer-bestiary.png` | Reverent tundra scout | Quiet living legend; snow white, silver grey, icy blue mana, muted tundra browns |
| Bamboo Spider (`Bamboo-spider.md`) | `bamboo-spider-bestiary.png` | Tense local bamboo-cutter | Eerie grove stillness; bamboo green, straw yellow, dark lacquer brown, red warning cloth |
| Birds (`Birds.md`) | `birds-bestiary.png` | Observational naturalist | Alive, watchful, informational; one study per biome archetype the file names, flock breaking upward as a warning |
| Flying Leviathan (`Flying-leviathan.md`) | `flying-leviathan-bestiary.png` | Peaceful skywright | Serene high-altitude wonder; pale blue, pearl grey, cloud white, soft gold, cyan mana, island greens |
| Four-Armed Monkey (`Four-armed-monkey.md`) | `four-armed-monkey-bestiary.png` | Cheerful jungle guide | Bright canopy life; jungle greens, the file's display colours, dappled light |
| Golden Goblin (`Golden-goblin.md`) | `golden-goblin-bestiary.png` | Nervous mine foreman | Furtive greed and crawling cave dread; sickly pale white, dull flaking pyrite gold, cave black, blue-green fungus glow; Gleaner, Hoard-warden and Gilded King to scale on the right page |
| Green Goblin (`Green-goblin.md`) | `green-goblin-bestiary.png` | Practical frontier scout | Scrappy, cunning, unpleasant up close; rust metal, stolen cloth, forest-edge greens; all three variants on the right page |
| Horse (`Horse.md`) | `horse-bestiary.png` | Patient horse-breaker | Wind over open grassland in golden afternoon light; warm bay brown, sandy dun, iron grey, golden grass, pale sky blue; the human silhouette must stand beside the shoulder on the same ground line, or generators push it into the background and lose the scale |
| Highland Dragon (`Highland-dragon.md`) | `highland-dragon-bestiary.png` | Weather-beaten mountain watchkeeper | Quiet dread above the snow line; weathered bronze-green dragon with a huge, blunt, deep-snouted head on a neck almost as thick, one great fold of skin beneath the jaw, wrinkled hide, a pale pleated belly and brown leather wings; slate blue, cold granite and a restrained grassfire orange; bronze only as an undertone, no tall crest or grand horns |
| Kraken (`Kraken.md`) | `kraken-bestiary.png` | Sailor | World-event ocean terror; blue-black, storm grey, sea green, foam white; a ship for scale |
| Large Buffalo (`Large-buffalo.md`) | `large-buffalo-bestiary.png` | Plains drover | Gentle giant at a river ford; mud browns, reed greens, cream and ochre fur; the elder bull beside an adult |
| Mermaid (`Mermaid.md`) | `mermaid-bestiary.png` | Wary coastal salvager | Moonlit wreck-field danger; both forms side by side, iridescent charmed tail against the dull true form |
| Minotaur (`Minotaur.md`) | `minotaur-bestiary.png` | Veteran ravine delver | Torchlit menace in ruins and mazes; dark hide, ivory horn, stone and root |
| Paralyzing Dragon (`paralyzing-dragon.md`) | `paralyzing-dragon-bestiary.png` | Jungle hunter who survived one | Close, humid dread; leaf-mottled greens, damp blacks, a faint green gas haze |
| Pixie (`Pixie.md`) | `pixie-bestiary.png` | Wary village herbalist | Idyllic sunlit glade that turns uneasy up close; meadow greens, wildflower yellows and violets, green-gold glow, iridescent wing sheen, one note of dried blood red on the face study |
| Red Goblin (`Red-goblin.md`) | `red-goblin-bestiary.png` | Battle-worn palisade sergeant | Iron, drums and smoke on the march; brick and rust red, forge-blackened iron, palisade timber, smoke grey; Grunt, Ironback and Warboss to scale on the right page |
| Royal Dragon (`Royal-dragon.md`) | `royal-dragon-bestiary.png` | Noble illuminator | Ceremonial mesa power; crimson, ochre-gold scale colour, warm amber, mesa stone; never coins, treasure, or hoards |
| Sandworm (`Sandworm.md`) | `sandworm-bestiary.png` | Desert guide | Harsh survival hazard; ochre sand, burnt sienna, pale raw flesh; a caravan for scale |
| Skeleton Archer (`Skeleton-Archer.md`) | `skeleton-archer-bestiary.png` | Brisk dungeon scout | High-ground dungeon threat; bone yellow, dark half-congealed blood red, blackened wood, rust iron, pale blue magic |
| Skeleton Knight (`Skeleton-Knight.md`) | `skeleton-knight-bestiary.png` | Veteran dungeon delver | Torchlit discipline and binding; bone yellow, dark half-congealed blood red, rust brown, iron grey, cold blue magic |
| Slime (`Slime.md` hub) | `slime-bestiary.png` | Eccentric alchemist | Curious, strange, hazardous; the three forms' colours from their tier files, acid highlights |
| Stone Giant (`Stone-giant.md` hub) | `stone-giant-bestiary.png` | Miner-surveyor | High mountain force; slate grey, granite brown, moss green, vivid crystal glow |
| Swamp Spider (`Swamp-spider.md`) | `swamp-spider-bestiary.png` | Grim swamp-cave delver | Brood-cave horror; bone white, damp cave greys, sickly swamp greens; hatchling, juvenile, and adult to scale |
| Titan Turtle (`Titan-turtle.md`) | `titan-turtle-bestiary.png` | Cartographer | Mythic patience and living landscape; moss green, earth brown, pond blue; a settlement on the shell for scale |
| Treant (`Treant.md` hub) | `treant-bestiary.png` | Patient druid | Old forest watcher; bark browns, moss greens, green-gold magic |
| Wolf (`Wolf.md`) | `wolf-bestiary.png` | Rugged hunter | Grounded forest danger; charcoal grey, pine green, muted brown, yellow eye glints |
| Treant Sapling (`Treant-sapling.md`) | `treant-sapling-bestiary.png` | Patient druid (as Treant) | Quick, watchful canopy shadow; young bark greens, leaf light |
| Treant Guardian (`Treant-guardian.md`) | `treant-guardian-bestiary.png` | Patient druid (as Treant) | Roused protector on the forest floor; dark furrowed bark, moss, glowing sap |
| Treant Elder (`Treant-elder.md`) | `treant-elder-bestiary.png` | Patient druid (as Treant) | Ancient presence among giant trunks; deep shadow, moving roots, green-gold magic |
| Young Stone Giant (`Young-stone-giant.md`) | `young-stone-giant-bestiary.png` | Miner-surveyor (as Stone Giant) | Restless young force near a mining camp; fresh-cut stone, bright crystals |
| Adult Stone Giant (`Adult-stone-giant.md`) | `adult-stone-giant-bestiary.png` | Miner-surveyor (as Stone Giant) | High mountain force; slate grey, granite brown, crystal glow |
| Elder Stone Giant (`Elder-stone-giant.md`) | `elder-stone-giant-bestiary.png` | Miner-surveyor (as Stone Giant) | A ridge that stands up; weathered strata, alpine moss, deep crystal light |
| Passive Slime (`Passive-slime.md`) | `passive-slime-bestiary.png` | Eccentric alchemist (as Slime) | Harmless curiosity in the grass; cool translucent blue and green |
| Neutral Slime (`Neutral-slime.md`) | `neutral-slime-bestiary.png` | Eccentric alchemist (as Slime) | Wary, provoked defender; warm amber layers, slow bubbles |
| Aggressive Slime (`Aggressive-slime.md`) | `aggressive-slime-bestiary.png` | Eccentric alchemist (as Slime) | Siege-scale hazard; opaque red, black core, corrosion fumes |

When a new creature file is added, add a row here with an adventurer hand not yet used by its neighbours.

## Kept Plates

Plates the author chose to keep as they are. A full regeneration skips them, and a review does not report how they differ from the text.

- `kraken-bestiary.png`: kept in preference to a regenerated plate. It shows the moment of the strike, with the head and mantle above the water, as the creature file describes it.

## Pending Corrections

Plates that were reviewed against their creature file and need regenerating or editing. Rebuild the subject from the current Markdown as usual and fold in the correction; the notes only say what went wrong last time. Remove an entry once its corrected plate is saved.

### Highland Dragon — a new plate is wanted

Version 5 stands on the page for now, but no plate so far has the right head and neck: they show a long, narrow crocodile's head on a thin, arched neck with a fringe of icicle-like tatters. The creature file has been rewritten to exclude that. Make the new plate from this prompt in a new conversation, and do not attach an older plate. A picture of the intended look may be attached for the shape of the head, the neck, and the hide only. Remove the older versions once the author approves one.

```text
Create a colourful hand-drawn bestiary entry for the creature "Highland Dragon" as an actual opened book spread, wide landscape, with pages visible on both sides of the central fold: an aged parchment field journal with worn edges, snowmelt stains and ink smudges. If a picture is attached, use it only for the shape of the head, the thickness of the neck and the texture of the hide; do not copy its pose, background or composition.

Subject: a very old, gigantic wyvern, 40 metres long with a 90-metre wingspan.
Exactly four limbs: two thick, powerful hind legs at the hips where the tail begins, and two enormous bat-like wings that are its only front limbs, with a hooked claw at each wrist. No arms, no separate front legs. Long, heavy body with a deep keeled chest and hunched shoulders, tapering to firm flanks like an old bull; lean but well fed, neither fat nor starved, no ribs or hip bones showing. Tail nearly half the body length, ending in a heavy blunt point.
Head: enormous and blunt, longer than a wagon and nearly as deep as it is long, a boxy block of bone with a tall, square-ended snout and wide nostrils, shaped like the head of an old draught horse or a mastiff, NOT long, narrow or crocodile-like. Heavy brow, small deep-set pale green eyes. The mouth reaches far back with sagging corners, crowded with yellowed, uneven teeth. A ragged crown of short spines on the back of the skull and a fan of longer thin spines sweeping back behind each cheek, many broken, no two sides alike. No large horns, no crest.
Neck: massively thick, almost as thick as the skull, running into it without narrowing, like the neck of a bull. NOT a thin or snaking neck. One single heavy fold of loose skin hangs under the jaw and runs down the throat like the keel of a boat, ragged only along its lower edge. NOT a fringe, not icicles, not strings of tatters.
Hide: deeply wrinkled and creased like the skin of an old elephant over small pebbled scales on the face, neck and shoulders; rows of coarse overlapping scales with lifted, weathered edges only on the throat, chest and front of the thighs. Low, worn ridges along the spine, no tall spikes. Pale healed scars, a few small grey-white barnacle-like clusters on the shoulders and jaw.
Colour: muted grey-green like old weathered bronze, dark forest green in the creases, faint warm bronze on the edges of the largest scales, pale grey-tan belly with deep transverse folds. Matte. Wing membranes are warmer than the body: thick, cracked brown leather between tan and rust, with raised dark veins, glowing dull red where light comes through, a few ragged tears.

Left page: the whole dragon in flight, large and unmistakable, seen from slightly below in three-quarter view, wings raised at the top of a slow beat, neck stretched forward, mouth open in a roar, hind legs hanging, tail trailing, against a heavy grey sky above snow-streaked granite peaks.
Right page: a large study of the head and neck in profile, mouth closed, showing the blunt snout, the cheek spines and the single fold under the jaw; the dragon at rest on a ledge with its neck arched and head hanging, standing on its hind feet and its folded wing wrists, the membrane visible along each forelimb; a size comparison with a tiny human silhouette, the dragon about 22 times as long as the person is tall; a small study of the wing leather; the dragon driving a herd of buffalo with a line of grassfire.

Style: ink linework with watercolour, coloured pencil and gouache, drawn by a weather-beaten mountain watchkeeper; loose, observed field studies, not smooth digital painting.
Mood and palette: quiet dread above the snow line; parchment tans, slate blue, cold granite, grey-green hide, warm brown wings, a restrained grassfire orange.
Text: the only legible words are the title "Highland Dragon"; all other handwriting is unreadable marks.
Constraints: the creature is clearly visible and not hidden by weather or text; no modern interface, watermark or logo.
```

### Red Goblin — footwear and details (reviewed 10 October 2026, second round)

The scale, soldier build, war camp and marching weapons are now correct; keep them. The main portrait and the foot sketch show bare feet with ankle wraps, but the file now puts every red goblin in heavy hobnailed leather boots fitted to the wearer, capped with scrap plate at the toe and shin. Draw boots on every red goblin on the spread and replace the bare-foot sketch with a study of the boot. In the same pass, remove the few spears still rising from the back ranks of the marching block, replace the smoking volcano in the top-left background with ordinary foothills under forge smoke, and bring the Warboss down to close to 2 metres, about a head above the human silhouette rather than taller.

### Golden Goblin — Hoard-warden (reviewed 10 October 2026, second round)

The title, scale, Gilded King and paint are now correct; keep them. The Hoard-warden reads as a figure wrapped in muddy, dripping rags. The file describes an older, heavier goblin so caked in layers of gold paint that it has the cracked, glittering look of a gilded statue. Draw it with bare pale skin under thick, crazed layers of dull gold paint, cracked like old gilding, with only a scrap of cloth at the hips and its trinkets on cords.

### Stone Giant — size line-up

The line-up at the bottom right draws the giants too small beside the human figure: the Elder stands at about 50 metres where its file says 60 to 100. Asking for true scale in the prompt has failed twice, so draw the three giants separately, scale them to the human figure, and set them into the plate.
