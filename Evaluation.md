One good seed proves nothing. These commands check a generator over its output, and over many seeds.

## connect

Reads a grid file (`#` wall, anything else floor) and reports the floor share, the number of separate regions, the share held by the largest, and a path from `--start` to `--goal` (defaults: the first floor cell, and the floor cell farthest from it). An example is on [Getting started](Getting-Started).

## keylock

Solvability of a key-and-door grid, by breadth-first search over (cell, keys held). `#` is wall, `S` start, `E` exit, a lower-case letter a key and the same letter in upper case its door.

In this grid the exit sits behind door `D`, but the only key lying out is `a`, so it cannot be solved:

```text
#########
#S..a.#E#
#.###.#D#
#..A....#
#########
```

```sh
python pcg.py keylock lock.txt
```

```text
{"solvable": false, "steps": null, "keys_used": []}
```

With the key changed to `d`:

```text
#########
#S..d.#E#
#.###.#D#
#..A....#
#########
```

```sh
python pcg.py keylock lock2.txt
```

```text
{"solvable": true, "steps": 10, "keys_used": ["d"]}
```

## range

Expressive range: runs `cave`, `bsp` or `walk` over `--seeds` seeds and prints percentiles of floor share, region count, largest-region share and span path, plus how many outputs were distinct. `--csv` writes one row per seed.

```sh
python pcg.py range cave --seeds 50 --csv range.csv
```

```text
{"floor_share": {"p05": 0.3206, "p50": 0.5433, "p95": 0.65, "min": 0.19, "max": 0.6561}, "regions": {"p05": 1, "p50": 1, "p95": 1, "min": 1, "max": 1}, "largest_share": {"p05": 1.0, "p50": 1.0, "p95": 1.0, "min": 1.0, "max": 1.0}, "span_path": {"p05": 50, "p50": 73, "p95": 81, "min": 48, "max": 91}, "distinct_outputs": 50}
```

`--diversity` adds the mean pairwise share of cells that differ between outputs, which catches a generator that makes 50 distinct but near-identical levels:

```sh
python pcg.py range bsp --seeds 30 --diversity
```

```text
{"floor_share": {"p05": 0.2694, "p50": 0.325, "p95": 0.3733, "min": 0.2678, "max": 0.4094}, "regions": {"p05": 1, "p50": 1, "p95": 1, "min": 1, "max": 1}, "largest_share": {"p05": 1.0, "p50": 1.0, "p95": 1.0, "min": 1.0, "max": 1.0}, "span_path": {"p05": 69, "p50": 86, "p95": 117, "min": 68, "max": 147}, "distinct_outputs": 30, "diversity": 0.3889}
```

`--heatmap FILE --x METRIC --y METRIC` writes a 2D histogram PNG of one metric against another, the usual expressive-range plot.

`range rooms` (since 0.4.0) measures the room graph from `rooms` instead of a grid: per seed the room count, edges, cycles, depth (graph diameter in hops), dead ends and mean degree. `--radius` and `--loops` pass through to `rooms`; the heatmap defaults to rooms against depth.

```sh
python pcg.py range rooms --seeds 20 --csv r.csv
```

```text
{"rooms": {"p05": 6, "p50": 8, "p95": 9, "min": 6, "max": 9}, "edges": {"p05": 6, "p50": 8, "p95": 10, "min": 6, "max": 10}, "cycles": {"p05": 1, "p50": 1, "p95": 2, "min": 1, "max": 2}, "depth": {"p05": 3, "p50": 5, "p95": 5, "min": 3, "max": 5}, "dead_ends": {"p05": 1, "p50": 2, "p95": 4, "min": 0, "max": 4}, "mean_degree": {"p05": 2.0, "p50": 2.0, "p95": 2.25, "min": 2.0, "max": 2.25}, "distinct_outputs": 20}
```

## sheet

A contact sheet PNG of a grid generator over many seeds, for looking at the spread by eye. `--first` sets the first seed and `--cols` the columns.

```sh
python pcg.py sheet bsp --seeds 16 --out sheet.png
```

```text
{"out": "sheet.png", "seeds": [1, 16]}
```
