# Prefab stitching

`prefab`: Hand-made room templates (rotated) stitched door to door with overlap rejection, then checked connected. Bring your own prefabs file.

**Use it for:** Levels from authored rooms, like Spelunky or Binding of Isaac chunks.

```
python skills/procwright/scripts/pcg.py prefab --seed 1 --width 48 --height 32 --out prefab.txt
```

![prefab](images/prefab.png)

The image is `pcg.py sheet prefab --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
