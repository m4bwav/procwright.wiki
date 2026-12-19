# Populate a level

`populate`: Places enemies (`m`), treasure (`$`) and checkpoints (`P`) on any level grid, paced by Dijkstra depth from the start: checkpoints at even depth fractions, enemy weight rising as (depth/max)^ramp with none inside the safe radius, treasure preferring dead ends and depth, items kept apart. `populate_stats` checks the rules independently; `--patrol` adds looped patrol routes.

**Use it for:** Turning any generated layout into a playable level with a difficulty ramp; `--range N` with `--gen` reports pacing over many seeds.

```
python skills/procwright/scripts/pcg.py populate --gen bsp --seed 1 --width 60 --height 40 --out level.txt
```

![populate](images/populate.png)

The image is `populate` on `bsp --seed 1 --width 60 --height 40`: red enemies, gold treasure, blue checkpoints.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
