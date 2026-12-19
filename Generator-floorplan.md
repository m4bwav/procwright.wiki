# Building floorplan

`floorplan`: Recursive room subdivision: split the footprint along its longer side until every room fits `max_room`, cut a corner notch, add doors on a spanning tree plus loops.

**Use it for:** House and office interiors.

```
python skills/procwright/scripts/pcg.py floorplan --seed 1 --width 32 --height 24 --out floorplan.txt
```

![floorplan](images/floorplan.png)

The image is `pcg.py sheet floorplan --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
