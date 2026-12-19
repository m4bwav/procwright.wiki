Every `pcg.py` subcommand in 0.2.0. Each example ran against the `v0.2.0` tag, from a folder holding `pcg.py` and copies of the files in `skills/procwright/examples/`. Run `pcg.py <command> -h` for the full option list.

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

## Checks

`connect`, `keylock`, `range`, `sheet`, `chunks` and `determinism` are covered on [Evaluation](Evaluation) and [Determinism](Determinism).
