Every `pcg.py` subcommand in 0.25.0. Each example ran against the `v0.4.0` tag (maze, dla and spacecol against `v0.7.0`, loot against `v0.8.0`, dmap against `v0.9.0`), from a folder holding `pcg.py` and copies of the files in `skills/procwright/examples/`. Run `pcg.py <command> -h` for the full option list.

## Generators

### seed

Derives a stable 64-bit sub-seed from a master seed and any number of labels, so each subsystem gets its own stream.

```sh
python pcg.py seed 42 world chunk 3 7
```

```text
14832156144211178500
```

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

### dla

Diffusion-limited aggregation: random walkers stick when they touch the cluster until about 30% of the grid is floor, giving coral or lightning branches. Since 0.6.0. Options as for `cave`; works with `range dla` and `sheet dla`.

```sh
python pcg.py dla --seed 7 --width 31 --height 11
```

```text
###############################
########.##..########.#########
########......#####.#..########
###.#.####.#...###....#########
###......#.....#.#.############
#####......##............######
#####.#.##.#...........########
######..#####.#####....########
######.############.##.########
###############################
###############################
```

### spacecol

Space colonization (Runions et al. 2007): attractor points pull branch tips up from the bottom middle; a tip removes attractors within 2 cells. Gives a tree or root system. Since 0.7.0. Options as for `cave`; works with `range spacecol` and `sheet spacecol`.

```sh
python pcg.py spacecol --seed 7 --width 31 --height 11
```

```text
###############################
###############################
###############################
################.##########.###
##.####.#######..###.#####..###
##..###.#######.####.#####.####
###.....#######.............###
#######..######.###############
########............###########
###############.###############
###############################
```

### noise

Noise field to PNG, with its statistics printed. `--kind` is `perlin`, `value`, `worley` or `simplex`; `--octaves`, `--lacunarity` and `--gain` shape the fBm; `--ridged` folds it into ridges; `--warp` sets the domain-warp strength (2 to 4 is a good start).

```sh
python pcg.py noise --seed a --warp 3 --width 128 --height 128 --out terrain.png
```

```text
{"min": -0.434724, "max": 0.34942, "mean": -0.012531, "note": "PNG is min-max normalised; raw range shown here. Do not assume noise spans [-1,1]."}
```

```sh
python pcg.py noise --seed a --kind simplex --ridged --width 64 --height 64 --out ridged.png
```

```text
{"min": 0.001686, "max": 1.0, "mean": 0.243981, "note": "PNG is min-max normalised; raw range shown here. Do not assume noise spans [-1,1]."}
```

### erode

Droplet hydraulic erosion of an fBm heightmap. `--before` also writes the heightmap as it was before erosion.

```sh
python pcg.py erode --seed 2 --size 128 --drops 20000 --out eroded.png
```

```text
{"drops": 20000, "moved": 415.8775, "out": "eroded.png"}
```

`--thermal N` (since 0.3.0) runs N thermal-erosion passes after the droplets: wherever a slope is steeper than `--talus`, material slides downhill. It conserves mass and softens the cliffs droplets leave. The droplet result is unchanged; `thermal_moved` is added only when the flag is given.

```sh
python pcg.py erode --seed 2 --size 128 --drops 20000 --thermal 30 --out eroded.png
```

```text
{"drops": 20000, "moved": 415.8775, "out": "eroded.png", "thermal_moved": 20.849}
```

### voronoi

