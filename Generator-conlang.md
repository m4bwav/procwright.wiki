# Constructed languages

`conlang`: builds a language per seed: phoneme inventory, syllable structure such as (C)(L)V(C), phonotactic bans and a spelling, then a lexicon, compound place names and person names that all obey it. An independent parse re-checks every word against the rules.

**Use it for:** names that feel like one culture across a whole world.

```
python skills/procwright/scripts/pcg.py conlang --seed 1
```

![conlang](images/conlang.svg)

The image is seed 1: inventory, bans, lexicon, places and people (long lines cut).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
