# Drum rhythms and a melody

`rhythm`: Euclidean (Bjorklund) drum patterns for kick, snare and hat, plus a melody line from a scale-constrained Markov walk that stays in range, prefers steps over leaps and ends on the tonic. Output is a note list (step, MIDI number, name, duration) with stats; `--range N` gives expressive range.

**Use it for:** procedural game music, rhythm-game charts, ambient loops.

```
python skills/procwright/scripts/pcg.py rhythm --seed 1
```

![rhythm](images/rhythm.svg)

The image shows the seed 1 patterns (x is a hit, 16 steps a bar, two bars) and the melody's notes.

## Listen

**▶ Seed 1, A minor, 2 bars at 110 bpm**: `pcg.py rhythm --seed 1 --mp4 rhythm.mp4`

https://github.com/user-attachments/assets/d4b8f830-5a40-4348-9b0d-346b51d8d311

**▶ Seed 2, A dorian, 4 bars**: `pcg.py rhythm --seed 2 --scale dorian --bars 4 --mp4 rhythm.mp4`

https://github.com/user-attachments/assets/49110c15-898f-4495-b01b-92eaf9effe5d


Each clip is an MP4 made by `--mp4 PATH` (0.74.0, `avclip.py`): the video lights each drum hit and melody note as it sounds. `--wav PATH` (0.71.0) renders the drums (kick, snare, hat by voice name, any other name a tom) and the melody to a 16-bit mono WAV with the standard library; `--bpm` sets the tempo. The same seed gives the same bytes.


## MIDI export

`--mid PATH` (0.79.0) writes the same notes as a Standard MIDI File type 1 at `--bpm`, for a DAW or musicwright (`mw.py render x.mid`): track 0 holds the tempo and 4/4 meter, then one track per drum voice on channel 10 with General MIDI keys (kick 36, snare 38, hat 42, any other name a tom 45) and the melody on channel 1. `pcg.py rhythm --seed 3 --mid beat.mid`. 480 ticks per quarter note; the same seed gives the same bytes.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
