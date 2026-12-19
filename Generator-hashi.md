# Hashi (bridges) puzzles

`hashi`: grows a spanning island network from one island, walking 2 or more cells over open water and landing a new island joined by 1 or 2 bridges. Each island shows its bridge total; a try is kept only when `hashi_count` finds exactly one bridging, and puzzles are graded easy, medium or hard by how much branching that needs. `--blank` prints islands only; `--solve` counts bridgings of an existing puzzle.

**Use it for:** bridge-building puzzle games, puzzle books.

```
python skills/procwright/scripts/pcg.py hashi --seed 1 --blank
```

![hashi](images/hashi.png)

The image is seed 1, islands as numbers, single bridges grey, double bridges dark.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
