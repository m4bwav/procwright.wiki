# Cave (cellular automata)

`cave`: Random rock at `fill`% then `steps` passes of the 4-5 smoothing rule (a cell becomes wall with 5 or more wall neighbours). Organic caves; can leave pockets, so pair it with `connect`.

**Use it for:** Organic caverns, mines, lairs.

```
python skills/procwright/scripts/pcg.py cave --seed 1 --width 48 --height 32 --out cave.txt
```

![cave](images/cave.png)

The image is `pcg.py sheet cave --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
