# Procedural Animation

A body in this world is always touching something: a slope, a stair, a saddle, a branch, the moving air. Authored animation gives each creature its character, the roll of a wolf's shoulders or the heave of a dragon's downstroke, but no animator can draw the ground a body will actually stand on or the gust that will actually reach its wing. Procedural animation closes that gap. It solves the last part of every pose against the world the body is in, through inverse kinematics, so feet land on the surface beneath them, a body carries itself across a slope the way its skeleton would, and a flyer's wings and spine take the shape the air is asking of them. In a game seen only at eye level, where creatures are written as information and never as health bars, that contact is how a player reads weight, effort, and intent. How it is built in Unreal Engine 5 is set out in [Procedural Animation (Technical)](<Procedural-animation (Technical).md>).

## Authored Motion, Solved Contact

Every pose has two authors. An animator supplies the motion that makes a species itself: its gaits, its attacks, its tells, the way it holds its head. The solve then corrects that motion against what is really there. It reads the ground under each foot, the slope under the whole body, the edge a hand is reaching for, and, for a flyer, the state of its flight and the wind around it, and it moves the limbs, hips, spine, and wings so the authored motion fits.

The solve reads the rules and never writes them. Where a body stands, how fast it moves, what a slope costs it, and whether a blow lands are decided by [Movement](Movement.md), [Flight](Flight.md), [Melee Combat](Melee-combat.md), and [Health and Wounds](Health-and-wounds.md), and procedural animation only shows the result. This is what keeps it honest. A horse that leans into a climb is paying the stamina that the slope rules of [Movement](Movement.md#momentum) already charge, and a dragon whose wings shudder in a pull-out has already taken the strain that [Flight](Flight.md#diving) describes. Nothing a player reads off a body is decoration, because every solved pose is driven by a value the rules own.

One part of the pose is shared with the rules: the lie of the whole body. A wolf or a horse standing on a bank is struck where it is seen. The shape that the blows of [Melee Combat](Melee-combat.md) and the regions of [Health and Wounds](Health-and-wounds.md) are judged against tilts along the slope with the animal's back, so a spear aimed at the raised shoulder of a horse climbing out of a ditch finds the shoulder. Its own attacks follow the same line, and a wolf lunging down a bank bites down the bank.

A tell is never solved away. The readable cue before an attack, described for each creature in the [bestiary](Creatures.md), plays in full whatever the ground is doing, and the solve works around it. A wolf dropping its tail and rolling its shoulders low on a scree slope still drops and rolls exactly as it does on a road, with only its feet finding the stones.

## Feet on the Ground

A foot that has been planted stays where it was planted. It does not slide across the ground while the body turns over it, it does not hover above a hollow or sink into a rise, and it lies along the surface it stands on, toes down a slope and heel on a step. The leg bends or straightens to reach, and when one foot stands lower than the other the hips sink toward it so that neither leg has to stretch past what its bones allow. A stride that the ground would overextend is shortened instead, so a body crossing rubble takes the short, careful steps the rubble demands.

Stairs, roots, kerbs, the rungs of a ladder, the planks of a deck, and the pieces of the [Building System](Building-system.md) are all ground to a foot, and so is the back of a creature large enough to be walked on. Each kind of body has a reach, the height a foot can find above or below its natural step, and ground beyond that reach is left alone: a foot hangs over a ledge it cannot reach, where a stretched leg would look broken. A body that stumbles, as [Movement](Movement.md#momentum) has fast descents on loose stone do, shows it in the foot that slid.

Wounds reach the feet too. A leg hampered by the fractures and deep wounds of [Health and Wounds](Health-and-wounds.md) takes a shorter stride and less of the body's weight, so a limp is visible in how the body moves across real ground and reads the same on a player, a deer, or a wolf.

## How a Body Meets a Slope

The skeleton decides how a body carries itself across uneven ground, and the count and placement of its legs matter more than its size. A two-legged body balances over its feet. A four-legged body is a beam between its shoulders and its hips. A body on six or eight legs is a platform slung between them, and a body with none lies along the ground itself. Each of them meets the same hillside differently, and each is solved by the rule its skeleton implies.

| Body | What stays level | What follows the ground | Examples |
|---|---|---|---|
| Two legs | The spine stays upright against gravity; the head stays level | Feet and ankles; the hips sink toward the lower foot; the trunk leans a little into a climb | Players, goblins, the [Minotaur](Creatures/Minotaur.md), the [Stone Giant](Creatures/Stone-giant.md) |
| Four legs | The head and gaze | The spine pitches with the slope between shoulders and hips, and each end finds its own height; across a slope the downhill legs lengthen and the body rolls only partway | [Wolf](Creatures/Wolf.md), [Horse](Creatures/Horse.md), [Red Deer](Creatures/Red-deer.md), [Large Buffalo](Creatures/Large-buffalo.md) |
| Wings as forelimbs | The head and gaze | As a four-legged body, with the hooked wrists of the folded wings as its forefeet | [Royal Dragon](Creatures/Royal-dragon.md), [Highland Dragon](Creatures/Highland-dragon.md), [Paralyzing Dragon](Creatures/paralyzing-dragon.md) |
| Six or eight legs | Nothing; the body takes the surface as its floor | The whole body lies parallel to the surface its feet hold, at any angle, and each leg chooses its own foothold | [Swamp Spider](Creatures/Swamp-spider.md), [Bamboo Spider](Creatures/Bamboo-spider.md) |
| No legs | Nothing | The body lies along the ground, segment by segment | [Sandworm](Creatures/Sandworm.md), [Slime](Creatures/Slime.md) |

### Two Legs

An upright body keeps its spine close to vertical on any ground it can walk, because its balance sits over its feet. On a climb the trunk leans a few degrees into the hill and the knees work deeper; on a descent the weight sits back and the steps shorten. Across a slope the downhill leg straightens, the uphill knee bends, and the hips tilt between them while the shoulders stay level. Past the forty degrees at which [Movement](Movement.md#momentum) stops calling a slope walkable, the body is climbing or sliding and its hands come into it.

### Four Legs

A four-legged body follows the slope with its back. Shoulders and hips each ride at the height their own feet find, so a wolf coming over a bank pitches nose-down as its forelegs descend and levels again as its hind legs follow, and a horse climbing a hillside carries its rider tilted back with the saddle. Across a slope it rolls only partway: the legs on the downhill side reach and those uphill fold, which keeps the belly off the ground and the body from looking tipped. The neck does the opposite of the back, bending to hold the head and the eyes level, which is why a grazing animal on a hillside still looks out at the horizon.

The dragons walk this way too. A wyvern-bodied creature on the ground is a four-legged body whose forefeet are the wrists of its folded wings, and the solve plants each wrist claw as it plants a foot, with the wing membrane folded along the forelimb above it.

### Six and Eight Legs

A body on many legs has no upright to keep. It lies parallel to whatever its feet are holding, so a [Swamp Spider](Creatures/Swamp-spider.md) crosses from a cave floor onto the wall and then the roof in one unbroken walk, its body turning with the surface. Its legs are not played from a walk cycle laid over the ground. Each leg picks its own foothold within its reach and steps when the body has moved far enough past the last one, in the alternating pattern of its kind, so the legs find the stones, roots, and stalks that are actually there. The body rides steadily between them over ground rough enough to pitch a horse. A [Bamboo Spider](Creatures/Bamboo-spider.md) standing among real culms plants each leg beside one, which is the whole of its disguise. Which surfaces such claws can hold, and the blow that breaks their hold, are rules of [Movement](Movement.md#climbing).

### No Legs and Grasping Limbs

A limbless body is laid along the ground. The plates of a [Sandworm](Creatures/Sandworm.md) follow the dune it breaches through, each segment along the path the one ahead of it took, and a [Slime](Creatures/Slime.md) spreads over the stones under it and pours down a step. Limbs that grasp are solved to what they hold. The arm a [Kraken](Creatures/Kraken.md) lays across a deck lies on the rail and the planks of that ship, the four hands and the tail of a [Four-Armed Monkey](Creatures/Four-armed-monkey.md) close on the branch that is really there, and a swimmer such as the [Mermaid](Creatures/Mermaid.md) bends along the line it swims as a flyer bends along its flight.

### Colossal Bodies

On the largest creatures the same rules read as weight. A [Stone Giant](Creatures/Stone-giant.md) sets its whole foot down flat on a hillside and the knee above it takes the difference. A [Titan Turtle](Creatures/Titan-turtle.md) lets its legs take up broken ground so that its shell, and everything built on it, leans only with the broad lie of the land and never with a single boulder.

## Bodies in the Air

A flyer's pose is solved from its flight. [Flight](Flight.md) already decides, moment by moment, how fast a flyer moves through the air, whether it is climbing, gliding, diving, or pulling out, how hard that pull-out loads its wings, how tired it is, and what the wind is doing where it flies. The wings, spine, neck, and tail are placed from those values, with authored strokes supplying the character of the species and the solve supplying everything the moment decides. A winged flyer therefore never plays a flying animation that the air around it contradicts.

### Wings Worked by the Air

A wingbeat is as deep and as fast as the work it is doing. A climb is flown with deep, hard strokes, a level cruise with shallow, even ones, and a slow glide with none. Into a headwind the beat stays what the airspeed needs while the ground crawls past beneath, exactly as [Flight](Flight.md#flying-with-and-against-the-wind) describes. As a flyer's stamina falls its strokes grow laboured and uneven and its body sags between them, the tell a rider is told to watch for.

Between strokes the wing takes the shape of its flight. In a glide the wings lock out wide and the tips trim against the air. In a dive they sweep back and fold further the faster the dive becomes. In a pull-out they open against the load: a clean curve ends with the wings locked and still, and a pull-out hauled too sharp bends the wingtips back and sends a shudder down the membrane, so the strain [Flight](Flight.md#diving) charges for it can be seen from the saddle and from the ground.

### The Body Along the Curve

A flyer bends along the path it flies. In a turn it banks by as much as the turn demands, the head and neck lead into it, the spine curves along the arc, and the tail swings out to balance, with the inner wing drawn in and the outer one reaching. A long-bodied flyer such as the [Highland Dragon](Creatures/Highland-dragon.md) is visibly curved through a turn from nose to tail. Pitch follows the same rule, the body nosing over into a dive and arching up through the pull-out. The head moves first in every case, so the turn of a flyer's neck tells its rider, and anyone watching from below, where it is about to go.

### Wind in the Wings

The wind of [Weather, Time, and Seasons](Weather-time-and-seasons.md) acts on the pose as it acts on the flight. A gust lifts the wing it reaches first and the flyer answers with a corrective stroke on that side. Broken air near cliffs and treetops keeps the wingtips and the tail working in small, constant corrections, and steady air aloft leaves them quiet. In a crosswind the body angles into the wind while its track over the ground runs straight. Over a thermal or along a ridge the wings spread flat and flex upward as the rising air takes the weight. A rider reads the air from the animal before feeling it in the flight.

### Leaving and Meeting the Ground

Launch and landing join the two halves of the system. A standing launch rears the body onto its hind legs, feet planted where the ground really is, and drives the wings down. A run-up launch is a gallop on hind feet and wing wrists that lightens stride by stride until the feet stop reaching the ground. Coming in, a flyer flares its wings forward, swings its hind legs down, and reaches for the surface it has chosen, whether that is a meadow, a ledge, or the top of a wall, and the feet close on that surface as any foot does.

### Other Ways of Flying

The [Flying Leviathan](Creatures/Flying-leviathan.md) is held up by mana, so its wing-fins and fluke show drive and steering and never the work of staying aloft: the fluke strokes harder in a surge, the pectoral fins tilt into a turn, and the long body bends slowly through it like a whale's. A [wing-rig](Flight.md#gliding) flexes in its frame with each gust while the glider's arms brace against it. A [Pixie](Creatures/Pixie.md) works its two wing pairs separately to hover, slide, and back away. The [Birds](Creatures/Birds.md) that mark a traveller's passage bank and soar on the same wind as everything else, which is why raptors circling over hot rock show a flying rider where the lift is.

## Hands, Reins, and Heads

Hands are solved as feet are. A climbing hand closes on the hold or the edge that is there, as the mantles and climbs of [Movement](Movement.md#vaulting-and-mantling) require, and both hands of a two-handed grip stay on the haft through a swing. A rider's hands hold the reins that run to the mount's bridle and their feet sit in the stirrups of the saddle beneath them, so the rider's body moves with the back of the animal. A head turns toward what its owner is looking at within the reach [Movement](Movement.md#head-body-and-view) gives it, on creatures as on players.

## Taking a Blow

A body gives under a blow the way a real one does. The head snaps back from a punch, a shoulder turns away from the cut that landed on it, a horse struck on the flank shies sideways a step, and a dragon hit in the wing by a heavy bolt jerks the wing in and beats unevenly for a stroke or two. How far a body gives follows the blow's force against the body's weight, the same contest of momentum that [Melee Combat](Melee-combat.md#stagger-and-knockdown) uses to decide a stagger or a knockdown, so a light blow barely moves a heavy body and a heavy one rocks a light body hard. The give is drawn on top of whatever the body was doing, so a fighter struck mid-swing flinches without losing the swing. Stagger and knockdown remain rules of combat; the flinch below them is how every blow that lands shows on the body, and a player learns to read from it where and how hard a hit went in.

## Reading a Body

All of this is there to be read. A player who watches a body learns what the rules have done to it without a marker or a bar: a horse reaching carefully with its forefeet is on ground it does not trust, a wolf whose back pitches steeply is on a slope that is slowing it, a spider overhead lies flat to the cave roof it is crossing, and a dragon whose wings shudder out of a dive has been pulled out too hard. For the rider of [Creature Riding](Creature-riding.md), the tilt of the saddle on a hillside and the working of the shoulders beneath it are how the mount's footing and effort are felt.

A player's own body is solved the same way and seen through its own eyes. Looking down, a player sees their feet on the stairs they are climbing and their knees bent on the slope they stand on, and because [Movement](Movement.md#head-body-and-view) makes that body the one every other player sees, the same solved pose is what others see too. The view rides the head but is steadied against the body's small corrections, so stairs and rubble read to the eye as gentle rises and falls, and the motion comfort options of [Accessibility](Accessibility.md) soften the tilt of a saddle or a banking flyer without changing how either moves.

## Detail with Distance

The solve is spent where it can be seen. A body near the viewer is solved in full, every foot, hand, and wingtip. Further off, single feet stop being placed and only the alignment of the whole body remains, since a silhouette on a hillside still needs to lie along that hillside. At the distances [Dynamic Culling and Render Distance](Dynamic-culling-and-render-distance.md) gives the largest creatures, a dragon against the sky keeps its bank, its wing shape, and the curve of its body and nothing finer. Whatever the distance, the pose is built from state every client already receives, so two players watching the same creature see it stand and fly the same way.

## Continue Reading

Continue with [Procedural Animation (Technical)](<Procedural-animation (Technical).md>) for how the solve is built in Unreal Engine 5, [Movement](Movement.md) for the gaits, slopes, and turning the ground solve reads, [Flight](Flight.md) for the flight model that drives a flyer's pose, [Creature Riding](Creature-riding.md) for how a rider reads the animal beneath them, and [Creatures](Creatures.md) for the bodies it applies to.

## Draft

<!-- Raw notes land here. Add new content in any form; an AI assistant reworks it into the body above as finished prose, then clears what it has integrated. -->
