# L-system

`lsys`: Rewrite an axiom with production rules n times, then draw it with a turtle (F forward, + - turn, [ ] push and pop) to SVG.

**Use it for:** Plants, trees, fractal curves.

```
python skills/procwright/scripts/pcg.py lsys --axiom X --rules '{"X":"F+[[X]-X]-F[-FX]+X","F":"FF"}' -n 5 --angle 25 --svg plant.svg
```

![lsys](images/lsys.svg)

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
