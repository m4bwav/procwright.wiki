# Constellations, star names and myths

`constellation`: Scatters stars with a power-law magnitude count, joins the bright ones by a minimum spanning tree cut at 1.6x the median edge (pieces above `--max-size` split), adds loops from non-crossing relative-neighbourhood edges, then names each figure with a Markov name (rude words blocked), labels its stars with Greek letters and picks a figure and a myth blurb that fit its shape. `--json` prints stars and figures; `--range` reports figures, loops and the magnitude slope over seeds.

**Use it for:** Night skies for a fantasy or sci-fi world, navigation or star-lore puzzles, flavour text for a calendar.

```
python skills/procwright/scripts/pcg.py constellation --seed 1 --json
```

![constellation](images/constellation.png)

The image draws seed 1 from `--json`: stars sized and lit by magnitude, figure lines in gold.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
