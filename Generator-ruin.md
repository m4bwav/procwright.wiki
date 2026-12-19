# Ruined dungeon

`ruin`: A `sieve` layout, then weathering passes that break walls and open rooms into each other. One region by construction.

**Use it for:** Collapsed temples, abandoned bases.

```
python skills/procwright/scripts/pcg.py ruin --seed 1 --width 48 --height 32 --out ruin.txt
```

![ruin](images/ruin.png)

The image is `pcg.py sheet ruin --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
