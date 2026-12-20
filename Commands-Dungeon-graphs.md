[Back to Commands](Commands)

# Dungeon graphs

Key-and-lock puzzles, cyclic layouts and mission graphs for dungeons. Each example is copied from a real run; see [Commands](Commands) for the versions used.

### lockkey

Lock-and-key dungeon, built mission first (Dormans). Since 0.15.0. A `sieve` room tree gets a start `S` in a random room and an exit `E` in the room farthest from it. Up to three doors `A`, `B`, `C` sit on tree edges spread along the S-to-E path; key `a` opens `A` and so on. Each key lies in a room the previous door opens but before its own door, side branches first, so the player detours. Rooms join only through one-tile doors in a tree, so every door is a true gate: the map is solvable, and removing any key makes it unsolvable. Check one with `keylock`. Options as for `cave`; `range lockkey` adds `locks` and `solve_steps` (the shortest full solve, keys included).

```sh
python pcg.py lockkey --seed 3 --width 41 --height 21 --out lk.txt
python pcg.py keylock lk.txt
```

```text
#########################################
#########..E#.......#####.......#.......#
#########...#.......#####.......#.......#
#########...Cc......#####.........S.....#
##################B######.......#.#######
#################..b....#.......#...#...#
#################.......#.......#.......#
#################.......A.......#...#...#
###############################.#####...#
#########################...........#...#
#########################...........#...#
#########################...........#...#
#########################...........##.##
#####################...#...........#...#
#####################...#...........#...#
#####################...............#...#
#####################...#.####.##########
#####################...#...#..........a#
#####################...#...#.......#...#
#####################...#...#.......#...#
#########################################
```

```json
{"solvable": true, "steps": 73, "keys_used": ["a", "b", "c"]}
```

### cyclic

Lock-and-key cycle, after Joris Dormans' cyclic dungeon generation. Since 0.16.0. Built on a `sieve` room tree like `lockkey`: `S` in a random room, `E` in the farthest room behind door `A`. One extra door closes the longest loop on S's side of `A` and is a one-way valve, `>` or `<`: it opens from the loop's deep end back toward `S`, never the other way. Key `a` sits in the deepest loop room, so the player walks out along the loop, takes the key and returns through the valve as a shortcut. `keylock` honours valves (a valve tile is entered and left only in its arrow's direction); `range cyclic` adds `valves` to `locks` and `solve_steps`. Options as for `cave`.

```sh
python pcg.py cyclic --seed 3 --width 41 --height 21 --out cy.txt
python pcg.py keylock cy.txt
```

```text
#########################################
#########...#.......#####.......#.......#
#########...#.......#####.......#.......#
#########...........#####...............#
##################.######.......#.#######
#################.......#.......#...#...#
#################......S#.......#......a#
#################...............#...#...#
###############################.#####...#
#########################...........#...#
#########################...........<...#
#########################...........#...#
#########################...........##A##
#####################...#...........#E..#
#####################...#...........#...#
#####################...............#...#
#####################...#.####.##########
#####################...#...#...........#
#####################...#...#.......#...#
#####################...#...#.......#...#
#########################################
```

```json
{"solvable": true, "steps": 33, "keys_used": ["a"]}
```

### mission

Mission graph rendered onto rooms, after Joris Dormans: the mission comes first, then the space. Since 0.17.0. A rewrite grammar builds the graph: a chain S, five task rooms, E; the `lock` rule turns a main-path edge into door `A` or `B` and hangs its key as a side room before it; the `loop` rule adds a four-room cycle beside an open edge (grids only embed even cycles). The graph is embedded on 7-tile cells by backtracking, one room per node and one corridor per edge, so locks stay true gates. If the graph does not fit, loops, then locks, then length are dropped. In Python, `pcg.mission_graph(seed, length, locks, loops)` returns the graph itself. Options as for `cave`; `range mission` adds `locks` and `solve_steps`.

Since 0.21.0 `mission` also takes `--length`, `--locks` and `--loops` (defaults 5, 2, 2) and two more mission rules. `--valves N` turns N loops into one-way returns: a valve `>` or `<` sits on a horizontal corridor of the loop's side path and lets the player through only from the deeper room back toward S (a Dormans valve). `--secrets N` adds up to N hidden shortcuts `%` between rooms on neighbouring cells that are three or more steps apart in the graph and share a lock region, so a secret never skips a door. `keylock` walks through `%` by default; in Python, `pcg.keylock(g, secrets=False)` treats them as wall, and `range` reports `secrets` and `solve_steps_no_secrets`. `--json` prints the graph (nodes, edges as `[a, b, kind]` where kind is empty, a door letter, `>` for a valve passable from a to b, or `%`; rules; cell positions), the grid and the `keylock` result. `pcg.mission_plan(...)` returns `(grid, graph)`. Without the new flags the output is the same as 0.20.0.

```sh
python pcg.py mission --seed 3 --width 61 --height 33 --valves 1 --secrets 1 --json
```

```sh
python pcg.py mission --seed 4 --width 61 --height 33 --out m.txt
python pcg.py keylock m.txt   # sample below drops all-wall rows
```

```text
########......###############################################
########......###############################################
########......###############################################
########......###############################################
########.....a###############################################
##########.##################################################
#.....###....###....##.....##################################
#.....###....###....##.b...##################################
#...................##.....##################################
#.....###....###....##.....##################################
#.....###....###....##.....##################################
#.....####.#####.S..####.####################################
###.######.#############.####################################
##....###.....##########.####################################
##....###.....##....###.....#################################
##...................A......#################################
##....###.....##....###.....#################################
##....###.....##....###.....#################################
#########.....###.#####.....#################################
##########.######.######B####################################
#########.....#.....##.....###....###########################
#########.....#.....##.....###....###########################
#########...........##............###########################
#########.....#.....##.....###..E.###########################
#########.....#.....##.....###....###########################
#########.....#.....##.....##################################
```

```json
{"solvable": true, "steps": 79, "keys_used": ["a", "b"]}
```
