Terrain and nature: noise, erosion, regions, roads, planets, scatter and living systems. One part of the [Gallery](Gallery); the others are in the sidebar.

## [Noise and fBm](Generator-noise)

Value, Perlin, Worley or simplex noise with fBm octaves, ridged mode and domain warp; writes a PNG or PGM plus stats.

![noise](images/noise.png)

```sh
python skills/procwright/scripts/pcg.py noise --seed 7 --octaves 5 --out noise.png
```

## [Hydraulic erosion](Generator-erode)

Droplet hydraulic erosion of an fBm heightmap: droplets pick up and drop sediment along the slope, carving gullies; optional thermal erosion.

![erode](images/erode.png)

```sh
python skills/procwright/scripts/pcg.py erode --seed 3 --out erode.png
```

## [Voronoi regions](Generator-voronoi)

Seeded sites with optional Lloyd relaxation, every pixel coloured by its nearest site.

![voronoi](images/voronoi.png)

```sh
python skills/procwright/scripts/pcg.py voronoi --seed 5 --out voronoi.png
```

## [Roads between towns over terrain](Generator-roads)

Builds a heightmap with sea and rivers, places towns, and routes roads between them by least-cost search where rising ground (`--slope`) and river crossings (`--bridge`) cost extra and cells already road are cheaper (`--reuse`), so roads share trunks and follow valleys.

![roads](images/roads.png)

```sh
python skills/procwright/scripts/pcg.py roads --seed 1 --range 4 --sheet roads.png
```

## [City streets by road growth](Generator-streets)

Grows a city street network the Parish-Mueller way: highways and side streets extend from a queue, and local constraints snap a new segment to a nearby node, cut it at a crossing, extend it onto a road it nearly reaches, or drop it when it would meet a road at under 30 degrees.

![streets](images/streets.png)

```sh
python skills/procwright/scripts/pcg.py streets --seed 1 --out streets.png
```

## [Whole planets (planet.py)](Generator-planet)

`planet.py` (a separate script from `pcg.py`; it needs numpy, scipy and Pillow) builds whole planets that follow planetary physics: mountain height limited by 1/g, craters on the N(>D) ~ D^-2 law with simple bowls turning complex above a gravity-scaled diameter, plate tectonics or a stagnant lid, and river erosion only where a liquid exists.

![planet](images/planet.png)

```sh
python skills/procwright/scripts/planet.py sheet --seed 1 --out planet-out
```

## [3D voxel caves (voxcave.py)](Generator-voxcave)

`voxcave.py` (standard library, separate from `pcg.py`) builds 3D caves: `ca` smooths random rock with a cellular automaton on the 26-neighbourhood, `worms` carves branching Perlin-worm tunnels.

![voxcave](images/voxcave.png)

```sh
python skills/procwright/scripts/voxcave.py ca --seed 1 --width 48 --height 48 --depth 8 --connect tunnel --sheet voxcave.png
```

## [Poisson-disc scatter](Generator-poisson)

Bridson's algorithm: keep an active list, try up to 30 random candidates in the ring between r and 2r around an active point, and accept one only if no point lies within r (checked through a background grid of cell size r/sqrt 2).

![poisson](images/poisson.png)

```sh
# pcg as a library: pcg.poisson(1, 96, 60, 4)
# picture: python tools/wiki_gallery.py images --only poisson
```

## [Forest succession (gap model)](Generator-forest)

An individual-based gap model: trees on a grid compete for light, shaded by taller neighbours within two cells.

![forest](images/forest.png)

```sh
# shows: Seed 1 after 400 years: tree map (birch pale, oak mid, beech dark, brighter = taller),
# pcg as a library: pcg.forest(1)
# picture: python tools/wiki_gallery.py images --only forest
```

## [Predator, prey and grass ecosystem](Generator-ecosim)

Wilensky's wolf-sheep-grass agent model on a torus with a seeded, shuffled agent order. The picture shows each species on its own scale (grass, sheep, wolves) and, on the right, sheep against wolves: the predator-prey cycle as a loop from the green start dot to the dark end dot.

![ecosim](images/ecosim.png)

```sh
# shows: Seed 1 wolf-sheep-grass run over 800 steps. Left: one panel per species, each scaled
# pcg as a library: pcg.ecosim(1)
# picture: python tools/wiki_gallery.py images --only ecosim
```
