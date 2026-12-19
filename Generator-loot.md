# Loot tables: roll, shuffle bag, pseudo-random distribution

`loot`: draws from a JSON table of `{item: integer weight}`. `--mode roll` is independent weighted rolls, `--mode bag` deals a shuffled bag so every item turns up at its exact share and droughts are capped, `--mode prd` is Warcraft III style pseudo-random distribution for a two-entry hit/miss table (the chance grows after every miss). `--stats` prints counts and the longest drought per item.

**Use it for:** drop tables that feel fair, crit chances, anything where a long dry streak reads as a bug.

```
python skills/procwright/scripts/pcg.py loot skills/procwright/examples/loot.json --seed 1 -n 200 --mode bag --stats
```

![loot](images/loot.svg)

The image compares 200 drops from the same table: `roll` lets the crown go missing far longer than `bag`, with the same counts on average.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
