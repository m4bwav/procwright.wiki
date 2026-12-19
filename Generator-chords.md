# Four-part chord progressions

`chords`: picks a progression by harmonic function (tonic, predominant, dominant) ending on a chosen cadence, then voices it in four parts (SATB) by the common-practice rules. The stats count parallel fifths and octaves, voice crossings, spacing faults, doubled leading tones and retrogressions; all should be 0. Root position only in this version.

**Use it for:** background harmony under `rhythm` melodies, music puzzles, ear-training games.

```
python skills/procwright/scripts/pcg.py chords --seed 1
```

![chords](images/chords.svg)

The image is the seed 1 progression in C major: roman numerals over the soprano, alto, tenor and bass notes, and the rule counts.

## Listen

- [▶ Seed 1, C major, authentic cadence (MP3)](audio/chords-seed1.mp3): `pcg.py chords --seed 1 --wav chords.wav`
- [▶ Seed 3, A minor (MP3)](audio/chords-seed3-minor.mp3): `pcg.py chords --seed 3 --minor --key A --wav chords.wav`

(GitHub wikis strip in-page audio players, so each link opens the MP3 in your browser's own player.) `--wav PATH` (0.70.0) renders the four SATB voices, two beats a chord at `--bpm` (default 80) and the last chord held twice as long, to a 16-bit mono WAV. The same seed gives the same bytes.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
