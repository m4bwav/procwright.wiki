# Drum rhythms and a melody

`rhythm`: Euclidean (Bjorklund) drum patterns for kick, snare and hat, plus a melody line from a scale-constrained Markov walk that stays in range, prefers steps over leaps and ends on the tonic. Output is a note list (step, MIDI number, name, duration) with stats; `--range N` gives expressive range.

**Use it for:** procedural game music, rhythm-game charts, ambient loops.

```
python skills/procwright/scripts/pcg.py rhythm --seed 1
```

![rhythm](images/rhythm.svg)

The image shows the seed 1 patterns (x is a hit, 16 steps a bar, two bars) and the melody's notes.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
