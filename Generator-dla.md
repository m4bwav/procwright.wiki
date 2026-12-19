# Diffusion-limited aggregation

`dla`: Random walkers wander until they touch the cluster, then stick. Branching coral-like growth, one region by construction.

**Use it for:** Coral, frost, cave tunnels, lightning-like branching.

```
python skills/procwright/scripts/pcg.py dla --seed 1 --width 48 --height 32 --out dla.txt
```

![dla](images/dla.png)

The image is `pcg.py sheet dla --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
