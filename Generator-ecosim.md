# Predator, prey and grass ecosystem

`ecosim`: Wilensky's wolf-sheep-grass agent model on a torus with a seeded, shuffled agent order. Each step sheep eat grass, wolves eat sheep, both spend energy and breed, grass regrows. `--stats` checks a per-step births-minus-deaths ledger, non-negative counts, grass bounds and the final census, then reports the outcome and the oscillation period with the predator lag; `--range` gives the coexistence rate over seeds.

**Use it for:** Living wildlife on a map, hunting or herding game balance, population boom and bust in a strategy game.

```
python skills/procwright/scripts/pcg.py ecosim --seed 1 --stats
```

![ecosim](images/ecosim.png)

The image plots seed 1 over 800 steps: grass green, sheep gold, wolves red.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
