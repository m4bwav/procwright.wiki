# Maze (recursive backtracker)

`maze`: Iterative recursive backtracker on odd cells: a perfect maze (a spanning tree), long winding corridors, few dead ends.

**Use it for:** Labyrinths with one path between any two cells.

```
python skills/procwright/scripts/pcg.py maze --seed 1 --width 41 --height 31 --out maze.txt
```

![maze](images/maze.png)

The image is `pcg.py sheet maze --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
