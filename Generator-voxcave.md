# 3D voxel caves (voxcave.py)

`voxcave.py` (standard library, separate from `pcg.py`) builds 3D caves: `ca` smooths random rock with a cellular automaton on the 26-neighbourhood, `worms` carves branching Perlin-worm tunnels. Every run prints air share, 6-connected region count, largest-region share and vertical reach; `--connect keep` fills stray pockets, `--connect tunnel` digs them into the main cave; `--sheet out.png` draws every Z slice (floors you can stand on drawn brighter); `range --seeds N` gives expressive range.

**Use it for:** voxel games, 3D dungeon volumes, mining levels.

```
python skills/procwright/scripts/voxcave.py ca --seed 1 --width 48 --height 48 --depth 8 --connect tunnel --sheet caves.png
```

![voxcave](images/voxcave.png)

The image is that command's sheet: the eight Z slices of one connected cave.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
