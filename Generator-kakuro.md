# Kakuro (cross sums) puzzles

`kakuro`: lays out black and white cells (`--white` share, `--sym` 180-degree symmetry), splits runs longer than 9, fills digits 1-9 with no repeat per run by backtracking and takes each run's sum as its clue. `kaku_solve` propagates digit sets per run and branches, and the generator edits the grid until exactly one filling remains. `--blank` prints the unsolved puzzle; `--solve` counts fillings of an existing one.

**Use it for:** number puzzle books and apps.

```
python skills/procwright/scripts/pcg.py kakuro --seed 4 --blank
```

![kakuro](images/kakuro.png)

The image is seed 4 solved; black cells dark, the down sum bottom-left and the across sum top-right of each clue cell. At the defaults the kept puzzles are small (8 to 28 white cells over seeds 1-8), so seed 4 is shown.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
