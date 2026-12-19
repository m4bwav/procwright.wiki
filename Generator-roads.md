# Roads between towns over terrain

`roads`: Builds a heightmap with sea and rivers, places towns, and routes roads between them by least-cost search where rising ground (`--slope`) and river crossings (`--bridge`) cost extra and cells already road are cheaper (`--reuse`), so roads share trunks and follow valleys. `--range` reports connectivity, bridges and grade over seeds.

**Use it for:** Road networks on an overworld or region map, trade routes, paths that look surveyed rather than straight.

```
python skills/procwright/scripts/pcg.py roads --seed 1 --range 4 --sheet roads.png
```

![roads](images/roads.png)

The image is `roads --seed 1 --range 4 --sheet`: four seeds side by side.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
