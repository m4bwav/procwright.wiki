# Maze (randomized Prim)

`prim`: Randomized Prim: grow from one cell, open a random frontier wall each step. Same spanning-tree guarantee as `maze`, bushier with many short dead ends.

**Use it for:** Mazes that feel branchy rather than long.

```
python skills/procwright/scripts/pcg.py prim --seed 1 --width 41 --height 31 --out prim.txt
```

![prim](images/prim.png)

The image is `pcg.py sheet prim --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
