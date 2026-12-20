Levels, tracks and courses: platformers, golf, racetracks, ships, paths and pacing. One part of the [Recipes](Recipes); the others are in the sidebar.

## Platformer levels that are always beatable

```
python skills/procwright/scripts/pcg.py platform --seed 1
```

See [Side-view platformer levels](Generator-platform).

## A golf hole or 18-hole course with a fair par

```
python skills/procwright/scripts/pcg.py golf --seed 1 --holes 18 --stats
```

See [Golf holes and courses](Generator-golf).

## Race tracks that never cross themselves

```
python skills/procwright/scripts/pcg.py racetrack --seed 1 --stats
```

See [Closed racetrack circuits](Generator-racetrack).

## Ship deck plans with every room reachable

```
python skills/procwright/scripts/pcg.py ship --seed 1 --kind freighter
```

See [Ship and vehicle deck plans](Generator-ship).

## Shortest path across a level, with terrain costs

```
python skills/procwright/scripts/pcg.py path cave.txt --start 30,1 --goal 21,30
```

See [A* path on a grid](Generator-path).

## Distance field for chase, flee and pacing

```
python skills/procwright/scripts/pcg.py dmap cave.txt --out dist.txt
```

See [Dijkstra map](Generator-dmap).

## Enemies, treasure and checkpoints paced by depth

```
python skills/procwright/scripts/pcg.py populate --gen bsp --seed 1 --width 60 --height 40 --out level.txt
```

See [Populate a level](Generator-populate).

## Furnish a dungeon by room role

```sh
python skills/procwright/scripts/pcg.py dress --gen bsp --seed 3 --out dressed.txt
```

See [Dress a dungeon with furniture](Generator-dress).