Since 0.3.0. Nearest-site regions over a grid, written as a PNG. `--relax N` runs N Lloyd steps (each site moves to its region's centroid); 2 or 3 steps even out the cells. `area_cv` is the coefficient of variation of region areas: lower means more even cells.

```sh
python pcg.py voronoi --seed 7 --sites 12 --relax 2 --out vor.png
```

```text
{"sites": 12, "relax": 2, "min_area": 212, "max_area": 728, "area_cv": 0.328, "out": "vor.png"}
```

### path

Since 0.3.0. A* over a grid file from `cave`, `bsp` or `walk`. `--start` and `--goal` take `x,y` and default to the first and last floor cells. `--costs` is JSON mapping glyphs to step costs; `null` blocks a glyph, e.g. `{"~":5,"^":null}`.

```sh
python pcg.py bsp --seed 3 --width 30 --height 16 > d.txt
python pcg.py path d.txt
```

```text
{"start": [4, 1], "goal": [28, 14], "cost": 41, "steps": 41}
```

### dmap

Since 0.9.0. A Dijkstra map (the Brogue technique): the step cost from every floor cell to the nearest source, over a grid file from `cave`, `bsp`, `walk` or `maze`. `--sources` takes `x,y;x,y` and defaults to the first floor cell; `--costs` works as for `path`. `farthest` is the cell with the highest distance, a good place for an exit or a boss. `--flee 1.2` turns it into a safety map: distances are multiplied by -1.2 and relaxed again, so a monster rolling downhill runs away but routes around dead ends. `--out` writes the distances as base-36 digits (capped at `z`, `#` wall, `?` unreachable).

```sh
python pcg.py cave --seed 7 --width 30 --height 12 --out cave.txt
python pcg.py dmap cave.txt --out d.txt
```

```text
{"sources": [[12, 2]], "reachable": 173, "unreachable": 0, "max": 21, "farthest": [26, 9], "mean": 11.006}
```

`d.txt` then starts:

```text
##############################
##############################
############0123#######defg###
###########2123456789abcdefg##
######87654323456789abcdefgh##
```

### poisson

Bridson Poisson-disc points, written to `--out` as JSON. The printed `min_spacing` is measured on the result, so it proves no two points are closer than `--radius`.

```sh
python pcg.py poisson --seed 3 --width 50 --height 50 --radius 8 --out pts.json
```

```text
{"count": 30, "min_spacing": 8.1164, "radius": 8.0}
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

### wfc

Simple tiled wave function collapse from a JSON tileset. `--restarts` caps the retries after a contradiction; the first line says how many were used.

```sh
python pcg.py wfc pipes.json --seed 2 --width 12 --height 6
```

```text
restarts used: 0
-+------+-+-
.|......|.|.
.|......|.|.
.|......|.|.
.|......|.|.
.|......|.|.
```

### lsys

Expands an L-system. `--rules` is JSON; `--svg` also draws it with a turtle at `--angle`.

```sh
python pcg.py lsys --axiom F --rules '{"F":"F[+F]F[-F]F"}' -n 2
```

```text
F[+F]F[-F]F[+F[+F]F[-F]F]F[+F]F[-F]F[-F[+F]F[-F]F]F[+F]F[-F]F
```

### grammar

Expands a Tracery-style JSON grammar from `--origin`.

```sh
python pcg.py grammar tale.json -n 3 --seed 1
```

```text
A tinker found an owl feather in the sunken library.
The miller found an owl feather in the pine hollow.
In the pine hollow, a tinker lost an iron key.
```

`--lint` lists symbols that are used but never defined, and rules no path reaches:

```sh
python pcg.py grammar tale.json --lint
```

```text
{"undefined": [], "unreachable": []}
```

### markov

Names from a word list, order `--order`, with every training word left out.

```sh
python pcg.py markov names.txt -n 8 --seed 1
```

```text
{"names": ["garic", "orund", "rowen", "quillowen", "peren", "faelowen", "faelen", "faelon"], "tries": 11, "note": "training words excluded"}
```

### loot

Draws from a JSON table of `{item: integer weight}`. Since 0.8.0. `--mode roll` draws each pick independently, `bag` deals a shuffled bag holding every item `weight` times and refills it when empty, and `prd` (pseudo-random distribution) takes exactly two entries, hit then miss: the hit chance starts low and rises after every miss, so the long-run rate matches the weights but droughts stay short. `--stats` prints counts and the longest run without each item, leaving out the draws.

```sh
python pcg.py loot loot.json -n 10 --seed 1 --mode bag
```

```text
{"n": 10, "counts": {"sword": 1, "potion": 6, "gold": 3}, "longest_drought": {"sword": 7, "potion": 2, "gold": 2}, "draws": ["potion", "potion", "gold", "potion", "potion", "gold", "potion", "sword", "gold", "potion"]}
```

with `loot.json` = `{"sword": 1, "potion": 6, "gold": 3}`. Over 1000 draws at seed 1, `roll` let the sword go 55 draws without dropping; `bag` capped it at 17. For a 1-in-5 crit (`{"crit": 1, "miss": 4}`, 10000 draws, seed 1), `prd` gave 2018 crits with a longest drought of 12, against 35 for `roll`:

```sh
python pcg.py loot crit.json -n 10000 --seed 1 --mode prd --stats
```

```text
{"n": 10000, "counts": {"crit": 2018, "miss": 7982}, "longest_drought": {"crit": 12, "miss": 4}}
```

### rhythm

Music sequences. Since 0.27.0. Drum voices `name:hits[:rotation]` (default `kick:4,snare:2:4,hat:7:1`) are laid by Bjorklund's algorithm, the Euclidean rhythms Toussaint showed behind many traditional patterns: E(3,8) is `x..x..x.`, E(5,8) the cinquillo `x.xx.xx.`, and onsets are always maximally even. The melody gets its own seeded Euclidean rhythm (hits per bar from `--hits` or the seed); each note lasts to the next onset. Its pitch is a Markov walk over scale degrees, steps weighted 6, thirds 3, repeats 2, fourths and fifths 1, reflected back inside `--low`..`--high`, and the last note snaps to the nearest tonic. Scales: major, minor, dorian, phrygian, mixolydian, harmonic, pentatonic, minpent, blues. The output is a JSON note list (step, MIDI number, name, duration in steps) to write as MIDI or feed a synth.  `--mid PATH` (0.79.0, also on `chords` and `melody`) writes it as a type 1 MIDI file, drums on channel 10 with General MIDI keys. `--mp4 PATH` (0.74.0, also on `chords`, `melody`, `sfx`) writes an H.264+AAC MP4 whose video highlights each part as it plays (scripts/avclip.py, needs ffmpeg).

```sh
python pcg.py rhythm --seed 3 --bars 1
```

```json
{"steps": 16, "bars": 1, "scale": "minor", "root": "A3", "root_midi": 57, "patterns": {"kick": "x...x...x...x...", "snare": "....x.......x...", "hat": "..x.x.x..x.x.x.x", "melody": "x..x..x...x..x.."}, "notes": [{"step": 0, "midi": 69, "note": "A4", "dur": 3}, {"step": 3, "midi": 69, "note": "A4", "dur": 3}, {"step": 6, "midi": 65, "note": "F4", "dur": 4}, {"step": 10, "midi": 71, "note": "B4", "dur": 3}, {"step": 13, "midi": 69, "note": "A4", "dur": 3}], "stats": {"notes": 5, "out_of_range": 0, "out_of_scale": 0, "ends_on_tonic": true, "max_leap": 6, "step_share": 0.5, "span": 6}}
```

`--range N` checks seeds 1..N: `out_of_range` and `out_of_scale` must be 0.

```sh
python pcg.py rhythm --range 50 --bars 4
```

```json
{"seeds": 50, "distinct_melodies": 50, "out_of_range": 0, "out_of_scale": 0, "ends_on_tonic": 50, "max_leap": 10, "step_share_p50": 0.579, "span_p50": 14}
```

### quest

Quest trees. Since 0.28.0. Doran and Parberry's 2011 grammar, built from about 3,000 MMORPG quests: an NPC motivation (knowledge, comfort, reputation, serenity, protection, conquest, wealth, ability, equipment) picks one of its strategies, and the strategy's nonterminals (`<get>`, `<goto>`, `<learn>`, `<steal>`, `<spy>`, `<capture>`, `<kill>`, `<subquest>`) expand by rules until only atomic actions remain. `<subquest>` can nest a whole new motivation. Rule 0 of every nonterminal is all-atomic and is forced once `--depth` is reached, so every branch closes. Leaves get place, NPC, item and foe targets. `--json` prints the tree with stats.

```sh
python pcg.py quest --seed 4 --depth 2
```

```text
conquest: attack enemy
  <goto>
    explore Ashford gate
    goto the bandit camp
  damage the cultists
```

`--range N` checks seeds 1..N: `non_atomic` must be 0 and every quest completable (walked in order, every give or exchange needs an item already held and every report a fact already learned).

```sh
python pcg.py quest --range 200
```

```json
{"seeds": 200, "distinct": 196, "non_atomic": 0, "completable": 200, "within_bound": 200, "actions_p50": 5, "actions_max": 28, "nesting_p50": 3, "subquests_p50": 0, "motivations": {"ability": 22, "comfort": 26, "conquest": 22, "equipment": 17, "knowledge": 23, "protection": 18, "reputation": 20, "serenity": 22, "wealth": 30}}
```

### creature

Creature part assembly. Since 0.30.0. A root torso (quadruped, biped, serpent, insect) offers typed sockets: neck, limb, back, tail, hand, crest. Each socket takes a part whose `fits` lists that type, picked by weight while the cost stays within `--budget` (default 14), the depth within `--depth` (default 4) and no tag `clash` pair meets (avian with aquatic, avian or beast with insect); otherwise it takes a cap part (a stump or a blank head), so no socket is ever left open. A socket marked `mirror` grows one subtree for the left side and copies it to the right, costed twice, so bilateral symmetry holds by construction. `--parts lib.json` swaps in your own library (format: examples/creature_parts.json); `--json` prints the node list (id, part, parent, socket, side).

```sh
python pcg.py creature --seed 3
```

```text
torso_insect
  head_tentacled
    sucker (L)
    sucker (R)
  stump (L)
  stump (R)
  fin (L)
  fin (R)
  arm (L)
    claw_hand (L)
  arm (R)
    claw_hand (R)
  spine_ridge (L)
  spine_ridge (R)
{"parts": 14, "caps": 2, "cost": 14, "open_sockets": 0, "bad_fit": 0, "asymmetric": 0, "over_budget": 0, "clashes": 0, "root": "torso_insect", "shape": "f9e14dd3"}
```

`--range N` re-checks every creature: open sockets, parts that do not fit their socket, mirror pairs that differ, over budget and tag clashes all count as `rule_breaks`, which must be 0. `distinct_shapes` counts different body trees.

```sh
python pcg.py creature --range 200
```

```json
{"seeds": 200, "parts_p50": 10, "parts_max": 16, "cost_max": 14, "caps_p50": 2, "distinct_shapes": 191, "roots": {"torso_biped": 60, "torso_insect": 48, "torso_quadruped": 43, "torso_serpent": 49}, "rule_breaks": 0}
```

### galaxy

Galaxies and star systems. Since 0.29.0. Stars sit on 1-6 logarithmic spiral arms (`--arms`) with a Gaussian spread, plus a central bulge; spectral class follows main-sequence census weights (about 76% M dwarfs) and luminosity follows mass. Each star's planets are seeded by the seed and the star id alone, so `--system ID` prints the same system the star has inside the full galaxy. Orbits start at 0.1-0.3 AU times the square root of luminosity and step out by ratios of 1.4-2.0, a Titius-Bode-like spacing; planets inside the frost line (2.7 AU x sqrt(L)) are rocky, beyond it gas and ice giants; a rocky planet inside 0.95-1.37 AU x sqrt(L) is marked habitable. `--out map.png` draws the star map, `--json` prints everything.

```sh
python pcg.py galaxy --seed 1 --system 3
```

```json
{"id": 3, "x": -16510.2, "y": 25928.6, "arm": 1, "class": "M", "mass": 0.445, "system": {"id": 3, "mass": 0.445, "luminosity": 0.03921, "frost_line": 0.5347, "hz": [0.1881, 0.2713], "planets": [{"a": 0.02422, "kind": "hot rocky", "habitable": false}, {"a": 0.04167, "kind": "hot rocky", "habitable": false}, {"a": 0.06069, "kind": "hot rocky", "habitable": false}, {"a": 0.09598, "kind": "rocky", "habitable": false}, {"a": 0.2368, "kind": "rocky", "habitable": true}, {"a": 0.3508, "kind": "rocky", "habitable": false}, {"a": 0.5909, "kind": "ice giant", "habitable": false}, {"a": 1.046, "kind": "gas giant", "habitable": false}, {"a": 3.584, "kind": "dwarf", "habitable": false}, {"a": 6.009, "kind": "ice giant", "habitable": false}, {"a": 11.83, "kind": "dwarf", "habitable": false}]}}
```

`--range N` re-checks every orbit (spacing, order, frost-line kind, habitable flag): `rule_breaks` must be 0. `arm_fraction` is the share of disc stars near an arm; a uniform disc scores 0.25.

```sh
python pcg.py galaxy --range 20
```

```json
{"seeds": 20, "arm_fraction_p50": 0.969, "arm_fraction_min": 0.949, "planets_p50": 3185, "habitable_p50": 176, "rule_breaks": 0}
```

### affix

Diablo-style items from a JSON spec. Since 0.25.0. Each item draws a rarity by weight, a base by weight and an affix count from the rarity's `affixes: [lo, hi]`, then draws affixes by weight without replacement. An affix is eligible only while its exclusion `group` is untaken (no two cold-damage prefixes), its kind has a free slot (`max_prefix`, `max_suffix`, default 3 each), the item's rarity reaches its `min_rarity` (rarities rank in the order listed) and its `cost` fits what is left of the rarity's value `budget`. The stat value is uniform in `[min, max]`. Item k is seeded by (seed, k), so it stays the same whatever `-n` is. The name is the first prefix, the base and the first suffix. `--stats` prints only the expressive range: rarity mix, affix-count spread, budget use p50, distinct names and rolls, and two rule checks, `group_clashes` and `over_budget`, which must be 0.

```sh
python pcg.py affix affixes.json -n 1000 --seed 5 --stats
```

```text
{"n": 1000, "rarity": {"magic": 296, "common": 590, "rare": 90, "legendary": 24}, "affix_count": {"0": 303, "1": 433, "2": 150, "3": 52, "4": 38, "5": 13, "6": 11}, "budget_use_p50": 0.393, "short_of_count": 0, "distinct_names": 117, "distinct_rolls": 525, "group_clashes": 0, "over_budget": 0}
```

with `affixes.json` from `skills/procwright/examples/` (4 rarities, 4 bases, 12 affixes in 9 groups). Among the first 40 items at seed 5 is a rare "Frozen Bow of the Leech" with cold damage 7, life on hit 8, attack speed 8% and dexterity 4, spending 21 of its 28 budget. `short_of_count` counts items that got fewer affixes than drawn because no eligible affix fitted; if it is high, raise the budgets or add cheap affixes.

### populate

Encounter placement on any level grid. Since 0.18.0. Depth is the Dijkstra distance from `S` (or the first floor cell). Checkpoints `P` go at even depth fractions, treasure `$` is weighted by depth and favours dead ends, and enemies `m` are weighted by (depth/max)^`--ramp` outside a `--safe` radius, with a gap of two tiles between items. Only `.` is overwritten, so connectivity holds. Pass a grid file or `--gen NAME` with the usual `--seed`, `--width`, `--height`; `--range N` with `--gen` reports pacing over seeds 1..N instead of a grid.

```sh
python pcg.py populate --gen cave --seed 3 --width 40 --height 16
python pcg.py populate --gen cave --range 5
```

```json
{"seeds": 5, "enemies_placed_min": 2, "treasure_placed_min": 4, "far_third_share_p50": 0.375, "enemy_depth_p50": 0.588, "min_enemy_depth": 0.152, "treasure_dead_end_share": 0.05}
```

Since 0.49.0 every populate run is re-checked: only plain floor may change, only to `m`, `$` or `P`, and a fresh search from the start must reach every placed item. The JSON gets `rule_breaks` (a list for one grid, a count in `--range`). This covers `--gen prefab` and any grid file; over 30 prefab seeds at 60x30 there are 0 rule breaks. Prefab maps often fit fewer than 8 enemies because items keep a gap; lower `--enemies` there.

Patrol routes, since 0.19.0: `--patrol K` gives every enemy a looped route through K waypoints within `--leash` steps (default 8) of its post. Waypoints and the paths between them stay at least three steps from every checkpoint `P` and the start `S`, so checkpoints stay safe. The route cells are drawn as `,` on floor, and the JSON gets a `patrol` summary and a `routes` list (each route starts and ends at the enemy). The routes use their own random stream, so the placement is the same with or without `--patrol`. In Python, `pcg.patrol(seed, grid)` takes a populated grid.

```sh
python pcg.py populate --gen cave --seed 3 --patrol 3
python pcg.py populate --gen bsp --range 20 --patrol 3
```

```json
{"seeds": 20, "enemies_placed_min": 8, "treasure_placed_min": 4, "far_third_share_p50": 0.625, "enemy_depth_p50": 0.745, "min_enemy_depth": 0.169, "treasure_dead_end_share": 0.0, "patrol": {"loop_len_p50": 20, "loop_len_min": 16, "loop_len_max": 24, "static_total": 0, "safe_intrusions_total": 0}}
```

### roads

Since 0.20.0. Rivers and roads on a heightmap. `roads` makes an fBm heightmap, floods the lowest `--sea` share (default 0.25) as sea `~`, and drains the land by priority flood (Barnes et al. 2014), so pits fill and every river runs to the sea or the map edge. Cells that drain at least `--river` of the map (default 0.012) become river `w` and are cut a little deeper. Towns `T` are Poisson-disc points on the largest landmass, joined along a Delaunay minimum spanning tree. Each road `=` is an 8-connected A* whose step cost is length times (1 + `--slope` times the rise), plus `--bridge` per river cell crossed (drawn as bridge `H`); cells already on a road cost `--reuse` times as much, so roads merge into a network. Roads never slip diagonally between two river or sea cells.

```
python pcg.py roads --seed 3 --out map.txt --sheet map.png
python pcg.py roads --range 20 --sheet roads.png
```

With `--out`, the grid goes to the file and the stats to stdout; without it, the grid goes to stdout and the stats to stderr:

```
{"towns": 6, "components": 1, "connected": true, "unlinked": 0, "road_cells": 110, "bridges": 0, "river_cells": 90, "sea_share": 0.25, "grade_mean": 0.00611, "grade_p95": 0.01438, "straight_grade_mean": 0.00943}
```

`--range N` reports over seeds 1 to N; `flatter_than_straight_share` is the share of maps whose roads climb less per step than straight lines between the same towns:

```
{"seeds": 20, "connected_share": 1.0, "towns_min": 6, "bridges_total": 10, "road_cells_min": 92, "road_cells_max": 158, "grade_mean_p50": 0.00642, "flatter_than_straight_share": 1.0, "diversity": 0.4167}
```

In Python, `pcg.roads(seed, w, h, ...)` returns (grid rows, heights, stats). Planet-scale rivers are in `planet.py`.

### streets

City street networks. Since 0.31.0. Roads grow Parish-Mueller style from a priority queue of proposed segments: long, gently bending highways and right-angle side streets inside a seeded city radius. Local constraints keep the graph planar: an end near a node joins it, a crossing cuts both roads at the crossing, an end near a road extends onto it, and joins under 30 degrees are dropped. Blocks are the bounded faces of the graph, found by a half-edge walk. `--out city.png` draws the map, `--json` adds block cycles.

```sh
python pcg.py streets --seed 1 --segments 400
```

```json
{"nodes": 311, "edges": 400, "highway_edges": 35, "components": 1, "crossings": 0, "near_duplicate_nodes": 0, "euler_ok": true, "out_of_bounds": 0, "dead_ends": 34, "junctions": 168, "blocks": 90, "block_area_p50": 1096.2, "edge_len_min": 10.12, "total_length": 12411.8}
```

`--range N` re-checks crossings, components, near-duplicate nodes, bounds and Euler's formula on every seed; `rule_breaks` must be 0.

```sh
python pcg.py streets --range 10 --segments 600
```

```json
{"seeds": 10, "edges_p50": 590, "blocks_p50": 162, "blocks_min": 119, "dead_ends_p50": 30, "junctions_p50": 271, "block_area_p50": 900.3, "distinct_lengths": 10, "rule_breaks": 0}
```

`--lots` (since 0.39.0) turns every block into a town: lots are cut along each block edge in the street's frame (2 units back from the road, 7-12 by 7-10 tiles of 2 units, 2-unit gaps), kept only when the whole lot is inside the block and overlaps no other lot, and each lot gets a `floorplan` building whose entrance row faces its street. `lots_stats` checks every building tile is inside its lot and its block, no two lots overlap, each building has one entrance, and walking out of that door reaches its own street. `--out town.png` draws walls, floors and doors; `--json` adds the lots with their floorplans.

```sh
python pcg.py streets --seed 1 --lots
```

```json
"lots": {"lots": 190, "blocks_with_lots": 88, "out_of_lot": 0, "out_of_block": 0, "overlaps": 0, "doors_off_street": 0, "rule_breaks": 0}
```

`--range 10 --lots` adds `lots_p50` (196), `lots_min` (145) and `lot_rule_breaks`, which must be 0.

`--field grid|radial|mix` (since 0.52.0) steers every proposed street along a tensor field (Chen et al. 2008): grid and radial basis elements blended by Gaussian distance weights, each proposal snapped to the nearest major or minor direction. `radial` gives ring-and-spoke districts, `mix` a grid city with a radial centre. Output gains `field_alignment`, the mean angle in degrees between streets and the field (about 0.01 when steered). Without `--field` the network is unchanged.

```sh
python pcg.py streets --seed 1 --segments 400 --field radial
```

```json
{"nodes": 309, "edges": 400, "highway_edges": 35, "components": 1, "crossings": 0, "blocks": 92, "field_alignment": 0.01}
```

`--range N --field mix` adds `field_alignment_p50`.

### life

Life-like and Generations cellular automata from a rule string. Since 0.33.0. `--rule` takes `B3/S23`, `S23/B3`, the S/B form `23/3`, Generations `B2/S/C3` or S/B/C `/2/3`, or a name (life, highlife, seeds, daynight, maze, coral, replicator, brian, starwars, frogs). It runs a seeded soup (`--fill` percent alive) or a `--grid` pattern file (`.` dead, `#` or `O` alive). In Generations rules an alive cell that fails S starts dying and ticks through states 2..C-1 back to dead; only alive cells count as neighbours. Each state is hashed per step, and the first repeat gives `period` (1 still life, 2 or more an oscillator, 0 extinct, null when nothing repeats within `--steps`) and `transient`. Dead border by default, `--wrap` for a torus. `--out` text, `--png` image, `--series` population per step.

```sh
python pcg.py life --grid blinker.txt
```

```json
{"rule": "B3/S23", "states": 2, "steps": 2, "period": 2, "transient": 0, "population": 3, "pop_max": 3, "pop_min": 3}
```

`--range N` re-checks the first step of every soup with an independent neighbour count (`rule_breaks` must be 0) and reports the period mix and distinct final grids.

```sh
python pcg.py life --range 20
```

```json
{"rule": "B3/S23", "seeds": 20, "periods": {"2": 3, "none": 17}, "pop_p50": 110, "pop_min": 47, "pop_max": 201, "distinct_finals": 20, "rule_breaks": 0}
```

Since 0.42.0 `--rule` also takes other neighbourhoods. A trailing `H` makes a B/S rule hexagonal (`B2/S34H`, Golly's skewed square grid with 6 neighbours) and `V` makes it von Neumann (4 neighbours). Larger than Life rules use Golly's form `R5,C0,M1,S34..58,B34..45,NM`: range R (1-50), C states (0 means two), M1 counts the cell itself, S and B count ranges joined by `;`, and N is M (Moore), N (von Neumann) or H (hex). Named LtL rules: bosco, majority, waffle, globe. `majority` (radius 4 majority vote) turns a 50% soup into smooth blobs, which makes it a cave generator. `--range` checks these rules too.

```sh
python pcg.py life --rule majority --fill 50 --wrap --range 10 --width 48 --height 32 --steps 40
```

```json
{"rule": "R4,C0,M1,S41..81,B41..81,NM", "seeds": 10, "periods": {"1": 7, "extinct": 3}, "pop_p50": 829, "pop_min": 0, "pop_max": 1536, "distinct_finals": 5, "rule_breaks": 0}
```

Patterns in Golly RLE: `--grid x.rle` reads one (`b`/`o` cells, `.`/`A`-`X` for Generations states, `$` row ends, `#` comment lines) and centres it in `--width` x `--height`; the header's `rule =` is used unless you pass `--rule`. `--rle out.rle` writes the final grid as RLE. A glider (`x = 3, y = 3, rule = B3/S23` then `bob$2bo$3o!`) on an 8x8 torus:

```sh
python pcg.py life --grid glider.rle --width 8 --height 8 --wrap --steps 100 --rle g.rle
```

```json
{"rule": "B3/S23", "states": 2, "steps": 32, "period": 32, "transient": 0, "population": 5, "pop_max": 5, "pop_min": 5}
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

### dialogue

A branching NPC conversation as a graph with flag conditions. Since 0.41.0. Each seed picks a role (`--role` innkeeper, guard, smuggler or hermit), a name, a place, a rumour and a ware, then `--topics` topics (1-7) from name, rumor, trade, persuade, quest, secret and threaten, pulling in prerequisites: quest needs rumor, secret needs rumor and persuade. The graph runs greet, then a hub, then one branch per topic. Each choice can carry `if` conditions (`"flag"` or `"!flag"`), `set` flags, and either a `goto` node or an `end` outcome. Every way back to the hub sets `done_<topic>`, so the hub loop shrinks and each conversation ends.

```sh
python pcg.py dialogue --seed 2 --topics 3
```

```text
Hollis (innkeeper), topics: rumor, persuade, quest
[greet] Hollis: "Another traveller at the Broken Oar. Speak."
  1. "Good day to you." -> hub
  2. "I'm in a hurry." -> hub set curt
  3. "Out of my way." -> hub set angered
  4. "[Leave]" -> END:left
[hub] Hollis: "Anything else?"
  1. "Heard any news?" -> rumor_1 if !done_rumor
  2. "I could use a friend here." -> persuade_1 if !angered !done_persuade
  3. "Tell me more about lights in the old mill." -> quest_1 if knows_rumor !done_quest
  4. "Farewell." -> END:farewell
[rumor_1] Hollis: "Word is, lights in the old mill."
  1. "Go on." -> rumor_2
  2. "Spare me the gossip." -> hub set done_rumor
[rumor_2] Hollis: "Mind you keep that to yourself."
  1. "Go on." -> rumor_3
  2. "Spare me the gossip." -> hub set done_rumor
[rumor_3] Hollis: "And that's not the half of it."
  1. "Interesting." -> hub set knows_rumor done_rumor
  2. "Spare me the gossip." -> hub set done_rumor
[persuade_1] Hollis: "Friends are earned, stranger."
  1. "Then let me earn it." -> hub set trusted done_persuade
  2. "You'd be wise to help me." -> END:hostile set angered
  3. "Fair enough." -> hub set done_persuade
[quest_1] Hollis: "If you mean lights in the old mill, someone ought to look into it. I'd pay."
  1. "I'll do it." -> END:quest set quest_accepted
  2. "How much?" -> quest_2
  3. "Not my problem." -> hub set done_quest
[quest_2] Hollis: "More than you'd think. Well?"
  1. "Deal." -> END:quest set quest_accepted
  2. "Still no." -> hub set done_quest
```

`--stats` checks the graph by walking every reachable (node, flags) state from the start, not just the node graph, so it catches a choice gated on a flag that can only be set after it. A rule break is a goto to a missing node, a test of a flag nothing sets, an unreachable node, a choice never enabled, a flag never set on a reachable path, a state with no enabled choice, or a loop in the state graph (a path that could go on forever). It also reports the number of distinct paths, the endings reachable and the longest path. The exit code is 1 on any rule break.

```sh
python pcg.py dialogue --seed 2 --topics 3 --stats
```

```json
{"rule_breaks": [], "nodes": 8, "choices": 22, "flags": 8, "states": 72, "paths": 118, "endings": ["farewell", "hostile", "left", "quest"], "longest": 11}
```

`--check my.json` runs the same checks on a graph you wrote: `{"start": "a", "nodes": {"a": {"text": "...", "choices": [{"text": "...", "if": ["met"], "set": ["k"], "goto": "b"}, {"text": "Bye", "end": "farewell"}]}}}`. `--range N` runs the checks over seeds 1..N and reports path counts and how many seeds can reach each ending.

```sh
python pcg.py dialogue --range 30
```

```json
{"seeds": 30, "rule_breaks": 0, "distinct": 30, "paths": {"min": 106, "p50": 373, "max": 1438}, "longest_p50": 11, "ending_seeds": {"farewell": 30, "fight": 15, "hostile": 27, "left": 30, "quest": 13}}
```

### ecosim

A predator-prey ecosystem as an agent simulation. Since 0.40.0. This is the Wilensky wolf-sheep-grass model on a torus (`--w` by `--h`, default 40 x 40). Each grass cell is grown or regrowing for `--regrow` steps. Every step, each animal in a seeded shuffled order moves to one of its 8 neighbours and pays 1 energy. Prey eat grown grass (`--prey-gain`) and predators eat a prey on their cell (`--pred-gain`). An animal at 0 energy dies; otherwise it breeds with chance `--prey-birth` or `--pred-birth` percent and gives the young half its energy. The output is the grass, prey and predator count every `--every` steps; `--json` gives the parameters, the full series, each step's births and deaths and the final census.

```sh
python pcg.py ecosim --seed 1 --every 100
```

```text
t	grass	prey	pred
0	794	100	25
100	1064	80	143
200	927	117	90
300	929	90	156
400	1000	100	76
500	1072	77	138
600	1048	70	120
700	980	78	140
800	1093	88	100
```

`--stats` checks the run against a ledger without rerunning the model: no count is negative, grass stays within the grid, each step's population equals the last plus births minus starvation and predation, grass equals the last minus eaten plus regrown, the last row equals the final census, and no live animal has 0 energy or sits off the grid. It then names the outcome (coexist, predators extinct, prey extinct, all dead) and finds the oscillation period by autocorrelation of the smoothed series after 100 burn-in steps, with how far the predator peak trails the prey peak.

```sh
python pcg.py ecosim --seed 1 --stats
```

```json
{"steps_run": 800, "coexist": true, "outcome": "coexist", "prey_period": 211, "prey_ac": 0.546, "pred_period": 195, "pred_ac": 0.568, "oscillating": true, "peak_prey": 160, "peak_pred": 172, "rule_breaks": [], "pred_lag": 70}
```

`--range N` runs seeds 1 to N and reports the coexistence rate and how many seeds cycle. At Wilensky's own rates (prey birth 4, predator gain 20) predators die out in most seeds and nothing cycles clearly, which is why the defaults raise prey birth to 10 and predator gain to 30.

```sh
python pcg.py ecosim --range 30
```

```json
{"seeds": 30, "rule_breaks": 0, "distinct": 30, "outcomes": {"coexist": 30}, "coexist_rate": 1.0, "oscillating": 23, "period": {"min": 140, "p50": 177, "max": 329}, "pred_lag_p50": 54}
```

### texsynth

Texture synthesis from a small exemplar. Since 0.38.0. The exemplar is a text grid (one glyph per cell), a PPM image (P3 or P6) or a built-in (`bricks`, `weave`, `pebbles`). `--method quilt` (the default) is Efros-Freeman image quilting: `--patch` squares are laid with `--overlap`, each picked at random among the exemplar patches whose overlap error is within (1 + `--tol`) of the best, and joined to their neighbours along a minimum-error boundary cut. `--method efros` is Efros-Leung sampling: cell by cell in scanline order, copying an exemplar cell whose neighbourhood above and to the left (half-width `-n`) best matches what is already placed. Text output prints to the terminal or `--out`; an RGB exemplar needs `--out file.ppm` or `--out file.png`.

```sh
python pcg.py texsynth --exemplar bricks --seed 1 --width 32 --height 8
```

```text
################################
..#..#...#.....#....#...#....#..
################################
.#....#...#.....#....#...#....#.
################################
..#..#...#.....#........#......#
################################
.#....#...#.....#....#...#....#.
```

Every output cell records which exemplar cell it copied. `--stats` checks that each cell equals its source and uses only exemplar values, then reports `window_match`, the share of output 3 x 3 windows (`--window`) found verbatim in the exemplar, next to `baseline_match`, the same share after shuffling the output's cells, plus the error along each quilting seam.

```sh
python pcg.py texsynth --seed 1 --stats
```

```json
{"rule_breaks": [], "window": 3, "window_match": 0.9901, "baseline_match": 0.0247, "seams": 232, "seam_err_mean": 0.0, "seam_err_max": 0.0}
```

`--range N` runs seeds 1 to N. Watch `distinct` beside `window_match`: a large Efros neighbourhood matches the exemplar perfectly by copying it whole (weave with `-n 3` gave 2 distinct outputs of 5). Irregular exemplars such as `pebbles` score lower (about 0.40 against a 0.02 baseline) because a 10 x 10 sample holds few of the possible 3 x 3 windows. The search is exhaustive, so keep exemplars under about 32 x 32.

```sh
python pcg.py texsynth --range 20
```

```json
{"seeds": 20, "method": "quilt", "rule_breaks": 0, "distinct": 20, "window_match_p50": 0.9901, "window_match_min": 0.9822, "baseline_match_p50": 0.0267, "seam_err_mean_p50": 0.0, "seam_err_mean_max": 0.0}
```

### saga

History, language and quests from one seed. Since 0.45.0. `saga` runs `history`, `conlang` and `quest` together: the seed's language names every region, faction and ruler, and the chronicle's open threads (a fall, a betrayal, a war with no peace, a conquest of a living loser) become quest hooks. Each hook's quest draws its places, NPCs, items and foes only from the history's own names. `--hooks` caps the hooks, `--depth` bounds each quest, `--json` prints everything.

```sh
python pcg.py saga --seed 1
```

```text
Language: pattern (C)(L)V(C), vowels a i u á ii
Itliiká, ruled by Iinshrashushit
Tanu, ruled by Mañii
Ñundu, ruled by Kishka
Iimishlat, ruled by Nutishit
Shiiliinluk, ruled by Ñakriishunshit
Fayara, ruled by Frasiimfu
Udutki, ruled by Diiyusashit
Iñii, ruled by Yiñi
Yushta, ruled by Dushláshit
Dukaru, ruled by Yukáshit
Nami, ruled by Shádán
Year 0: Itliiká rose in Diiniifláshlasim.
Year 0: Tanu rose in Shitatitusrá.
...
```

`--stats` replays the history, parses every name in the language and spells it back, matches each hook to its event, checks every quest target comes from the history and every quest is completable. `--range 30`: 0 rule breaks, 30 distinct, hooks p50 2.

Since 0.46.0 `--dialogue` gives each quest giver's ruler a conversation in the `dialogue` format: the hub has one topic per hook, the ruler tells the event, then offers the quest; accepting ends with `quest:<n>`. The checks run `dialogue` checks on every graph and make sure each hook is offered once, by its own giver, with the accept ending reachable. `--stats` and `--range` include them. Names that start with a glottal mark now capitalise the next letter (`'Adu`).

```sh
python pcg.py saga --seed 1 --dialogue
```

```text
Mañii (ruler), topics: h0, h1
[greet] Mañii: "Mañii of Tanu receives you."
  1. "I come to serve." -> hub
  2. "[Leave]" -> END:left
[h0_1] Mañii: "In the year 195, Dukaru broke faith with Tanu."
  1. "What would you have me do?" -> h0_2 set heard_h0
  2. "[Back]" -> hub set done_h0
[h0_2] Mañii: "Check on npc. Begin with this: goto Shitatfláshlasim."
  1. "I'll do it." -> END:quest:0 set accepted_h0
  2. "Not now." -> hub set done_h0
...
```

### verse

Poems in meter and rhyme. Since 0.44.0. A built-in lexicon of about 230 words gives each word its stress per syllable (`1`, `0`, or `x` for a content one-syllable word that may take either), a rhyme key from the last stressed vowel on (`ight`, `ore`) and its parts of speech; 16 part-of-speech templates make the lines (determiner, adjective, noun, verb ...). Each line first picks an end word that fits the end of the meter and the rhyme, then fills the rest so every syllable lands on the right beat. Forms: `couplet` (AABB, iambic tetrameter), `quatrain` (ABAB, iambic pentameter), `trochaic` (AABB, trochaic tetrameter), `limerick` (AABBA), `sonnet` (ABAB CDCD EFEF GG, pentameter) and `haiku` (5-7-5 syllables, unrhymed). `--scheme AABBA --meter 01010101` makes your own form, `--lexicon words.json` (a JSON list of `"word stress rhyme pos"` strings) uses your own words, `--json` prints lines with their template and stress.

```sh
python pcg.py verse --form limerick --seed 1
```

```text
Each forest streams over his pyre,
The thunder beholds no desire,
No lost bay waits still,
Lone bark hides our chill,
No raven returns in the spire.
```

The lines scan and rhyme but do not mean much; add theme tags to your lexicon, or use the poem as a skeleton to rewrite and check again. `--stats` re-scans the printed text alone: every word known, every line a template, stress on the meter, the same rhyme within a letter, different rhymes across letters and no end word used twice. `--range N` runs those checks over seeds 1..N.

```sh
python pcg.py verse --range 30 --form sonnet
```

```json
{"form": "sonnet", "poems": 30, "fails": 0, "rule_breaks": 0, "distinct": 30, "rhyme_families": 28, "templates": 6, "distinct_end_words": 90, "vocab_used": 192, "attempts_max": 9}
```

### conlang

A constructed language per seed, with words and names that follow its rules. Since 0.37.0. Each seed picks a phoneme inventory (stops, fricatives, nasals, liquids and glides, vowels a i u plus up to four more), a syllable pattern such as `(C)(L)V(N)` (onset required or optional, obstruent plus l/r clusters or not, no coda, a nasal coda or a small coda set), banned consonant pairs at syllable joins, sometimes no two vowels in a row, and a spelling of one grapheme per phoneme (`sh`, `kh`, `ng` or `ñ` and so on). It then makes a glossed lexicon (`--words`, default 40: water, river, stone ...), place names compounded from two lexicon roots (`--places`) and person names with an optional family suffix (`--people`). `--json` prints the language, the phoneme lists and the spellings; `--out` writes to a file.

```sh
python pcg.py conlang --seed 1 --words 12 --places 4 --people 5
```

```text
language 1  syllable (C)(L)V(C)  words of 2-3 syllables
consonants: t k d f s ʃ<sh> m n ŋ<ñ> l r j<y>
vowels: a i u aː<á> iː<ii>
banned: ts, ʃn, nk, mʃ, VV
lexicon: dimku 'water', fláshlasim 'river', iifá 'stone', friiki 'hill', áfrukñá 'mountain', ulá 'sea', mákim 'sun', ñiiluk 'moon', ñañiisiik 'fire', flakyik 'tree', ámudii 'forest', yiitkliikyá 'town'
places: Mákimfriiki 'sun-hill', Iifáyiitkliikyá 'stone-town', Mákimfláshlasim 'sun-river', Ñiilukfláshlasim 'moon-river'
people: Lákyitushám, Iiyukám, Akinsit, Tishmushám, Kiniisiish
```

`--stats` re-checks every word with an independent syllable parse (inventory, bans, no doubled consonants, the pattern, the syllable count) and its spelling. `--range N` also measures how distinct the languages are: for each ordered pair, `cross_pass` is the share of one language's words that the other's rules accept, and `jaccard` the inventory overlap.

```sh
python pcg.py conlang --range 30
```

```json
{"languages": 30, "rule_breaks": 0, "distinct": 30, "patterns": ["(C)(L)V(C)", "(C)(L)V(N)", "(C)V", "(C)V(C)", "(C)V(N)", "C(L)V", "C(L)V(C)", "C(L)V(N)", "CV", "CV(C)", "CV(N)"], "cross_pass_p50": 0.05, "cross_pass_p90": 0.225, "cross_pass_max": 1.0, "jaccard_p50": 0.423}
```

### history

Faction history on a region graph, as a dated chronicle. Since 0.36.0. `--regions` seeded points are joined to their 2 nearest neighbours, and `--factions` factions rise on random regions. Each year factions settle free neighbouring regions, bordering factions declare war, ally or betray an alliance, wars end in peace or roll a battle weighted by power, land and allies (the winner takes a border region), a faction with no land falls, and a faction of 4 or more regions may split, the rebels taking a region and a neighbour and starting at war with their parent. Event kinds: `found settle war peace alliance betrayal conquest fall split secede`. `--json` prints the map, the factions (founded, fell, parent) and the chronicle; `--out` writes to a file.

```sh
python pcg.py history --seed 1
```

```text
Year 0: Athquelfal rose in region 11.
Year 0: Elwenor rose in region 8.
Year 0: Ondgor rose in region 12.
Year 0: Gorzanmar rose in region 14.
Year 2: Ondgor settled region 2.
Year 4: Ondgor settled region 13.
Year 5: Gorzanmar settled region 4.
Year 5: Ondgor and Gorzanmar swore an alliance.
...
Year 47: region 3 left Gorzanmar for Normar.
Year 49: Normar took region 6 from Gorzanmar.
Year 52: Harlorgor declared war on Normar.
Year 52: Harlorgor took region 14 from Normar.
Year 53: Harlorgor took region 6 from Normar.
```

`--stats` and `--range N` replay the chronicle on their own and count rule breaks: a year going back, an event naming a fallen or unknown faction, a claim on a region that is not adjacent, a conquest outside a war, peace without war, betrayal without an alliance, a fall while still holding land, or a replayed map or survivor list that differs from the final state.

```sh
python pcg.py history --range 50
```

```json
{"seeds": 50, "rule_breaks": 0, "distinct": 50, "survivors": {"min": 1, "p50": 4, "max": 7}, "factions_ever": {"min": 7, "p50": 14, "max": 21}, "events": {"min": 66, "p50": 145, "max": 204}, "kinds": {"alliance": 595, "betrayal": 354, "conquest": 2260, "fall": 481, "found": 200, "peace": 737, "secede": 474, "settle": 600, "split": 491, "war": 797}}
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

### forest

A forest that grows itself, since 0.47.0. One tree per cell; each year a tree gets light 100 minus a share for every taller neighbour within two cells. Fast, shade-intolerant birch takes open ground, oak follows, and shade-tolerant beech replaces both; storms (`--storm`, chance per 1000 years) clear discs and let pioneers back in. Trees starve after too many dark years, die of age, and seed near themselves. `--species file.json` gives your own species. Output is a yearly census per species and an ASCII map (upper case = tall enough to seed).

```sh
python pcg.py forest --seed 1 --w 30 --h 10 --years 200 --every 50
```

```text
year	trees	mean_h	beech	birch	oak
0	38	1.0	12	9	17
50	282	22.9	82	120	80
100	275	28.7	180	19	76
150	286	36.9	217	0	69
200	282	40.2	210	0	72
```

`--stats` checks a per-species ledger every year (count change = born minus starved, old and storm deaths) and re-counts every final tree's light by brute force; `--range N` adds the succession rate and the dominant species over seeds.

```sh
python pcg.py forest --range 20 --years 300
```

```json
{"seeds": 20, "rule_breaks": 0, "distinct": 20, "dominant": {"beech": 20}, "succession_rate": 1.0, "canopy": {"min": 0.432, "p50": 0.467, "max": 0.484}}
```

### voxcave (3D caves)

`scripts/voxcave.py` (standard library, since 0.50.0) makes 3D voxel caves. `ca` smooths random rock with a 26-neighbour cellular automaton (`--fill`, `--birth`, `--survive`, `--steps`); `worms` carves branching Perlin worms (`--worms`, `--length`, `--radius`, `--turn`, `--branch`). Every run reports 6-connected air regions; `--connect tunnel` joins them into one. `--sheet out.png` draws the Z slices, `--out` writes them as text.

```sh
python voxcave.py ca --seed 1 --width 48 --height 48 --depth 16 --connect tunnel
```

```json
{"size": [48, 48, 16], "air": 0.2682, "regions": 1, "largest": 1.0, "connected": true, "z_span": 14}
```

`range --method worms --seeds 8` gives the spread over seeds: worms at 48x48x16 are connected 8/8 with air 0.16 to 0.20.

### autotile

Blob-47 autotiling over any grid. Since 0.32.0. Each solid cell (`--solid`, default `#`) gets a mask of its 8 neighbours (N=1, NE=2, E=4, SE=8, S=16, SW=32, W=64, NW=128). A corner bit stays only when both edges beside it are set, which folds the 256 masks to 47 tiles, indexed 0-46 in sorted mask order (0 is an isolated cell, 46 is fully surrounded). Off-grid counts as solid unless `--edge empty`. The stats re-derive every bit from the neighbours (`rule_breaks` must be 0) and list the tiles the map does not use. `--out` writes the index grid, `--png` draws each cell as 3x3 subcells so a wrong mask shows as a seam.

```sh
python pcg.py autotile room.txt --edge empty --out tiles.txt
```

```text
 7 15 15 15 18
 6  .  .  .  6
 6  .  0  .  6
 6  .  .  .  6
 3 15 15 15 14
```

With `--gen G --range N` it reports which of the 47 tiles a generator needs over seeds 1..N, so an artist knows what to draw. At 60x30 over 20 seeds: ruin 47, sieve 46, cave 44, walk 44, bsp 28, maze 28.

```sh
python pcg.py autotile --gen ruin --range 20
```

```json
{"gen": "ruin", "seeds": 20, "distinct_union": 47, "of": 47, "missing": [], "distinct_p50": 33, "distinct_min": 28, "rule_breaks": 0}
```

Since 0.43.0 `--set` picks a Wang-16 set instead. `--set 16` is the edge set: each solid cell is keyed by its four edge neighbours (N=1, E=2, S=4, W=8), good for walls, pipes and roads. `--set corner` is the corner set (marching squares on the dual grid): one tile per grid vertex, so the output is one row and one column larger than the map, keyed by the four cells that meet there (NW=1, NE=2, SE=4, SW=8). Corner sets give the smooth look of blob-47 with 16 tiles and are the usual choice for terrain. The checks re-derive every bit and make every pair of neighbouring tiles agree on the edge or corners they share.

`--terrain` lists glyph groups from low to high and turns on the corner set with several terrains. Each vertex tile is then four class ids, and the stats count each kind of transition and the distinct 16-tile index per layer (layer k is the mask of corners whose class is k or higher, so you draw n-1 transition sets of 16 tiles bottom up instead of n^4 tiles).

```sh
python pcg.py autotile map.txt --terrain "~,.,^#" --out tiles.txt --png tiles.png
```

```json
{"set": "corner", "terrains": 3, "vertices": 40, "distinct": 11, "of": 81, "transitions": {"0-1": 8, "1-2": 6}, "layer_distinct": {"1": 7, "2": 5}, "rule_breaks": 0}
```

Over 20 seeds at 60x30 the edge set reaches 16 of 16 tiles on cave and ruin, and the corner set 16 on ruin, 15 on cave, 14 on sieve and 13 on maze, all with 0 rule breaks.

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

## Checks

`connect`, `keylock`, `range`, `sheet`, `chunks` and `determinism` are covered on [Evaluation](Evaluation) and [Determinism](Determinism).
