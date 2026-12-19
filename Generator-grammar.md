# Tracery grammars

`grammar`: expands a Tracery-style JSON grammar: `#symbol#` is replaced by a seeded pick from that symbol's rules, recursively, with modifiers. `--lint` reports undefined symbols, unreachable rules and loops before you ship the grammar. The bundled `examples/tale.json` is a small story grammar.

**Use it for:** item and place descriptions, bark lines, flavour text, tweets.

```
python skills/procwright/scripts/pcg.py grammar skills/procwright/examples/tale.json --seed 1 -n 4
```

![grammar](images/grammar.svg)

The image is eight lines from `tale.json`, seed 1.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
