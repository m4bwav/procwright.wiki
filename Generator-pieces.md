# Tetris piece randomizers

`pieces`: the falling-block randomizers games actually shipped: pure random, NES (one reroll on a repeat), 7-bag, 14-bag and the TGM history randomizers (tgm1, tgm2, tgm3). Every run reports the longest drought per piece, the longest run of one piece and S/Z floods; `--compare N` runs every mode over seeds 1..N.

**Use it for:** any random sequence players learn to read: tile drops, card draws, spawn order.

```
python skills/procwright/scripts/pcg.py pieces --seed 1 -n 42 --mode bag7
```

![pieces](images/pieces.svg)

The image shows the first 42 pieces of four modes with seed 1: random and NES leave droughts over 20 pieces, 7-bag and TGM3 keep them near 10.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
