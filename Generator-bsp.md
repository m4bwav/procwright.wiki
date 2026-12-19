# BSP dungeon

`bsp`: Binary space partition: split the map until leaves reach `min_leaf`, one room per leaf, corridors join sibling leaves bottom up, so every room is reachable.

**Use it for:** Classic rooms-and-corridors dungeons.

```
python skills/procwright/scripts/pcg.py bsp --seed 1 --width 48 --height 32 --out bsp.txt
```

![bsp](images/bsp.png)

The image is `pcg.py sheet bsp --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
