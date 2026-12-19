# Room graph (Delaunay + MST + loops)

`rooms`: Rooms are Poisson-disc points; a Delaunay triangulation links neighbours, a minimum spanning tree keeps the level connected, and a share (`--loops`) of the leftover edges is added back so the map has cycles instead of a pure tree. Prints the rooms, the tree edges, the extra edges and the cycle count as JSON.

**Use it for:** The corridor layout of a dungeon or a station before you draw the rooms; tune `--loops` from 0 (tree, many dead ends) up to more circular routes.

```
python skills/procwright/scripts/pcg.py rooms --seed 1 --width 100 --height 60 --radius 9 --loops 0.15
```

![rooms](images/rooms.png)

The image is `rooms --seed 1 --width 100 --height 60 --radius 9`: blue rooms, black spanning-tree corridors, red loop edges added back.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
