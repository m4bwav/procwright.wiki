# Whole planets (planet.py)

`planet.py` (a separate script from `pcg.py`; it needs numpy, scipy and Pillow) builds whole planets that follow planetary physics: mountain height limited by 1/g, craters on the N(>D) ~ D^-2 law with simple bowls turning complex above a gravity-scaled diameter, plate tectonics or a stagnant lid, and river erosion only where a liquid exists. Archetypes include earthlike, superearth, moon, mars, venus, lava, deadworld, europa, ocean and hycean (`planet.py list`). `make` writes 16-bit height, albedo, emission, normal maps, globe and surface renders and a stats JSON; `sheet` renders every archetype; `check` tests a planet against its rules.

**Use it for:** space games, star-map planets you can land on, worldbuilding.

```
python skills/procwright/scripts/planet.py make mars --width 2048 --out out/
```

![planet](images/planet.png)

The image is `planet.py sheet`: every archetype as a globe.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
