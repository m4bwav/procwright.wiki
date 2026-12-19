# Slitherlink loop puzzles

`slitherlink`: grows a cell region (`--fill`, default half the grid) that keeps the outside connected and avoids diagonal checkerboards, so its boundary is one simple loop. Every cell gets its count of loop edges (0-3), then clues are removed in seeded order while `slither_count` still finds exactly one loop. `--blank` prints the puzzle without the loop; `--solve` counts loops of an existing clue grid.

**Use it for:** pen-and-paper loop puzzles, logic puzzle apps.

```
python skills/procwright/scripts/pcg.py slitherlink --seed 1 --blank
```

![slitherlink](images/slitherlink.png)

The image is seed 1, the loop red over the remaining clues.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
