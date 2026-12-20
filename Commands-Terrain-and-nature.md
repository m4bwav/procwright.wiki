[Back to Commands](Commands)

# Terrain and nature

Noise, erosion, regions, roads, planets, scatter and living systems. Each example is copied from a real run; see [Commands](Commands) for the versions used.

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

### poisson

Bridson Poisson-disc points, written to `--out` as JSON. The printed `min_spacing` is measured on the result, so it proves no two points are closer than `--radius`.

```sh
python pcg.py poisson --seed 3 --width 50 --height 50 --radius 8 --out pts.json
```

```text
{"count": 30, "min_spacing": 8.1164, "radius": 8.0}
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
