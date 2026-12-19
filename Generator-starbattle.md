# Star battle puzzles

`starbattle`: places 1 or 2 stars (`--stars`) per row, column and region with no two touching, grows one region per star, then counts placements with `star_count`. Random regions are rarely unique, so it repairs: it takes the second solution and moves a cell under one of its wrong stars into a neighbouring region, then recounts. `--blank` prints the regions alone; `--solve` counts placements of an existing region grid.

**Use it for:** logic puzzle apps, daily puzzle feeds.

```
python skills/procwright/scripts/pcg.py starbattle --seed 1 --size 8 --blank
```

![starbattle](images/starbattle.png)

The image is seed 1 (8x8, one star): regions tinted, stars red.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
