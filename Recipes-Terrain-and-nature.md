Terrain and nature: noise, erosion, regions, roads, planets, scatter and living systems. One part of the [Recipes](Recipes); the others are in the sidebar.

## Heightmaps, clouds, textures, biome masks

```
python skills/procwright/scripts/pcg.py noise --seed 7 --octaves 5 --out noise.png
```

See [Noise and fBm](Generator-noise).

## Terrain that looks weathered instead of noisy

```
python skills/procwright/scripts/pcg.py erode --seed 3 --out erode.png
```

See [Hydraulic erosion](Generator-erode).

## Territories, biomes, cracked ground, stained glass

```
python skills/procwright/scripts/pcg.py voronoi --seed 5 --out voronoi.png
```

See [Voronoi regions](Generator-voronoi).

## Roads that follow valleys and share trunks

```
python skills/procwright/scripts/pcg.py roads --seed 1 --range 4 --sheet roads.png
```

See [Roads between towns over terrain](Generator-roads).

## City streets, blocks and lots

```
python skills/procwright/scripts/pcg.py streets --seed 1 --out streets.png
```

See [City streets by road growth](Generator-streets).

## Whole planets (planet.py)

```
python skills/procwright/scripts/planet.py make mars --width 2048 --out out/
```

See [Whole planets (planet.py)](Generator-planet).

## 3D voxel caves (voxcave.py)

```
python skills/procwright/scripts/voxcave.py ca --seed 1 --width 48 --height 48 --depth 8 --connect tunnel --sheet caves.png
```

See [3D voxel caves (voxcave.py)](Generator-voxcave).

## Even scatter of trees, rocks and props

```
python skills/procwright/scripts/pcg.py poisson --seed 1 --width 96 --height 60 --radius 4 --out points.json
```

See [Poisson-disc scatter](Generator-poisson).

## Forest that grows by competing for light

```
python skills/procwright/scripts/pcg.py forest --seed 1 --years 400
```

See [Forest succession (gap model)](Generator-forest).

## Predator and prey populations that cycle

```
python skills/procwright/scripts/pcg.py ecosim --seed 1 --stats
```

See [Predator, prey and grass ecosystem](Generator-ecosim).
