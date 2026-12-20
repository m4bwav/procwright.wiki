[Back to Commands](Commands)

# Dungeons and caves

Rooms, corridors, caves and dungeon structure. Each example is copied from a real run; see [Commands](Commands) for the versions used.

### cave

Cellular-automata cave. Options: `--seed`, `--width`, `--height`, `--out`. An example with its output is on [Getting started](Getting-Started).

### bsp

Binary space partition: rooms joined by corridors. Options as for `cave`.

```sh
python pcg.py bsp --seed 4 --width 40 --height 14
```

```text
########################################
###############.....####################
###############.....####################
###############.....###.......##########
###############.....###.......######...#
###############.....###.......######...#
###############...............######...#
####....#######.....###.......######...#
####....#######.....###...............##
####....#######.....###.......##########
####................###.......##########
####....#######.....###.......##########
####....###############.......##########
########################################
```

### walk

Drunkard walk. Options as for `cave`.

```sh
python pcg.py walk --seed 1 --width 30 --height 10
```

```text
##############################
##############......#######..#
#################...#######..#
################....#######..#
###############.......##..#..#
###############.......#......#
##############...............#
##############...............#
#############................#
##############################
```

### sieve

Polyomino room sieving (two-pass room fitting from "The Labyrinth"). Since 0.13.0. A drunkard walk grows one blob on a coarse grid of 4-tile cells, a sieve pass cuts the blob greedily into rectangular rooms (3x3 cells down to 1x1, larger weighted higher), and a random spanning tree over room adjacency puts one door in each linked wall. One region by construction; rooms differ in size and never overlap. Options as for `cave`; works with `range sieve` and `sheet sieve`. A map smaller than two cells each way comes out all wall.

```sh
python pcg.py sieve --seed 7 --width 33 --height 17
```

```text
#################################
#####################...........#
#####################...........#
#####################...........#
#####################...........#
#############...................#
#############.......#...........#
#############.......#...........#
#####################.#########.#
#########...#########...#...#...#
#########...#########...#...#...#
#########...#########...#.......#
#########...#########...#######.#
#########...#.......#...#####...#
#########...#.......#...#####...#
#########...............#####...#
#################################
```

### ruin

Ruined dungeon. Since 0.14.0. A `sieve` room layout, then three `weather` passes: each pass an inner wall tile crumbles to floor with chance 35% times the share of its eight neighbours that are floor, and only if it touches floor orthogonally. Exposed corners and thin walls go first, solid rock stays, floor never turns back to wall and the border is never touched, so the map stays one region and no sealed pockets appear. Options as for `cave`; works with `range ruin` and `sheet ruin`. In Python, `pcg.weather(grid, seed, passes=3, strength=35)` applies the same decay to any grid.

```sh
python pcg.py ruin --seed 7 --width 33 --height 17
```

```text
#################################
#####################...........#
#####################...........#
#####################...........#
###############.#####...........#
#############...................#
#############...................#
#############...................#
##########.#.#...#.##.##..####..#
#########....##.####........#...#
########.....########.......#...#
########....########............#
#########...#.####.##....#.##...#
#########...#.......#....###....#
#########...#...........#####...#
#########...............#####...#
#################################
```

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

### herringbone

Sean Barrett's herringbone Wang tiles. Since 0.24.0. Bricks of 2x1 units (a unit is 6 cells) lie in a herringbone: unit (u, v) belongs to a horizontal brick when (u - v) mod 4 is 0 or 1, a vertical one otherwise. Every shared unit edge is open or shut by a coordinate hash, so both bricks agree whatever order they are built in, and each brick draws one of 4 tile variants for its kind and edge signature. The largest region is kept. The rectangular tiles hide the visible grid that square Wang tiles show. Works with `range` and `sheet`.

```sh
python pcg.py herringbone --seed 1 --width 36 --height 18
```

