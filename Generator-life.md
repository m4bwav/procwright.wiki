# Cellular automata: Life, Generations, Larger than Life

`life`: Runs a Life-like rule string (`B3/S23`, `23/3`), a Generations rule (`B2/S/C3`), a Larger than Life range rule in Golly form (`R5,C0,M1,S34..58,B34..45,NM`, or names such as `bosco`, `majority`), hex `H` or von Neumann `V` neighbourhoods, from a random soup or a pattern file (`--grid`, Golly RLE read and `--rle` write). State hashing tells still life, oscillator, extinct or transient apart; `--range` re-counts every neighbour independently and reports `rule_breaks`.

**Use it for:** Cave and blob shapes from majority rules, animated backgrounds, puzzle seeds, testing a rule before you put it in a game.

```
python skills/procwright/scripts/pcg.py life --seed 2 --width 96 --height 64 --steps 60 --png life.png
```

![life](images/life.png)

The image is `life --seed 2 --width 96 --height 64 --steps 60`: B3/S23 after 60 steps from a random soup.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
