# NPC dialogue graphs

`dialogue`: builds an NPC conversation from a hub and a topic grammar per role (guard, hermit, innkeeper, smuggler), with flags set and tested by choices. A walk of the node-and-flags state graph checks that every node is reachable, every path ends and no choice tests a flag nothing sets. `--check` runs the same checks on your own dialogue JSON.

**Use it for:** branching NPC talk, shopkeepers, quest givers.

```
python skills/procwright/scripts/pcg.py dialogue --seed 1 --role innkeeper
```

![dialogue](images/dialogue.svg)

The image is the seed 1 hermit graph.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
