# Rogue (1980) layout

`rogue`: Split the map into a cols x rows grid, one room per cell, join neighbours by a random spanning tree plus `loops` extra links with L-shaped corridors.

**Use it for:** Retro roguelike floors.

```
python skills/procwright/scripts/pcg.py rogue --seed 1 --width 48 --height 32 --out rogue.txt
```

![rogue](images/rogue.png)

The image is `pcg.py sheet rogue --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
