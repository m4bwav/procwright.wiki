Dungeons and caves: rooms, corridors, caves and dungeon structure. One part of the [Recipes](Recipes); the others are in the sidebar.

## Organic caverns, mines, lairs

```
python skills/procwright/scripts/pcg.py cave --seed 1 --width 48 --height 32 --out cave.txt
```

See [Cave (cellular automata)](Generator-cave).

## Classic rooms-and-corridors dungeons

```
python skills/procwright/scripts/pcg.py bsp --seed 1 --width 48 --height 32 --out bsp.txt
```

See [BSP dungeon](Generator-bsp).

## Winding caves and tunnels with no rooms

```
python skills/procwright/scripts/pcg.py walk --seed 1 --width 48 --height 32 --out walk.txt
```

See [Drunkard walk](Generator-walk).

## Retro roguelike floors

```
python skills/procwright/scripts/pcg.py rogue --seed 1 --width 48 --height 32 --out rogue.txt
```

See [Rogue (1980) layout](Generator-rogue).

## Dungeons whose rooms pack tightly with no long corridors

```
python skills/procwright/scripts/pcg.py sieve --seed 1 --width 48 --height 32 --out sieve.txt
```

See [Polyomino room sieve](Generator-sieve).

## Collapsed temples, abandoned bases

```
python skills/procwright/scripts/pcg.py ruin --seed 1 --width 48 --height 32 --out ruin.txt
```

See [Ruined dungeon](Generator-ruin).

## Zelda-style key gating

```
python skills/procwright/scripts/pcg.py lockkey --seed 1 --width 48 --height 32 --out lockkey.txt
```

See [Lock-and-key dungeon](Generator-lockkey).

## Levels that return you to the start by a shortcut

```
python skills/procwright/scripts/pcg.py cyclic --seed 1 --width 48 --height 32 --out cyclic.txt
```

See [Cyclic dungeon](Generator-cyclic).

## Designing the play sequence first, then the space

```
python skills/procwright/scripts/pcg.py mission --seed 1 --width 64 --height 48 --out mission.txt
```

See [Mission graph to rooms](Generator-mission).

## Large maps from small hand-made chunks without grid seams

```
python skills/procwright/scripts/pcg.py herringbone --seed 1 --width 48 --height 32 --out herringbone.txt
```

See [Herringbone Wang tiles](Generator-herringbone).

## House and office interiors

```
python skills/procwright/scripts/pcg.py floorplan --seed 1 --width 32 --height 24 --out floorplan.txt
```

See [Building floorplan](Generator-floorplan).

## Levels from authored rooms, like Spelunky or Binding of Isaac chunks

```
python skills/procwright/scripts/pcg.py prefab --seed 1 --width 48 --height 32 --out prefab.txt
```

See [Prefab stitching](Generator-prefab).

## Dungeon room graph with a few loops

```
python skills/procwright/scripts/pcg.py rooms --seed 1 --width 100 --height 60 --radius 9 --loops 0.15
```

See [Room graph (Delaunay + MST + loops)](Generator-rooms).
