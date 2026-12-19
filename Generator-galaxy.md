# Spiral galaxy with star systems

`galaxy`: Places stars on 1-6 logarithmic spiral arms plus a central bulge, assigns spectral classes by census weights, and gives each star planets seeded by (seed, star id) alone, so `--system ID` prints the same system as the star inside its galaxy. Orbits step by ratios of 1.4-2.0, with a frost line and a habitable zone per star. `--range` runs the rule checks over seeds; `--out` writes a top-down star map.

**Use it for:** Space games with a browsable galaxy, star maps where any system can be generated on demand without generating the rest.

```
python skills/procwright/scripts/pcg.py galaxy --seed 4 --stars 4000 --out galaxy.png
```

![galaxy](images/galaxy.png)

The image is `galaxy --seed 4 --stars 4000 --out`: the top-down star map.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
