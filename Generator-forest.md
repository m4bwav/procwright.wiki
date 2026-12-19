# Forest succession (gap model)

`forest`: An individual-based gap model: trees on a grid compete for light, shaded by taller neighbours within two cells. Pioneers (birch) fill open ground first, then oak, then shade-tolerant beech takes over; storms knock down patches and restart the cycle. `--stats` balances a per-species ledger of births and deaths and re-counts light by brute force; `--range` reports succession and the dominant species over seeds.

**Use it for:** Forests that look grown rather than scattered, logging or wildfire sims, a world map's vegetation changing over centuries.

```
python skills/procwright/scripts/pcg.py forest --seed 1 --years 400
```

![forest](images/forest.png)

The image is seed 1 after 400 years: birch pale, oak mid green, beech dark, brighter means taller; below, the count of each species over the years (birch boom, then beech).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
