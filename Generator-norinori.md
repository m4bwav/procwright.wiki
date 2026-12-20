# Norinori puzzles (norinori.py)

`norinori.py` (standard library, separate from `pcg.py`, since 0.96.0) makes Norinori (dominion) logic puzzles with exactly one answer.

**The rules.** The grid is cut into regions. Shade cells so that every region holds exactly two shaded cells and every shaded cell touches exactly one other shaded cell side to side: the shaded cells form dominoes that never touch each other along an edge (corners may touch).

**How it works.** The answer is planted first: dominoes are packed greedily to about half the cells, each step taking the domino that rules out the fewest others (sparser packings gave big regions with hundreds of answers). Every shaded cell seeds a patch; the patches grow by random frontier steps and are paired into regions, preferring two cells from different dominoes, with an augmenting-path fallback so the pairing always succeeds. Then a propagate-and-branch search counts answers. While it finds a second one, a cell shaded only in that answer (or next to one) moves into a neighbouring region, keeping the move that leaves the fewest answers; regions are regrown, and at worst the dominoes re-packed, if that stalls. Every puzzle re-checks itself from the grids: regions connected, two shaded cells each, dominoes isolated, the search finds exactly the planted answer.

**Use it for:** a daily puzzle feed, a pencil-puzzle app, a minigame inside a larger game, or a scaffold for related region puzzles ([LITS](Generator-lits), [heyawake](Generator-heyawake)).

```
python skills/procwright/scripts/norinori.py gen --seed 1 --width 6 --height 6 --solution
```

```text
check: ok
A A B C C C
A A B D D E
F F B D E E
F F B D E E
G H B D D I
G H H H H I

# # B C # #
A A # # D E
# # B D # #
F F # # E E
# H B D D #
# H # # H #
norinori 1: 6x6, 9 regions, 18 shaded, repairs 1, regrows 0, search nodes 61
```

Letters are regions; `#` marks the answer.

```
python skills/procwright/scripts/norinori.py sheet --seed 1 --count 4 --png norinori.png
```

![norinori](images/norinori.png)

Expressive range over seeds:

```
python skills/procwright/scripts/norinori.py range --seeds 20 --width 6 --height 6
```

```text
{
 "seeds": 20,
 "size": "6x6",
 "failed_checks": 0,
 "distinct": 20,
 "regions_p50": 9,
 "repairs_p50": 1,
 "repairs_max": 14,
 "regrows_total": 0,
 "nodes_p50": 96,
 "nodes_max": 2837
}
```

Over 100 seeds at 8x8: 0 check failures, 100 distinct, 15 regions p50, about 1.2 s a puzzle (10x10 about 7 s).

Count the answers of your own puzzle (one letter or digit per cell, same letter = same region):

```
python skills/procwright/scripts/norinori.py solve my-puzzle.txt
```

Knobs: `--width`, `--height` (4..16), `--density` (target shaded share, default 0.5), `gen --json`, `gen --png` (with `--solution` the answer is drawn beside it).

## Difficulty grade (since 0.99.0)

Each puzzle gets a grade from the search nodes a fresh solve needs to prove its answer unique, scaled to 8x8: easy up to 50, medium up to 180, hard above. It shows in `gen`, `gen --json` (`grade`, `solve_nodes`), each `sheet` row and a `range` histogram. The puzzles themselves did not change.

```sh
python skills/procwright/scripts/norinori.py sheet --seed 1 --count 4 --png norinori.png
```

```text
1-1    regions 15 repairs   0 regrows  0 medium ok
1-2    regions 16 repairs   0 regrows  0 easy   ok
1-3    regions 14 repairs  26 regrows  1 medium ok
1-4    regions 15 repairs   1 regrows  0 hard   ok
```

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
