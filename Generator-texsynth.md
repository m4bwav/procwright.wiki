# Texture synthesis from an exemplar

`texsynth`: Grows a larger texture from a small exemplar (a text grid, a PPM, or the built-ins `bricks`, `pebbles`, `weave`) by Efros-Freeman image quilting with a minimum-error boundary cut, or by Efros-Leung pixel sampling (`--method efros`). Every output cell records the exemplar cell it came from, so `--stats` checks that each copied value matches its source, that 3x3 windows of the output occur in the exemplar far more often than a shuffled baseline, and the seam error.

**Use it for:** Tile and floor patterns that do not repeat, filling a map region in the style of a hand-made sample, terrain glyph textures.

```
python skills/procwright/scripts/pcg.py texsynth --exemplar bricks --seed 1 --width 64 --height 32 --patch 6
```

![texsynth](images/texsynth.png)

The image shows the three built-in exemplars (left) each quilted to 64x32 (right), seeds 1-3, patch 6, overlap 2.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
