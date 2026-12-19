# Poisson-disc scatter

`poisson`: Bridson's algorithm: keep an active list, try up to 30 random candidates in the ring between r and 2r around an active point, and accept one only if no point lies within r (checked through a background grid of cell size r/sqrt 2). Points end up evenly spread with no clumps and no visible grid, in O(n).

**Use it for:** Trees, rocks, props, town sites, star fields: any scatter that must look natural but never overlap.

```
python skills/procwright/scripts/pcg.py poisson --seed 1 --width 96 --height 60 --radius 4 --out points.json
```

![poisson](images/poisson.png)

The image draws the points of `poisson --seed 1 --width 96 --height 60 --radius 4`.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
