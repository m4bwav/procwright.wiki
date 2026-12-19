# Four-part chord progressions

`chords`: picks a progression by harmonic function (tonic, predominant, dominant) ending on a chosen cadence, then voices it in four parts (SATB) by the common-practice rules. The stats count parallel fifths and octaves, voice crossings, spacing faults, doubled leading tones and retrogressions; all should be 0. Root position only in this version.

**Use it for:** background harmony under `rhythm` melodies, music puzzles, ear-training games.

```
python skills/procwright/scripts/pcg.py chords --seed 1
```

![chords](images/chords.svg)

The image is the seed 1 progression in C major: roman numerals over the soprano, alto, tenor and bass notes, and the rule counts.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
