# Heyawake puzzles (heyawake.py)

`heyawake.py` (standard library, separate from `pcg.py`, built on `norinori.py`, since 0.98.0) makes Heyawake logic puzzles with exactly one answer.

**The rules.** The grid is cut into rectangular rooms, some with a number. Shade cells so that a numbered room holds exactly that many shaded cells, no two shaded cells touch side to side, all unshaded cells join up side to side, and no straight run of unshaded cells in a row or column crosses more than one room wall.

**How it works.** Random guillotine cuts split the grid into rooms of up to nine cells. The answer comes from the solver itself: run with no clues on a seeded cell order, shading first, its first answer is dense and obeys every rule. Every room gets its count. While the search finds a second answer, a room holding a cell where the two answers differ is cut in two (only cuts that keep the answer legal), which adds a clue. Once the answer is unique, clues are dropped in seeded order as long as it stays unique. Propagation: shaded cells whiten their neighbours, room counts fill in, a wall-crossing run with one open cell shades it, and white cells that can no longer join up prune the branch.

**Use it for:** a daily puzzle feed, a pencil-puzzle app or book, or a minigame inside a larger game.

```
python skills/procwright/scripts/heyawake.py gen --seed 1 --width 6 --height 6 --solution
```

```text
A A A A B B
C C D D E F
C C G G E F
H H G G I I
J J J J K K
L L M M M M

A=2
B=1

# A # A B #
C C D # E F
C # G G E #
# H # G # I
J J J J K K
L # M # M #
heyawake 1: 6x6, 13 rooms, 2 clues, 12 shaded, splits 0, layouts 1, search nodes 385
```

Letters are rooms, `A=2` is a clue, `#` marks the answer.

```
python skills/procwright/scripts/heyawake.py sheet --seed 1 --count 4 --png heyawake.png
```

![heyawake](images/heyawake.png)

Expressive range over seeds:

```
python skills/procwright/scripts/heyawake.py range --seeds 20 --width 6 --height 6
```

```text
{
 "seeds": 20,
 "size": "6x6",
 "failed_checks": 0,
 "distinct": 20,
 "rooms_p50": 12,
 "clues_p50": 4,
 "splits_p50": 2,
 "splits_max": 12,
 "layouts_max": 3,
 "nodes_p50": 770,
 "nodes_max": 1895
}
```

Over 20 seeds at 8x8: 0 check failures, 20 distinct, 19 rooms and 6 clues p50, about 0.3 s a puzzle; 10x10 takes about 1 s.

Count the answers of your own puzzle (room letters, a blank line, then one `letter=count` line per numbered room):

```
python skills/procwright/scripts/heyawake.py solve my-puzzle.txt
```

Knobs: `--width`, `--height` (4..14), `--clues min|all` (drop spare clues, or number every room), `gen --json`, `gen --png` (with `--solution` the answer is drawn beside it).

Since 0.99.0 (heyawake.py 0.1.1) a clue in a shaded cell of the answer image is drawn light yellow on the dark fill; it was red on navy and hard to read.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
