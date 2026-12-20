Patterns, tiles and space: L-systems, tiles, automata, textures, galaxies, constellations, creatures, circuit boards, ray guns and agates. One part of the [Gallery](Gallery); the others are in the sidebar.

## [L-system](Generator-lsys)

Rewrite an axiom with production rules n times, then draw it with a turtle (F forward, + - turn, [ ] push and pop) to SVG.

![lsys](images/lsys.svg)

```sh
python skills/procwright/scripts/pcg.py lsys --axiom X --rules '{"X":"F+[[X]-X]-F[-FX]+X","F":"FF"}' -n 5 --angle 25 --svg lsys.svg
```

## [Wave function collapse (tiled)](Generator-wfc)

The simple tiled model: every cell starts with every tile allowed, the lowest-entropy cell is collapsed to a weighted tile choice, and the adjacency rules (`R` and `D`, with `L` and `U` derived) are propagated until the grid is solved or a contradiction triggers a restart.

![wfc](images/wfc.png)

```sh
# pcg as a library: pcg.wfc(1, ts, 32, 20)
# picture: python tools/wiki_gallery.py images --only wfc
```

## [Autotiling (47 blob, 16 Wang, corner)](Generator-autotile)

Reads each cell's neighbours and picks the tile index: the 47-tile blob set (8 neighbours, corners only count when both sides are solid), the 16-tile Wang edge set, or the corner set on the dual grid (marching squares), with `--terrain` for several terrain levels.

![autotile](images/autotile.png)

```sh
python skills/procwright/scripts/pcg.py autotile --gen cave --seed 1 --png autotile.png
```

## [Cellular automata: Life, Generations, Larger than Life](Generator-life)

Runs a Life-like rule string (`B3/S23`, `23/3`), a Generations rule (`B2/S/C3`), a Larger than Life range rule in Golly form (`R5,C0,M1,S34..58,B34..45,NM`, or names such as `bosco`, `majority`), hex `H` or von Neumann `V` neighbourhoods, from a random soup or a pattern file (`--grid`, Golly RLE read and `--rle` write).

![life](images/life.png)

```sh
python skills/procwright/scripts/pcg.py life --seed 2 --width 96 --height 64 --steps 60 --png life.png
```

## [Texture synthesis from an exemplar](Generator-texsynth)

Grows a larger texture from a small exemplar (a text grid, a PPM, or the built-ins `bricks`, `pebbles`, `weave`) by Efros-Freeman image quilting with a minimum-error boundary cut, or by Efros-Leung pixel sampling (`--method efros`).

![texsynth](images/texsynth.png)

```sh
# shows: Three built-in exemplars (left) each quilted to 64x32 (right), one row per exemplar.
# pcg as a library: pcg.texsynth(ex, 64, 32, i + 1, "quilt", patch=6, overlap=2)
# picture: python tools/wiki_gallery.py images --only texsynth
```

## [Spiral galaxy with star systems](Generator-galaxy)

Places stars on 1-6 logarithmic spiral arms plus a central bulge, assigns spectral classes by census weights, and gives each star planets seeded by (seed, star id) alone, so `--system ID` prints the same system as the star inside its galaxy.

![galaxy](images/galaxy.png)

```sh
python skills/procwright/scripts/pcg.py galaxy --seed 4 --stars 4000 --out galaxy.png
```

## [Constellations, star names and myths](Generator-constellation)

Scatters stars with a power-law magnitude count, joins the bright ones by a minimum spanning tree cut at 1.6x the median edge (pieces above `--max-size` split), adds loops from non-crossing relative-neighbourhood edges, then names each figure with a Markov name (rude words blocked), labels its stars with Greek letters and picks a figure and a myth blurb that fit its shape.

![constellation](images/constellation.png)

```sh
# shows: Seed 1 sky: stars sized and lit by magnitude, figure lines in gold.
# pcg as a library: pcg.constellation(1)
# picture: python tools/wiki_gallery.py images --only constellation
```

## [Creatures from body parts](Generator-creature)

Picks a root body and fills its typed sockets (head, wing, leg, tail) from a part library, mirroring paired limbs and capping sockets when the part budget runs out.

![creature](images/creature.svg)

```sh
python skills/procwright/scripts/pcg.py creature --seed 1
# picture: python tools/wiki_gallery.py images --only creature
```

## [Diffusion-limited aggregation](Generator-dla)

Random walkers wander until they touch the cluster, then stick.

![dla](images/dla.png)

```sh
python skills/procwright/scripts/pcg.py sheet dla --seeds 8 --cols 4 --out dla.png
```

## [Space colonization](Generator-spacecol)

Runions et al.

![spacecol](images/spacecol.png)

```sh
python skills/procwright/scripts/pcg.py sheet spacecol --seeds 8 --cols 4 --out spacecol.png
```

## [Circuit boards](Generator-pcb)

Chips, parts and nets routed on two copper layers with 45-degree traces and vias; never crossing.

![pcb](images/pcb.png)

```sh
python skills/procwright/scripts/pcb.py gen --seed 3 --png pcb.png
```

## [Ray guns from parts](Generator-raygun)

Sci-fi guns assembled from typed parts with rolled stats; the strip is the rarity, the bars the stats.

![raygun](images/raygun.png)

```sh
python skills/procwright/scripts/raygun.py sheet --seed 1 --count 8 --png raygun.png
```

## [Agate and geode slices](Generator-agate)

Banded agate slices: offset rings of the distance from the stone's wall, bent by smooth noise, with a crust on the outside.

![agate](images/agate.png)

```sh
python skills/procwright/scripts/agate.py sheet --seed 1 --count 8 --png agate.png
```

## [Eye agate](Generator-agate)

The same slices with eye spots: small ring-and-pupil circles set into the outer bands (`--eyes 5`).

![agate eyes](images/agate-eyes.png)

```sh
python skills/procwright/scripts/agate.py sheet --seed 1 --count 8 --eyes 5 --png agate-eyes.png
```

## [Pixel sprites](Generator-sprite)

Seeded pixel characters, monsters and ships from mirrored half templates, each outlined and checked.

![sprite](images/sprite.png)

```sh
python skills/procwright/scripts/sprite.py sheet --seed 1 --count 16 --kind mix --png sprite.png
```
