# Crossword fills

`crossword`: lays 180-degree symmetric blocks so every entry runs 3 to 5 letters, then fills the grid by backtracking from a bundled two-tier word list: most-constrained slot first, forward checking, no word used twice. It prints the grid, numbered Across and Down entries and a stats line (block share, mean length, weak words). `--words` takes your own list, `--check grid.txt` re-checks a grid, `--range N` reports fill rate over seeds.

**Use it for:** daily puzzle pages, word-game levels, puzzle books.

```
python skills/procwright/scripts/pcg.py crossword --seed 1
```

![crossword](images/crossword.svg)

The image is seed 1: the filled 9x9 grid with its clue numbers.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
