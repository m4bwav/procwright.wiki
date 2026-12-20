# Noise and fBm

`noise`: Value, Perlin, Worley or simplex noise with fBm octaves, ridged mode and domain warp; writes a PNG or PGM plus stats. The second image adds `--warp 1` (marbled; 0.5-2 is the useful range, above about 3 it turns to static).

**Use it for:** Heightmaps, clouds, textures, biome masks.

```
python skills/procwright/scripts/pcg.py noise --seed 7 --octaves 5 --out noise.png
```

![noise](images/noise.png)

![noise with domain warp](images/noise-warp.png)

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
