# World history chronicles

`history`: runs factions on a region graph for N years: settle, war, conquest, alliance, betrayal, split and fall, written as a dated chronicle. A replay of the chronicle checks it, so no fallen faction ever acts and every region has one owner.

**Use it for:** lore books, backstory for a map, quest hooks.

```
python skills/procwright/scripts/pcg.py history --seed 1 --years 60
```

![history](images/history.svg)

The image is the first lines of the seed 1 chronicle.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
