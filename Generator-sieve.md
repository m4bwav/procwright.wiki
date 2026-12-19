# Polyomino room sieve

`sieve`: Two-pass room fitting: a drunkard walk grows a blob on a coarse grid (blueprint), then a sieve cuts it into rectangular rooms joined by doors.

**Use it for:** Dungeons whose rooms pack tightly with no long corridors.

```
python skills/procwright/scripts/pcg.py sieve --seed 1 --width 48 --height 32 --out sieve.txt
```

![sieve](images/sieve.png)

The image is `pcg.py sheet sieve --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
