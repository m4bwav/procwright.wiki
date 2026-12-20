[Back to Commands](Commands)

# Levels, tracks and courses

Platformers, golf, racetracks, ships, paths and pacing. Each example is copied from a real run; see [Commands](Commands) for the versions used.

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

### dress

Furniture dressing by room role on any dungeon grid. Since 0.104.0. Rooms are open-floor regions; entrance holds `S` (else top-left), the farthest room by path is the boss room, the next the treasure room, the rest hall, barracks, library, storage, shrine or crypt. Blocking items never disconnect the walkable cells or stand in a doorway; `dress_check` re-verifies. Pass a grid file or `--gen NAME` with `--seed`, `--width`, `--height`; `--density`, `--clutter N`, `--png`, `--out`; `--range N` with `--gen` reports totals over seeds 1..N.

```sh
python pcg.py dress --gen bsp --range 20
```

```json
{"gen": "bsp", "seeds": 20, "rule_breaks": 0, "distinct": 20, "roles": {"barracks": 36, "boss": 20, "crypt": 28, "entrance": 20, "hall": 32, "library": 37, "shrine": 46, "storage": 32, "treasure": 20}}
```
