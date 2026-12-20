Patterns, tiles and space: L-systems, tiles, automata, textures, galaxies, constellations, creatures, circuit boards, ray guns and agates. One part of the [Recipes](Recipes); the others are in the sidebar.

## Plants, trees, fractal curves

```
python skills/procwright/scripts/pcg.py lsys --axiom X --rules '{"X":"F+[[X]-X]-F[-FX]+X","F":"FF"}' -n 5 --angle 25 --svg plant.svg
```

See [L-system](Generator-lsys).

## Tiles that must fit their neighbours (pipes, roads, walls)

```
python skills/procwright/scripts/pcg.py wfc skills/procwright/examples/pipes.json --seed 1 --width 32 --height 20 --out pipes.txt
```

See [Wave function collapse (tiled)](Generator-wfc).

## Wall/floor grid to tilemap indices

```
python skills/procwright/scripts/pcg.py autotile --gen cave --seed 1 --png tiles.png
```

See [Autotiling (47 blob, 16 Wang, corner)](Generator-autotile).

## Life, Generations and range rules on a grid

```
python skills/procwright/scripts/pcg.py life --seed 2 --width 96 --height 64 --steps 60 --png life.png
```

See [Cellular automata: Life, Generations, Larger than Life](Generator-life).

## Bigger texture from a small sample

```
python skills/procwright/scripts/pcg.py texsynth --exemplar bricks --seed 1 --width 64 --height 32 --patch 6
```

See [Texture synthesis from an exemplar](Generator-texsynth).

## A galaxy whose star systems generate on demand

```
python skills/procwright/scripts/pcg.py galaxy --seed 4 --stars 4000 --out galaxy.png
```

See [Spiral galaxy with star systems](Generator-galaxy).

## A night sky with named constellations

```
python skills/procwright/scripts/pcg.py constellation --seed 1 --json
```

See [Constellations, star names and myths](Generator-constellation).

## Creatures assembled from parts

```
python skills/procwright/scripts/pcg.py creature --seed 1
```

See [Creatures from body parts](Generator-creature).

## Coral, frost, cave tunnels, lightning-like branching

```
python skills/procwright/scripts/pcg.py dla --seed 1 --width 48 --height 32 --out dla.txt
```

See [Diffusion-limited aggregation](Generator-dla).

## Roots, rivers, veins, branching cave systems

```
python skills/procwright/scripts/pcg.py spacecol --seed 1 --width 48 --height 32 --out spacecol.txt
```

See [Space colonization](Generator-spacecol).

## Circuit-board backgrounds, wiring and hacking minigames

```
python skills/procwright/scripts/pcb.py gen --seed 3 --png pcb.png
```

See [Circuit boards](Generator-pcb).

## Loot ray guns built from parts, with rarity and stats

```
python skills/procwright/scripts/raygun.py sheet --seed 1 --count 8 --png raygun.png
```

See [Ray guns from parts](Generator-raygun).

## Banded agate and crystal geode slices for item art

```
python skills/procwright/scripts/agate.py sheet --seed 1 --count 8 --png agate.png
```

See [Agate and geode slices](Generator-agate).

## Pixel-art enemies, NPCs and ships

```
python skills/procwright/scripts/sprite.py sheet --seed 1 --count 16 --kind mix --png sprite.png
```

See [Pixel sprites](Generator-sprite).
