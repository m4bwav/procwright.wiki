# Four-part chord progressions

`chords`: picks a progression by harmonic function (tonic, predominant, dominant) ending on a chosen cadence, then voices it in four parts (SATB) by the common-practice rules. The stats count parallel fifths and octaves, voice crossings, spacing faults, doubled leading tones and retrogressions; all should be 0. Root position only in this version.

**Use it for:** background harmony under `rhythm` melodies, music puzzles, ear-training games.

```
python skills/procwright/scripts/pcg.py chords --seed 1
```

![chords](images/chords.svg)

The image is the seed 1 progression in C major: roman numerals over the soprano, alto, tenor and bass notes, and the rule counts.

## Listen

**▶ Seed 1, C major, authentic cadence**: `pcg.py chords --seed 1 --mp4 chords.mp4`

https://github.com/user-attachments/assets/2033609a-01a6-44c3-a45b-97a99ce23022

**▶ Seed 3, A minor**: `pcg.py chords --seed 3 --minor --key A --mp4 chords.mp4`

https://github.com/user-attachments/assets/e5dd8264-8df2-4914-95cc-941cd9b7d746


Each clip is an MP4 made by `--mp4 PATH` (0.74.0, `avclip.py`): the video lights each chord and voice as it sounds, with the current chord symbol large at the top right. `--wav PATH` (0.71.0) renders the four SATB voices, two beats a chord at `--bpm` (default 80) and the last chord held twice as long, to a 16-bit mono WAV. The same seed gives the same bytes.


## MIDI export

`--mid PATH` (0.79.0) writes the same notes as a Standard MIDI File type 1 at `--bpm`, for a DAW or musicwright (`mw.py render x.mid`): track 0 holds the tempo and 4/4 meter, then one track each for soprano, alto, tenor and bass, two beats a chord and the last chord twice as long, as the WAV plays it. `pcg.py chords --seed 2 --mid chords.mid`. 480 ticks per quarter note; the same seed gives the same bytes.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
