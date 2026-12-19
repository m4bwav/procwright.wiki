# Cyclic dungeon

`cyclic`: Dormans cycles: a lock-and-key cycle with a one-way valve on a `sieve` room tree, so the player loops back instead of backtracking.

**Use it for:** Levels that return you to the start by a shortcut.

```
python skills/procwright/scripts/pcg.py cyclic --seed 1 --width 48 --height 32 --out cyclic.txt
```

![cyclic](images/cyclic.png)

The image is `pcg.py sheet cyclic --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
