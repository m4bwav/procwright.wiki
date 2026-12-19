# Sagas: history, language and quests

`saga`: runs `history`, `conlang` and `quest` together: the seed's language names every region, faction and ruler, and the chronicle's open threads (a fall, a betrayal, a war without peace) become quest hooks whose places, NPCs and items come only from the history's own names. `--dialogue` gives each quest giver a conversation that offers the hooks.

**Use it for:** a whole campaign's lore and quest list from one number.

```
python skills/procwright/scripts/pcg.py saga --seed 1 --hooks 3
```

![saga](images/saga.svg)

The image is the start of seed 1: rulers in the seed's language and the chronicle.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
