# Sokoban puzzles

`sokoban`: a walled room, boxes placed on goals, then `--pulls` reverse moves (walk, or pull a box) from the solved state. Every candidate is solved forward by `soko_solve`, a BFS over pushes that keeps boxes off dead cells, so each kept level is proven solvable; the fewest pushes is its difficulty and the hardest of `--tries` rooms wins. `--out` writes an XSB file, `--solve file.xsb` solves an existing level, and `--populate` adds enemies and treasure without changing the push count.

**Use it for:** box-pushing puzzle games, puzzle rooms inside a dungeon.

```
python skills/procwright/scripts/pcg.py sokoban --seed 1 --boxes 3 --out level.xsb
```

![sokoban](images/sokoban.png)

The image is seeds 1-4; walls dark, goals gold, boxes brown, box on goal green, player red.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
