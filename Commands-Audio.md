[Back to Commands](Commands)

# Music

Chords, drum rhythms and melodies, each with a player. Each example is copied from a real run; see [Commands](Commands) for the versions used.

### rhythm

Music sequences. Since 0.27.0. Drum voices `name:hits[:rotation]` (default `kick:4,snare:2:4,hat:7:1`) are laid by Bjorklund's algorithm, the Euclidean rhythms Toussaint showed behind many traditional patterns: E(3,8) is `x..x..x.`, E(5,8) the cinquillo `x.xx.xx.`, and onsets are always maximally even. The melody gets its own seeded Euclidean rhythm (hits per bar from `--hits` or the seed); each note lasts to the next onset. Its pitch is a Markov walk over scale degrees, steps weighted 6, thirds 3, repeats 2, fourths and fifths 1, reflected back inside `--low`..`--high`, and the last note snaps to the nearest tonic. Scales: major, minor, dorian, phrygian, mixolydian, harmonic, pentatonic, minpent, blues. The output is a JSON note list (step, MIDI number, name, duration in steps) to write as MIDI or feed a synth.  `--mid PATH` (0.79.0, also on `chords` and `melody`) writes it as a type 1 MIDI file, drums on channel 10 with General MIDI keys. `--mp4 PATH` (0.74.0, also on `chords`, `melody`, `sfx`) writes an H.264+AAC MP4 whose video highlights each part as it plays (scripts/avclip.py, needs ffmpeg).

```sh
python pcg.py rhythm --seed 3 --bars 1
```

```json
{"steps": 16, "bars": 1, "scale": "minor", "root": "A3", "root_midi": 57, "patterns": {"kick": "x...x...x...x...", "snare": "....x.......x...", "hat": "..x.x.x..x.x.x.x", "melody": "x..x..x...x..x.."}, "notes": [{"step": 0, "midi": 69, "note": "A4", "dur": 3}, {"step": 3, "midi": 69, "note": "A4", "dur": 3}, {"step": 6, "midi": 65, "note": "F4", "dur": 4}, {"step": 10, "midi": 71, "note": "B4", "dur": 3}, {"step": 13, "midi": 69, "note": "A4", "dur": 3}], "stats": {"notes": 5, "out_of_range": 0, "out_of_scale": 0, "ends_on_tonic": true, "max_leap": 6, "step_share": 0.5, "span": 6}}
```

`--range N` checks seeds 1..N: `out_of_range` and `out_of_scale` must be 0.

```sh
python pcg.py rhythm --range 50 --bars 4
```

```json
{"seeds": 50, "distinct_melodies": 50, "out_of_range": 0, "out_of_scale": 0, "ends_on_tonic": 50, "max_leap": 10, "step_share_p50": 0.579, "span_p50": 14}
```

### ambience.py

Seamless weather and day-night ambience loops (since 0.106.0, a sibling script of pcg.py). Presets rain, wind, thunder, crickets, storm, night; `--seconds` sets the loop length, `--wav`/`--mp4` render it, `--json` prints layers, events and the seam check. See [Weather and night ambience loops](Generator-ambience).

```sh
python ambience.py gen --preset storm --seed 1 --seconds 4
```

```text
ambience storm seed 1: 4.0 s loop, layers rain+wind:0.7+thunder, 11 events, seam ok (0.1197 <= 0.6058), head/tail +1.22 dB -> OK
```

```sh
python ambience.py range --preset night --seeds 5 --seconds 3
```

```text
{
 "preset": "night",
 "seeds": 5,
 "failures": [],
 "events_min": 13,
 "events_max": 22
}
```
