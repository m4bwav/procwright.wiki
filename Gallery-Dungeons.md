Dungeons and caves: rooms, corridors, caves and dungeon structure. One part of the [Gallery](Gallery); the others are in the sidebar.

## [Cave (cellular automata)](Generator-cave)

Random rock at `fill`% then `steps` passes of the 4-5 smoothing rule (a cell becomes wall with 5 or more wall neighbours).

![cave](images/cave.png)

```sh
python skills/procwright/scripts/pcg.py sheet cave --seeds 8 --cols 4 --out cave.png
```

## [BSP dungeon](Generator-bsp)

Binary space partition: split the map until leaves reach `min_leaf`, one room per leaf, corridors join sibling leaves bottom up, so every room is reachable.

![bsp](images/bsp.png)

```sh
python skills/procwright/scripts/pcg.py sheet bsp --seeds 8 --cols 4 --out bsp.png
```

## [Drunkard walk](Generator-walk)

A random walker from the centre carves floor until `share`% of the map is open.

![walk](images/walk.png)

```sh
python skills/procwright/scripts/pcg.py sheet walk --seeds 8 --cols 4 --out walk.png
```

## [Rogue (1980) layout](Generator-rogue)

Split the map into a cols x rows grid, one room per cell, join neighbours by a random spanning tree plus `loops` extra links with L-shaped corridors.

![rogue](images/rogue.png)

```sh
python skills/procwright/scripts/pcg.py sheet rogue --seeds 8 --cols 4 --out rogue.png
```

## [Polyomino room sieve](Generator-sieve)

Two-pass room fitting: a drunkard walk grows a blob on a coarse grid (blueprint), then a sieve cuts it into rectangular rooms joined by doors.

![sieve](images/sieve.png)

```sh
python skills/procwright/scripts/pcg.py sheet sieve --seeds 8 --cols 4 --out sieve.png
```

## [Ruined dungeon](Generator-ruin)

A `sieve` layout, then weathering passes that break walls and open rooms into each other.

![ruin](images/ruin.png)

```sh
python skills/procwright/scripts/pcg.py sheet ruin --seeds 8 --cols 4 --out ruin.png
```

## [Lock-and-key dungeon](Generator-lockkey)

Mission first, after Dormans: a `sieve` room tree, start S, exit E in the farthest room, doors A, B, C on the S-to-E path with keys a, b, c placed before their doors. On the sheet: start green, exit blue, locks red, keys gold.

![lockkey](images/lockkey.png)

```sh
python skills/procwright/scripts/pcg.py sheet lockkey --seeds 8 --cols 4 --out lockkey.png
```

## [Cyclic dungeon](Generator-cyclic)

Dormans cycles: a lock-and-key cycle with a one-way valve on a `sieve` room tree, so the player loops back instead of backtracking.

![cyclic](images/cyclic.png)

```sh
python skills/procwright/scripts/pcg.py sheet cyclic --seeds 8 --cols 4 --out cyclic.png
```

## [Mission graph to rooms](Generator-mission)

A Dormans mission graph is built by rewriting (chain of tasks, locks, loops, valves, secrets), then embedded on a coarse grid: one room per node, one corridor per edge, doors where the graph has locks.

![mission](images/mission.png)

```sh
python skills/procwright/scripts/pcg.py sheet mission --seeds 8 --cols 4 --out mission.png
```

## [Herringbone Wang tiles](Generator-herringbone)

Sean Barrett's herringbone Wang tiles (2010): 2x1 bricks in a herringbone, each brick edge open or closed, so tile seams never line up into a visible grid.

![herringbone](images/herringbone.png)

```sh
python skills/procwright/scripts/pcg.py sheet herringbone --seeds 8 --cols 4 --out herringbone.png
```

## [Building floorplan](Generator-floorplan)

Recursive room subdivision: split the footprint along its longer side until every room fits `max_room`, cut a corner notch, add doors on a spanning tree plus loops.

![floorplan](images/floorplan.png)

```sh
python skills/procwright/scripts/pcg.py sheet floorplan --seeds 8 --cols 4 --out floorplan.png
```

## [Prefab stitching](Generator-prefab)

Hand-made room templates (rotated) stitched door to door with overlap rejection, then checked connected.

![prefab](images/prefab.png)

```sh
python skills/procwright/scripts/pcg.py sheet prefab --seeds 8 --cols 4 --out prefab.png
```

## [Room graph (Delaunay + MST + loops)](Generator-rooms)

Rooms are Poisson-disc points; a Delaunay triangulation links neighbours, a minimum spanning tree keeps the level connected, and a share (`--loops`) of the leftover edges is added back so the map has cycles instead of a pure tree.

![rooms](images/rooms.png)

```sh
# pcg as a library: pcg.room_graph(1, 100, 60, 9)
# picture: python tools/wiki_gallery.py images --only rooms
```
