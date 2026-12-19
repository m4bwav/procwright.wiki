# Cocktail recipes from family templates

`cocktail`: fills a drink family (sour, stirred, highball and others) with ingredients by role, in the classic ratios, then scores harmony, volume, ABV, sugar and acid and lists rule breaks. Names come from the base spirit and a word list. `--family` picks one family, `--check recipe.json` checks a recipe you wrote, `--range N` gives expressive range.

**Use it for:** tavern menus, crafting systems, flavour text that has to add up.

```
python skills/procwright/scripts/pcg.py cocktail --seed 1
```

![cocktail](images/cocktail.svg)

The image is the seed 1 recipe with its stats line.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
