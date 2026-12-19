# Drum rhythms and a melody

`rhythm`: Euclidean (Bjorklund) drum patterns for kick, snare and hat, plus a melody line from a scale-constrained Markov walk that stays in range, prefers steps over leaps and ends on the tonic. Output is a note list (step, MIDI number, name, duration) with stats; `--range N` gives expressive range.

**Use it for:** procedural game music, rhythm-game charts, ambient loops.

```
python skills/procwright/scripts/pcg.py rhythm --seed 1
```

![rhythm](images/rhythm.svg)

The image shows the seed 1 patterns (x is a hit, 16 steps a bar, two bars) and the melody's notes.

## Listen

- [▶ Seed 1, A minor, 2 bars at 110 bpm (MP3)](audio/rhythm-seed1.mp3): `pcg.py rhythm --seed 1 --wav rhythm.wav`
- [▶ Seed 2, A dorian, 4 bars (MP3)](audio/rhythm-seed2-dorian.mp3): `pcg.py rhythm --seed 2 --scale dorian --bars 4 --wav rhythm.wav`

(GitHub wikis strip in-page audio players, so each link opens the MP3 in your browser's own player.) `--wav PATH` (0.70.0) renders the drums (kick, snare, hat by voice name, any other name a tom) and the melody to a 16-bit mono WAV with the standard library; `--bpm` sets the tempo. The same seed gives the same bytes.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