```text
####################################
###.......######.####..#############
######....######.##....#############
###.................#..............#
###.#################.####.........#
###.#################.###########.##
###.#################.###########.##
###.##########...####.###########..#
###.##########...####.###..######..#
#...###########.#####.###..######..#
#...#####.......#####.###....####..#
#...#####.###########.###....####.##
#...#####.###########.#####..####.##
#...#####.###########.#####..####.##
#...#####..#####....#.#####..###..##
#.#.#####.............#####........#
###.#####..####....########.####...#
####################################
```

### floorplan

Building interiors by recursive room subdivision. Since 0.26.0. The footprint (optionally L-shaped, by cutting a corner room) is split with one-tile walls until rooms are 3-9 cells a side. Doors `+` follow a spanning tree over neighbouring rooms plus one loop door, and the front entrance sits on the bottom wall, so every room is reachable. Works with `range` and `sheet`.

```sh
python pcg.py floorplan --seed 1 --width 30 --height 14
```

```text
##############################
###########....#.......#.....#
###########....#.......#.....#
###########....#.......+.....#
###########+####.......#.....#
###########....#.......#.....#
#.........#....#.......#####+#
#.........#....+.......#.....#
#.........#....#########.....#
#.........#....#.......#.....#
#.........+....#.......#.....#
#.........#....#.......+.....#
#.........#....+.......#.....#
############+#################
```

### rogue

Classic Rogue (1980) layout. Since 0.10.0. The map is split into a 3x3 grid with one room per cell; neighbouring cells are joined by a random spanning tree plus one extra link (a loop), with L-shaped corridors between room centres, so the map is one region by construction. Options as for `cave`; works with `range rogue` and `sheet rogue`.

```sh
python pcg.py rogue --seed 7 --width 40 --height 18
```

```text
########################################
########################################
##...###################################
##..................#########....#######
##...#.#######......#########....#######
######.########################.########
######.####################.........####
###......##########.................####
###.......................#.........####
###......##########.......#####.########
######################.########.########
######################.########.########
####.........#########.########.########
####.........#########....#####.......##
########..............................##
########################################
########################################
########################################
```

### rooms

Rooms placed by Poisson scatter, joined by a Delaunay triangulation cut down to its minimum spanning tree, with a share of the other edges added back as loops (`--loops`). It prints room centres, the Delaunay edge count, the tree, the extra edges, the final edge list and the number of cycles. Shortened here:

```sh
python pcg.py rooms --seed 5 --width 60 --height 40 --radius 9
```

<!-- outputs: skip (abridged: the full line lists 20 rooms and 23 edges) -->
```text
{"rooms": [[48.3301, 25.6065], [49.4511, 13.5737], ...], "delaunay": 48, "mst": [[0, 10], ...], "extra": [[1, 5], [4, 12], [6, 19], [11, 16]], "edges": [...], "cycles": 4}
```

### prefab

Dungeon prefab stitching, a grid generator. Since 0.34.0. Room templates carry door sockets `+` on their rim; each is tried in every distinct 90-degree rotation. From a centred start room an open socket is picked, a rotated prefab with an opposite-facing socket is aligned onto it and rejected if it leaves the map or lands on floor already placed (shared walls are allowed); after 30 failed tries the socket is sealed with `#`, and leftover sockets are sealed at the end. Every room joins through a door to a room already placed, so the map is a connected tree. `--prefabs file.txt` loads your own templates (a blank line between them; a template with no rim `+` is an error), `--rooms` caps the count, `--stats` prints the checks. Works with `range` and `sheet`.

`--range N` re-checks every seed independently: re-stamps the rooms (no floor overlap), checks each door has floor on both sides and that all floor is one region.

```sh
python pcg.py prefab --range 20
```

```json
{"seeds": 20, "rule_breaks": 0, "disconnected": 0, "rooms_min": 6, "rooms_p50": 40, "rooms_max": 40, "overlap_rejections": 4121, "distinct": 20}
```
