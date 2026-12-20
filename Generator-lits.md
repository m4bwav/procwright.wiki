# LITS puzzles (lits.py)

`lits.py` (standard library, separate from `pcg.py`, built on `norinori.py`, since 0.97.0) makes LITS logic puzzles with exactly one answer.

**The rules.** The grid is cut into regions. Shade exactly four connected cells (a tetromino) in every region so that all shaded cells form one connected group, no 2x2 block is fully shaded, and two tetrominoes of the same shape (L, I, T or S, rotations and mirror images counting as the same) never share an edge across a region wall.

**How it works.** The answer is planted first: tetrominoes are added one at a time touching the shaded group, never closing a 2x2 block or touching a twin of their shape, until about 55% of the grid is shaded. Each tetromino seeds a region, and free cells join the region where they add the fewest new tetromino placements. The solver lists every placement inside each region, picks the region with the fewest left, filters the other regions' choices after each pick and prunes when the shaded cells can no longer join up. Then the region walls are annealed: one cell at a time changes region (both regions stay connected with at least four cells), and the move is kept when the solution count does not rise, until one answer is left. The final answer may differ from the planted one; every puzzle re-checks all the rules from the grids and demands a search count of exactly one.

**Use it for:** a daily puzzle feed, a pencil-puzzle app or book, a minigame, or a template for other region-shading puzzles.

```
python skills/procwright/scripts/lits.py gen --seed 1 --width 6 --height 6 --solution
```

```text
check: ok
A E E E E E
A A E C C E
B A A C E E
B A B C E D
B B B C E D
C C C C D D

A # # # # E
# # E C C E
B # # # E E
# A B # E #
# # # # E #
C C C # # #
lits 1: 6x6, 5 regions (IILLS), moves 2, layouts 1, search nodes 772
```

Letters are regions; `#` marks the answer.

```
python skills/procwright/scripts/lits.py sheet --seed 1 --count 4 --png lits.png
```

![lits](images/lits.png)

Expressive range over seeds:

```
python skills/procwright/scripts/lits.py range --seeds 20 --width 6 --height 6
```

```text
{
 "seeds": 20,
 "size": "6x6",
 "failed_checks": 0,
 "distinct": 20,
 "regions_p50": 5,
 "moves_p50": 13,
 "moves_max": 70,
 "layouts_max": 1,
 "nodes_p50": 1472,
 "nodes_max": 5422
}
```

Over 40 seeds at 8x8: 0 check failures, 40 distinct, 9 regions p50, about 1 s a puzzle. 10x10 takes 10 to 60 s.

Count the answers of your own puzzle (one letter or digit per cell, same letter = same region):

```
python skills/procwright/scripts/lits.py solve my-puzzle.txt
```

Knobs: `--width`, `--height` (4..16), `--density` (target shaded share, default 0.55), `gen --json`, `gen --png` (with `--solution` the answer is drawn beside it).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
