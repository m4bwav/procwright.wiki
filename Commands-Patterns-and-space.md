[Back to Commands](Commands)

# Patterns, tiles and space

L-systems, tiles, automata, textures, galaxies, constellations and creatures. Each example is copied from a real run; see [Commands](Commands) for the versions used.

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

### pcb.py gen / sheet / range

Circuit boards (separate script `scripts/pcb.py`, since 0.93.0): parts, nets, two-layer A* routing with 45-degree turns and vias, self-check. Options `--width --height --parts --density --tries`, `gen --seed --png --json`, `range --seeds`. See [Circuit boards](Generator-pcb).

```sh
python pcb.py gen --seed 3 --png pcb.png
python pcb.py sheet --seed 1 --count 6 --png pcb-sheet.png
```

```text
pcb seed 3: 64x40, 17 parts, 34/34 nets routed (100%), 7 vias, 56 bends, wire 557.929, best ordering 0
check: ok
```

### raygun.py gen / sheet / range

Ray guns from typed parts (separate script `scripts/raygun.py`, since 0.94.0): creature socket assembly with a weapon part library, per-part stat rolls, rarity and name, self-check. Options `--budget --parts`, `gen --seed --json --png`, `sheet --seed --count --png`, `range --seeds`. See [Ray guns from parts](Generator-raygun).

```sh
python raygun.py gen --seed 1-1
```

```text
Longshot Blaster [uncommon]
damage 7.1  rate 6.3  range 9.7  heat 2.9  mass 9.3
check: ok
```

### sprite.py gen / sheet / range

Pixel sprites (separate script `scripts/sprite.py`, since 0.100.0): mirrored-mask templates for humanoid, monster and ship, largest body piece kept, auto outline, self-check. Options `--kind --scale`, `gen --seed --json --png`, `sheet --seed --count --png`, `range --seeds`. See [Pixel sprites](Generator-sprite).

```sh
python sprite.py sheet --seed 1 --count 16 --kind mix --png sprite.png
```

### icon.py gen / sheet / range

Item icons (separate script `scripts/icon.py`, since 0.101.0): parametric potion, sword, shield and gem silhouettes, mirrored, outlined, coloured by material and rarity, self-check. Options `--kind --scale`, `gen --seed --json --png`, `sheet --seed --count --png`, `range --seeds`. See [Item icons](Generator-icon).

```sh
python icon.py sheet --seed 1 --count 16 --kind mix --png icon.png
```

### agate.py gen / sheet / range

Agate and geode cross-sections (separate script `scripts/agate.py`, since 0.95.0): distance-transform bands bent by noise, rind, Voronoi crystal lining for geodes, self-check. Options `--style --palette --warp --size`, `gen --seed --json --png`, `sheet --seed --count --png`, `range --seeds`. See [Agate and geode slices](Generator-agate).

```sh
python agate.py gen --seed 1-1
python agate.py sheet --seed 1 --count 8 --eyes 5 --png agate-eyes.png
```

```text
agate 1-1: fort carnelian, 12 bands, core 17%, 0 crystals, re-rolls 0
check: ok
```
