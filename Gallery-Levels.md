Levels, tracks and courses: platformers, golf, racetracks, ships, paths and pacing. One part of the [Gallery](Gallery); the others are in the sidebar.

## [Side-view platformer levels](Generator-platform)

Spelunky-style levels: a solution path winds through a grid of rooms, each room is filled from random chunks, and a jump-reachability search (jump height `--jump`, gap `--reach`) proves the exit can be reached from the start.

![platform](images/platform.png)

```sh
# shows: Seeds 1-4 side by side: walls ink, start green, exit gold.
# pcg as a library: pcg.platform(sd)
# picture: python tools/wiki_gallery.py images --only platform
```

## [Golf holes and courses](Generator-golf)

The par (rolled 3, 4 or 5 at 2:5:2, or `--par`) picks a yardage band.

![golf](images/golf.png)

```sh
python skills/procwright/scripts/pcg.py golf --seed 1 --json
python skills/procwright/scripts/pcg.py golf --seed 2 --json
python skills/procwright/scripts/pcg.py golf --seed 3 --json
python skills/procwright/scripts/pcg.py golf --seed 4 --json
# picture: python tools/wiki_gallery.py images --only golf
```

## [Closed racetrack circuits](Generator-racetrack)

Random points, their convex hull, a midpoint per hull edge pushed in or out by up to `--rough` of the edge, control points pushed apart to `--min-dist`, corners sharper than `--max-turn` degrees eased, then a closed Catmull-Rom spline.

![racetrack](images/racetrack.png)

```sh
python skills/procwright/scripts/pcg.py racetrack --seed 1 --json
python skills/procwright/scripts/pcg.py racetrack --seed 2 --json
python skills/procwright/scripts/pcg.py racetrack --seed 3 --json
python skills/procwright/scripts/pcg.py racetrack --seed 4 --json
# picture: python tools/wiki_gallery.py images --only racetrack
```

## [Ship and vehicle deck plans](Generator-ship)

A mirror-symmetric hull from a half-width profile (stern step, flat midships, bow taper by kind: blunt freighter, long pointed warship, curved yacht), a spine corridor on the centre line, engine room aft and bridge forward, then rooms 3 to 6 cells wide packed along both sides, each with one door onto the spine.

![ship](images/ship.png)

```sh
python skills/procwright/scripts/pcg.py ship --seed 1
python skills/procwright/scripts/pcg.py ship --seed 2
python skills/procwright/scripts/pcg.py ship --seed 3
python skills/procwright/scripts/pcg.py ship --seed 1 --wreck
# picture: python tools/wiki_gallery.py images --only ship
```

## [A* path on a grid](Generator-path)

A* over any character grid, 4-connected, with a Manhattan heuristic scaled by the cheapest glyph cost.

![path](images/path.png)

```sh
# pcg as a library: pcg.astar(g, fl[0], fl[-1])
# picture: python tools/wiki_gallery.py images --only path
```

## [Dijkstra map](Generator-dmap)

A multi-source Dijkstra map (Brogue style): the distance from the nearest source to every reachable floor cell, with optional glyph costs.

![dmap](images/dmap.png)

```sh
# pcg as a library: pcg.dijkstra_map(g, fl[:1])
# picture: python tools/wiki_gallery.py images --only dmap
```

## [Populate a level](Generator-populate)

Places enemies (`m`), treasure (`$`) and checkpoints (`P`) on any level grid, paced by Dijkstra depth from the start: checkpoints at even depth fractions, enemy weight rising as (depth/max)^ramp with none inside the safe radius, treasure preferring dead ends and depth, items kept apart.

![populate](images/populate.png)

```sh
# picture: python tools/wiki_gallery.py images --only populate
```

## [Dress a dungeon with furniture](Generator-dress)

Furnishes any dungeon grid by room role: torches, tables, beds, bookshelves, altars, coffins, chests, a throne and corridor rubble, never blocking a path.

![dress](images/dress.png)

```sh
python skills/procwright/scripts/pcg.py dress --gen lockkey --seed 1 --png dress.png
```
