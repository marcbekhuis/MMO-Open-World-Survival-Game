---
name: game-music
description: "Generate placeholder music for this MMO design document and its prototype from the audio direction. Use when an assistant needs to turn a row of Audio-direction/Music-situations.md into a prompt for a music generator, make or redo a battle set-piece, a folk piece, a work song or a tavern tune, or judge a generated take. Not for sound effects, creature voices, or the final score."
---

# Game Music

Generated music is a placeholder. It serves the prototype and shows a composer what is meant; the final score is composed, and played and sung live. [Audio Direction](../../../Audio-direction.md) is canon for how the music sounds, and a take that disagrees with it is redone, unless the author prefers the take and the document is changed to match.

## Before generating

1. Read [Audio Direction](../../../Audio-direction.md) and the row for the moment in [Music Situations](../../../Audio-direction/Music-situations.md): its register, what plays, its tempo and metre.
2. For a register that has no approved take yet, ask the author for a reference track or playlist first. Rejected takes came mostly from guessing the register.
3. Generate one take unless the author asks for more. Do not add variants in length or settings unasked.

## Choosing the model

| Piece | Model | Notes |
| --- | --- | --- |
| Songs with words, folk pieces, work songs, tavern tunes | MiniMax Music 3 | Keep its default guidance (cfg 1,7); higher values sound broken and rushed. Its shanties are acceptable as placeholders, not convincing, so do not chase them. |
| Large orchestral set-pieces without words | Stable Audio 3 Medium | Turn the prompt rewriter off, so the text is used as written. No vocals beyond a wordless choir. |

## Wording that works

- Name the exact ensemble, instrument by instrument, and describe period instruments. Say what plays, not what is absent.
- "March", "soldiers", "concert hall", a steady marching beat, and shouted war cries make a medieval battle sound Napoleonic.
- "Cinematic", "trailer", and "boss battle" bring in synthesisers.
- For grandeur, ask for long, sustained, swelling choir lines. Short chanted syllables sound busy.
- For a battle cue, ask for full intensity from the first second. An intro in the prompt is stretched over the whole take.

## Approved battle set-piece

The author approved this take as the sound of a great battle. Stable Audio 3 Medium, 120 seconds, prompt rewriter off, seed 1061:

```text
Grand, majestic epic orchestral battle music at full intensity from the very first second, with no intro and no build-up: it starts in the middle of the battle and stays at full power throughout. A huge symphony orchestra and a massive wordless choir recorded live on a large scoring stage. Huge war drums, timpani and crashing cymbals pound heavy hits from the first beat. A fast, relentless racing string ostinato never stops. Eight french horns and four trombones play a broad, noble heroic melody in long notes, and the huge choir sings long, sustained, swelling "ah" chords in rich harmony at full strength. Deep cellos and double basses. A fiddle and a hurdy-gurdy cut through the orchestra with the theme. Half-time feel, 140 BPM, D minor. Constant, overwhelming energy, heroic and vast, with short surges at the peaks and a soaring solo female voice over the choir. Acoustic, live, massive.
```

## Using it in the prototype

The prototype crossfades whole generated tracks on bar lines. Layers, where instruments join a piece that is already playing, come with the composed score and its stems. Trim the silence that many takes end on before a track is used.

## Verification

- Listen for what the row asks: register, instruments, tempo, and how it opens. An assistant that cannot listen says so and leaves the verdict to the author.
- Leave the design text alone until the author approves a take. Then record the prompt, model, length, and seed here.
- Audio files stay outside this repository.
