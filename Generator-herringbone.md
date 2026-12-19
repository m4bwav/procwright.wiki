# Herringbone Wang tiles

`herringbone`: Sean Barrett's herringbone Wang tiles (2010): 2x1 bricks in a herringbone, each brick edge open or closed, so tile seams never line up into a visible grid.

**Use it for:** Large maps from small hand-made chunks without grid seams.

```
python skills/procwright/scripts/pcg.py herringbone --seed 1 --width 48 --height 32 --out herringbone.txt
```

![herringbone](images/herringbone.png)

The image is `pcg.py sheet herringbone --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
