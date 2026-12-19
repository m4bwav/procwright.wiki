# Lock-and-key dungeon

`lockkey`: Mission first, after Dormans: a `sieve` room tree, start S, exit E in the farthest room, doors A, B, C on the S-to-E path with keys a, b, c placed before their doors. Solvable by construction and checked with `keylock`.

**Use it for:** Zelda-style key gating.

```
python skills/procwright/scripts/pcg.py lockkey --seed 1 --width 48 --height 32 --out lockkey.txt
```

![lockkey](images/lockkey.png)

The image is `pcg.py sheet lockkey --seeds 8 --cols 4`: eight seeds side by side.

Grid generators also work with `range` (expressive range over seeds), `sheet` (contact sheet) and `connect` (connectivity check).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
