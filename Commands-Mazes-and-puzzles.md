[Back to Commands](Commands)

# Mazes and puzzles

Mazes and logic puzzles with one answer. Each example is copied from a real run; see [Commands](Commands) for the versions used.

### maze

Perfect maze by an iterative recursive backtracker: cells sit on odd coordinates, so every floor cell is reachable by exactly one route (a spanning tree). Use odd width and height. Since 0.5.0. Options as for `cave`; works with `range maze` and `sheet maze`.

```sh
python pcg.py maze --seed 7 --width 31 --height 11
```

```text
###############################
#.......#.............#.......#
#.###.#.###.#########.###.#.#.#
#.#...#.#...#.#.....#...#.#.#.#
###.###.#.###.#.###.###.#.#.#.#
#...#...#...#.#...#.#...#.#.#.#
#.###.#####.#.###.#.#.###.#.#.#
#...#...#...#.....#.#...#.#.#.#
#.#.###.#.###.#####.###.###.#.#
#.#...#...#.......#.........#.#
###############################
```

### prim

Perfect maze by randomized Prim. Since 0.11.0. Starts from one cell and opens a random frontier wall each step, so like `maze` every floor cell is reachable by exactly one path, but the texture is bushier: many short dead ends and shorter start-to-exit paths than the backtracker's long corridors. Options as for `maze`; works with `range prim` and `sheet prim`.

```sh
python pcg.py prim --seed 7 --width 21 --height 11
```

```text
#####################
#...#.....#.....#.#.#
###.#####.#.#####.#.#
#.............#.#...#
#####.#.#.#####.#.###
#.....#.#.......#...#
#.#.#.###.#.#.###.###
#.#.#...#.#.#.....#.#
#.###.#####.#.###.#.#
#.#...#.....#...#...#
#####################
```

### nonogram

Picross puzzles with a unique, guess-free solution. Since 0.53.0. A seeded picture (`--fill` black share, `--smooth` majority passes so shapes are blobs, `--sym` mirrors it left-right) gives run-length clues per row and column. An exact line solver keeps the cells every placement of a line's clue agrees on, rows and columns in turn until nothing changes. While cells stay unknown the generator flips the picture at one of them and tries again (`--edits` per picture, `--tries` pictures), so every kept puzzle is solvable by line logic alone and therefore unique. Every run re-checks: clues re-derived from the picture, solutions counted by a branching search (cap 2), line solving re-run; `rule_breaks` must be empty. `--json` gives clues and solution, `--solve clues.json` (`{"rows": [[3], [1, 1]], "cols": [...]}`) counts the solutions of your own puzzle.

```sh
python pcg.py nonogram --seed 2 --width 10 --height 10
```

```text
  |                 2            
  |  0  0  0  0  0  2  6  5  3  2
---------------------------------
0 |  .  .  .  .  .  .  .  .  .  .
3 |  .  .  .  .  .  #  #  #  .  .
5 |  .  .  .  .  .  #  #  #  #  #
4 |  .  .  .  .  .  .  #  #  #  #
3 |  .  .  .  .  .  .  #  #  #  .
3 |  .  .  .  .  .  #  #  #  .  .
2 |  .  .  .  .  .  #  #  .  .  .
0 |  .  .  .  .  .  .  .  .  .  .
0 |  .  .  .  .  .  .  .  .  .  .
0 |  .  .  .  .  .  .  .  .  .  .
```

```sh
python pcg.py nonogram --range 20
```

```json
{"seeds": 20, "made": 20, "rule_breaks": 0, "distinct": 20, "edits_p50": 0, "edits_max": 3, "sweeps_p50": 5, "sweeps_max": 9, "fill_p50": 0.48}
```

`sweeps` (passes of the line solver) is a rough difficulty. `--smooth 0` draws noise pictures that need more repair: edits p50 3, sweeps p50 10.

### sokoban

