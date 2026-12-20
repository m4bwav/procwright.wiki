# Agate and geode slices (agate.py)

`agate.py` (standard library, separate from `pcg.py`, since 0.95.0) draws polished cross-sections of banded agate and crystal-lined geodes.

**How it works.** The outline is a star-shaped blob: a radius from five seeded harmonics plus a smooth ring of bumps, scaled to fit the canvas. An exact Euclidean distance transform (Felzenszwalb and Huttenlocher's two-pass method) gives every cell its distance from the wall, and the bands are offset rings of that distance, bent by smooth noise that fades out at the wall, so each layer follows the shape of the stone the way real chalcedony does. A crust (rind) band always lines the outside. `--style fort` keeps a solid centre; `--style geode` hollows it and lines it with quartz crystals, Voronoi cells seeded on the core wall, each shaded as a two-facet point aimed at the centre. Every slice re-checks itself: one outline with no holes, every wall cell is rind, no two neighbouring cells skip a band (the rings nest), every band and every crystal exists. A slice that fails is re-rolled with half the warp.

**Use it for:** gem and ore icons, mineral backgrounds and textures, a rock-collecting or polishing game, cross-sections in a geology scene.

```
python skills/procwright/scripts/agate.py gen --seed 1-1
```

```text
agate 1-1: fort carnelian, 12 bands, core 17%, 0 crystals, re-rolls 0
check: ok
```

```
python skills/procwright/scripts/agate.py sheet --seed 1 --count 8 --png agate.png
```

![agate](images/agate.png)

Geodes: the same outlines with a hollow, crystal-lined centre.

```
python skills/procwright/scripts/agate.py sheet --seed 1 --count 4 --style geode --png agate-geode.png
```

![agate geodes](images/agate-geode.png)

Expressive range over seeds (96 px slices):

```
python skills/procwright/scripts/agate.py range --seeds 50 --style geode
```

```text
50 seeds: 0 check failures, 3 re-rolls, 50 distinct, bands p50 5 (3..8), core share p50 0.22
```

Knobs: `--style fort|geode`, `--palette mix|carnelian|blue-lace|moss|grey|amethyst`, `--warp` (band wobble, 0 gives pure offset rings), `--size` (pixels; bands keep their pixel width, so bigger slices get more bands), `gen --json` (summary with band count, core share, crystal count and hash), `gen --png`.

## Eye agate (since 0.99.0)

`--eyes N` sets up to N eye spots (four rings around a dark pupil) in the outer third of the bands, apart from each other and inside the stone. They come from their own seeded stream, so `--eyes 0` (the default) leaves every slice byte-identical.

![agate eyes](images/agate-eyes.png)

```sh
python skills/procwright/scripts/agate.py sheet --seed 1 --count 8 --eyes 5 --png agate-eyes.png
```

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
