# Card decks with a mana curve

`cards`: builds a pool of collectible cards (cost, rarity, minion stats or spell effects priced by a stat budget) and then a 30-card deck for an archetype, fitted to a target mana curve. It simulates draws to report on-curve play rates per turn, and lists rule breaks (over-budget cards, too many copies). `--check deck.json` checks a deck you wrote; `--range N` gives expressive range.

**Use it for:** deckbuilders, card-battle prototypes, booster contents.

```
python skills/procwright/scripts/pcg.py cards --seed 1
```

![cards](images/cards.svg)

The image is the seed 1 deck list and its stats line: curve, mean cost, minion share and on-curve rates.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