Box-pushing puzzles, each proven solvable. Since 0.35.0. A room gets border walls and scattered interior walls (largest region kept), `--boxes` boxes start on goals, and `--pulls` reverse moves scramble them (walk, or pull the box behind you). Every candidate then goes through a push-optimal BFS solver (state = box set plus the smallest cell the player can reach; dead cells pruned); the fewest pushes is the difficulty, and of `--tries` rooms the hardest wins. Output is XSB text: `#` wall, `.` goal, `$` box, `*` box on goal, `@` player, `+` player on goal. `--json` adds the push list (`6,5U` = push the box at 6,5 up), `--solve level.xsb` solves your own level, `--limit` caps solver states.

```sh
python pcg.py sokoban --seed 1
```

```text
#########
#.      #
##      #
#*   #  #
#.  #   #
#    $$##
#   # @ #
#########
```

`--range N` replays each stored solution (the player must walk to every push) and re-solves for the same push count.

```sh
python pcg.py sokoban --range 20
```

```json
{"seeds": 20, "levels": 20, "no_level": 0, "rule_breaks": 0, "distinct": 20, "pushes": {"min": 12, "p50": 15, "p90": 18, "max": 20}}
```

Enemies and coins, since 0.49.0: `--populate` adds `--enemies` enemies `m`, which block like walls, and `--treasure` coins `t`. An enemy cell is kept only if the level still solves in the same number of pushes with it walled off; a coin goes only where the player can walk at the start and no box passes during the solution. The JSON gets `items` and `rule_breaks` from a re-check that reads the text back, replays the solution and solves again.

```sh
python pcg.py sokoban --seed 3 --populate --json
python pcg.py sokoban --range 20 --populate
```

```text
#########
#.      #
#.  ##$ #
#.      #
#mt  @$ #
#mt # $ #
##t #   #
#########
```

```json
{"seeds": 20, "levels": 20, "rule_breaks": 0, "enemies_min": 2, "enemies_total": 40, "treasure_min": 0, "treasure_total": 54}
```

### hashi (bridges puzzles)

Hashiwokakero: connect numbered islands with single or double straight bridges so every island has its number, no bridges cross, and all islands join up. `hashi` grows a spanning network (each new island lands 2+ cells away over open water, never beside another island), writes each island's bridge total, and keeps the try only when the search finds exactly one bridging. Grade: easy when propagation alone solves it, medium or hard by search nodes per island.

```sh
python pcg.py hashi --seed 1
python pcg.py hashi --seed 3 --blank --out puzzle.txt
python pcg.py hashi --solve puzzle.txt
python pcg.py hashi --range 20 --width 13 --height 13 --islands 30
```

```text
2.3-3..1.
H.H.H..|.
3.H.3-2|.
|.H...||.
|.H...1|.
5=5----3.
H......|.
H.1----2.
2........
```

`-`/`|` are single bridges, `=`/`H` double. `--solve` reads rows of island totals (1-8, `.` for water) and prints the solution count and bridges; exit 0 only when unique. Over 20 seeds at 13x13 with 30 islands: 20 made, 0 rule breaks, 20 distinct, 13 easy and 7 medium.

### norinori.py (Norinori puzzles)

Separate script. Shade two cells per region so the shaded cells form side-isolated dominoes; every puzzle has exactly one answer, checked by search.

```
python norinori.py gen --seed 1 --solution --png nori.png
python norinori.py sheet --seed 1 --count 4 --png norinori.png
python norinori.py range --seeds 100
python norinori.py solve my-puzzle.txt
```

### lits.py (LITS puzzles)

Separate script, built on norinori.py. Shade one L, I, T or S tetromino per region, all connected, no 2x2 block, no same-shape tetrominoes touching; every puzzle has exactly one answer, checked by search.

```
python lits.py gen --seed 1 --solution --png lits.png
python lits.py sheet --seed 1 --count 4 --png lits.png
python lits.py range --seeds 40
python lits.py solve my-puzzle.txt
```

### heyawake.py (Heyawake puzzles)

Separate script, built on norinori.py. Shade cells so numbered rooms hold that many, shaded cells never touch side to side, white cells stay connected and no white run crosses two room walls; every puzzle has exactly one answer, checked by search.

```
python heyawake.py gen --seed 1 --solution --png heyawake.png
python heyawake.py sheet --seed 1 --count 4 --png heyawake.png
python heyawake.py range --seeds 50
python heyawake.py solve my-puzzle.txt
```
