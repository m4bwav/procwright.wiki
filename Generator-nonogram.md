# Nonogram (picross) puzzles

`nonogram`: draws a picture (`--fill` black share, `--smooth` majority passes for blobby shapes, `--sym` mirror), takes run-length clues per row and column, then line-solves from blank. If cells stay unknown, one is flipped and the clues recomputed (up to `--edits`), else a new picture (`--tries`). Kept puzzles are line-solvable, so the answer is unique. `--solve file.json` counts solutions of an existing clue set.

**Use it for:** picross games, daily puzzles, printable activity sheets.

```
python skills/procwright/scripts/pcg.py nonogram --seed 1 --width 15 --height 15
```

![nonogram](images/nonogram.png)

The image is seed 1 solution with its row and column clues.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
