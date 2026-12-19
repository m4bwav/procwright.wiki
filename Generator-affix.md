# Item affixes (prefix and suffix rolls)

`affix`: rolls a rarity, a base item and then prefixes and suffixes from a JSON table, Diablo/Path of Exile style. Each rarity has an affix count range and a power budget; affixes carry a group (no two from one group), a cost, a value range and a minimum rarity, and the name is built from them (Sturdy Axe of the Fox). `--stats` reports budget use, group clashes and over-budget items, which should both be 0.

**Use it for:** weapon and armour drops, shop stock, crafting results.

```
python skills/procwright/scripts/pcg.py affix skills/procwright/examples/affixes.json --seed 3 -n 12
```

![affix](images/affix.svg)

The image lists twelve seed 3 items: rarity, generated name and each rolled stat.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
