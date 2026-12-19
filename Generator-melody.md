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

- [▶ Seed 1 song: chords, bass, drums and melody (MP3)](audio/melody-seed1-song.mp3): `pcg.py melody --seed 1 --song song.wav`
- [▶ Seed 1 melody alone (MP3)](audio/melody-seed1.mp3): `pcg.py melody --seed 1 --wav melody.wav`
- [▶ Seed 3 song, A minor, 90 BPM (MP3)](audio/melody-seed3-minor-song.mp3): `pcg.py melody --seed 3 --minor --key A --bpm 90 --song song.wav`

(GitHub wikis strip in-page audio players, so each link opens the MP3 in your browser's own player.)

## Checks

`melody_stats` counts strong-beat notes off the chord and out-of-scale notes (both must be 0), and reports whether it ends on the final chord's root, the largest leap, the share of steps (2 semitones or less), where the highest note falls and the span. `--range 200` (0.72.0): 200 distinct melodies, 0 rule breaks, all 200 end on the root, largest leap 7 semitones, step share p50 0.92, peak at p50 0.55, span p50 13 semitones, about 61 notes over 8 bars.

Options: `--length`, `--key`, `--minor` and `--cadence` go to `chords`; `--low`/`--high` set the range (default 60-84, at least an octave); `--density` 0.25-2 trades long notes for short ones; `--bpm` (default 100).

Same seed, same version, same output and the same WAV bytes on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes). Related: [Four-part chord progressions](Generator-chords), [Drum rhythms and a melody](Generator-rhythm).
