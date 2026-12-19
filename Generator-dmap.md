# Dijkstra map

`dmap`: A multi-source Dijkstra map (Brogue style): the distance from the nearest source to every reachable floor cell, with optional glyph costs. With `--flee 1.2` the map is multiplied by -1.2 and relaxed again, so walking downhill leads away from the sources without running into dead ends. Prints reachability stats; `--out` writes the distances as base-36 digits.

**Use it for:** Monster chase and flee AI, depth-based pacing, finding the farthest point of a level for the exit or the boss.

```
python skills/procwright/scripts/pcg.py dmap cave.txt --out dist.txt
```

![dmap](images/dmap.png)

The image colours each floor cell of `cave --seed 1` by its distance from the first floor cell: yellow near, blue far.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
