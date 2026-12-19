# Minesweeper with no guessing

`minesweeper`: boards a logic-only solver clears from the first click, so the player never faces a 50/50.

**How it works:** mines are scattered at random outside the 3x3 around the first click. A solver then plays the board using only sound rules: zeros flood open, a number whose unknown neighbours equal its missing mines flags them, a satisfied number opens the rest, the subset rule between two overlapping numbers, and the total mine count at the end. While the solver is stuck, one unflagged mine on the stuck frontier moves to an unknown cell away from the opened area and the board is replayed, until it clears.

**Use it for:** minesweeper clones and minesweeper-like mechanics (hidden hazards with number hints) where a forced guess would feel unfair; daily puzzles with a known difficulty.

```
python skills/procwright/scripts/pcg.py minesweeper --seed 3 --width 30 --height 16 --mines 99
python skills/procwright/scripts/pcg.py minesweeper --range 20
python skills/procwright/scripts/pcg.py minesweeper --solve board.txt --click 4,4
```

The text output uses `*` for mines, digits for numbers and `.` for empty cells. `--json` adds the mine list, the click, the grade (easy: single-number rules only; medium: needed the subset rule; hard: needed the mine count) and the board's 3BV (fewest clicks to clear). `--solve` replays any board of `*` rows from `--click` and exits 1 if it needs a guess. `--range N` checks seeds 1..N: on beginner, intermediate and expert sizes every board clears, and expert boards need a median of 3 repairs.

![minesweeper](images/minesweeper.png)

The image is the seed-3 expert board (30x16, 99 mines); the green cell is the first click.

Trade-off: repairs push mines away from the opening, so the late board is a little denser than the start.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
