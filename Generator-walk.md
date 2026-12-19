# Drunkard walk

`walk`: A random walker from the centre carves floor until `share`% of the map is open. One region by construction.

**Use it for:** Winding caves and tunnels with no rooms.

```
python skills/procwright/scripts/pcg.py walk --seed 1 --width 48 --height 32 --out walk.txt
```

![walk](images/walk.png)

The image is `pcg.py sheet walk --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
