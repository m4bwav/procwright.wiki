# Markov names

`markov`: trains a character-level Markov chain of order `--order` on a list of words and samples new ones, rejecting any that repeat a training word. Order 2 or 3 keeps the style of the list without copying it.

**Use it for:** character, town and star names in a consistent style.

```
python skills/procwright/scripts/pcg.py markov skills/procwright/examples/names.txt --seed 1 -n 12
```

![markov](images/markov.svg)

The image is sixteen names from `examples/names.txt`, seed 1.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
