# Side-view platformer levels

`platform`: Spelunky-style levels: a solution path winds through a grid of rooms, each room is filled from random chunks, and a jump-reachability search (jump height `--jump`, gap `--reach`) proves the exit can be reached from the start. Failing levels are re-rolled, then repaired by clearing to the floor. `--range` reports jumps, path rooms and repairs over seeds; `platform_stats` re-checks every level.

**Use it for:** 2D platformers and roguelites with levels that are always beatable.

```
python skills/procwright/scripts/pcg.py platform --seed 1
```

![platform](images/platform.png)

The image is seeds 1-4: walls dark, start green, exit gold.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
