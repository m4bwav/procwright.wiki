# Mission graph to rooms

`mission`: A Dormans mission graph is built by rewriting (chain of tasks, locks, loops, valves, secrets), then embedded on a coarse grid: one room per node, one corridor per edge, doors where the graph has locks.

**Use it for:** Designing the play sequence first, then the space.

```
python skills/procwright/scripts/pcg.py mission --seed 1 --width 64 --height 48 --out mission.txt
```

![mission](images/mission.png)

The image is `pcg.py sheet mission --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
