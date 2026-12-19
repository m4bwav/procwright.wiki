# Autotiling (47 blob, 16 Wang, corner)

`autotile`: Reads each cell's neighbours and picks the tile index: the 47-tile blob set (8 neighbours, corners only count when both sides are solid), the 16-tile Wang edge set, or the corner set on the dual grid (marching squares), with `--terrain` for several terrain levels. `--range` reports which tiles a generator actually uses.

**Use it for:** Turning a wall/floor grid into tile indices for a tilemap engine; finding which tiles of a set you really need to draw.

```
python skills/procwright/scripts/pcg.py autotile --gen cave --seed 1 --png tiles.png
```

![autotile](images/autotile.png)

The image is `autotile --gen cave --seed 1 --png`: each cell drawn 9x as the tile picked for it.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
