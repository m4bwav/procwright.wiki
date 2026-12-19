# Quest trees

`quest`: expands a quest from an NPC motivation (wealth, knowledge, protection and so on) with Doran and Parberry's action grammar: nonterminals like `<get>` and `<learn>` expand recursively to atomic actions such as goto, steal, read and give, bounded by `--depth`. `--range N` reports depth and action variety over seeds.

**Use it for:** side quests, fetch chains, radiant quests.

```
python skills/procwright/scripts/pcg.py quest --seed 1 --motivation knowledge
```

![quest](images/quest.svg)

The image is the seed 1 quest tree.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
