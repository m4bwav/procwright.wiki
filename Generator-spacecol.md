# Space colonization

`spacecol`: Runions et al. (2007): scattered attractors pull branch tips toward them; a tip that reaches one removes it. Grows a tree from the bottom middle.

**Use it for:** Roots, rivers, veins, branching cave systems.

```
python skills/procwright/scripts/pcg.py spacecol --seed 1 --width 48 --height 32 --out spacecol.txt
```

![spacecol](images/spacecol.png)

The image is `pcg.py sheet spacecol --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
