# A* path on a grid

`path`: A* over any character grid, 4-connected, with a Manhattan heuristic scaled by the cheapest glyph cost. `--costs` gives a JSON cost per glyph (`null` blocks), so mud or water can be slow and lava impassable. Prints start, goal, cost and steps.

**Use it for:** Checking that a generated level can be crossed, measuring its critical path, or routing units over weighted terrain.

```
python skills/procwright/scripts/pcg.py path cave.txt --start 30,1 --goal 21,30
```

![path](images/path.png)

The image runs A* from the first to the last floor cell of `cave --seed 1 --width 48 --height 32` (green start, blue goal, red path).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
