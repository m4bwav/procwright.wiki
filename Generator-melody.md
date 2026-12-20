# Melody over chords, and whole songs

`melody`: writes a lead line over a `chords` progression, one bar per chord. Each beat gets a weighted rhythm cell (a quarter, two eighths, dotted figures, four sixteenths); the last bar is one held note. Notes on beats 1 and 3 must be chord tones; the others are scale tones within a third of the previous note, so they act as passing and neighbour tones. Each pick weighs the leap, the distance to an arch contour that climbs to a peak 50-70% of the way through and falls to the cadence, and a seeded jitter. The melody ends on the root of the final chord: the tonic after an authentic or plagal cadence, vi after a deceptive one, V after a half cadence.

`--song PATH` layers the whole thing into one WAV: a quiet SATB chord pad, the bass an octave down, Euclidean drums (`--voices`, default `kick:4,snare:2:4,hat:8`) and the melody on top.

**Use it for:** game background loops, title jingles, ear-training games, a quick sketch to take into a DAW or musicwright.

```
python skills/procwright/scripts/pcg.py melody --seed 1
python skills/procwright/scripts/pcg.py melody --seed 1 --song song.wav
python skills/procwright/scripts/pcg.py melody --range 200
```

![melody](images/melody.svg)

The image is seed 1 in C major, one row per bar (chord): capital note names are the chord tones on beats 1 and 3, lower case the notes between.

## Listen

**▶ Seed 1 song: chords, bass, drums and melody**: `pcg.py melody --seed 1 --song song.wav --mp4 song.mp4`

https://github.com/user-attachments/assets/0ca01cfd-9ddc-40e4-a219-570398b0870e

**▶ Seed 1 melody alone**: `pcg.py melody --seed 1 --mp4 melody.mp4`

https://github.com/user-attachments/assets/6586dc05-3c8c-4021-8d1c-0a6d0b8d5f8a

**▶ Seed 3 song, A minor, 90 BPM**: `pcg.py melody --seed 3 --minor --key A --bpm 90 --song song.wav --mp4 song.mp4`

https://github.com/user-attachments/assets/777365c7-242b-45d7-9fd6-5dac3ff7f3c6


Each clip is an MP4 made by `--mp4 PATH` (0.74.0, `avclip.py`): a piano roll with the chord strip on top, bass and drum rows below; the sounding note, chord and hit light up under the playhead.


## MIDI export

`--mid PATH` (0.79.0) writes the same notes as a Standard MIDI File type 1 at `--bpm`, for a DAW or musicwright (`mw.py render x.mid`): track 0 holds the tempo and 4/4 meter, then the melody alone, or with `--song` the whole arrangement: a chords pad track, the bass an octave down, one drum track per voice on channel 10 (General MIDI keys) and the melody. `pcg.py melody --seed 1 --song song.wav --mid song.mid`. 480 ticks per quarter note; the same seed gives the same bytes.

## Checks

`melody_stats` counts strong-beat notes off the chord and out-of-scale notes (both must be 0), and reports whether it ends on the final chord's root, the largest leap, the share of steps (2 semitones or less), where the highest note falls and the span. `--range 200` (0.72.0): 200 distinct melodies, 0 rule breaks, all 200 end on the root, largest leap 7 semitones, step share p50 0.92, peak at p50 0.55, span p50 13 semitones, about 61 notes over 8 bars.

Options: `--length`, `--key`, `--minor` and `--cadence` go to `chords`; `--low`/`--high` set the range (default 60-84, at least an octave); `--density` 0.25-2 trades long notes for short ones; `--bpm` (default 100).

Same seed, same version, same output and the same WAV bytes on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes). Related: [Four-part chord progressions](Generator-chords), [Drum rhythms and a melody](Generator-rhythm).
