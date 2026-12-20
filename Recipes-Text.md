Text and tables: names, languages, verse, dialogue, quests, sagas, cards, loot and cocktails. One part of the [Recipes](Recipes); the others are in the sidebar.

## Sentences from a Tracery grammar

```
python skills/procwright/scripts/pcg.py grammar skills/procwright/examples/tale.json --seed 1 -n 4
```

See [Tracery grammars](Generator-grammar).

## Fantasy names trained on a word list

```
python skills/procwright/scripts/pcg.py markov skills/procwright/examples/names.txt --seed 1 -n 12
```

See [Markov names](Generator-markov).

## Poems in meter and rhyme

```
python skills/procwright/scripts/pcg.py verse --seed 1 --form limerick
```

See [Metered, rhyming verse](Generator-verse).

## A naming language per culture

```
python skills/procwright/scripts/pcg.py conlang --seed 1
```

See [Constructed languages](Generator-conlang).

## A dated chronicle of rising and falling factions

```
python skills/procwright/scripts/pcg.py history --seed 1 --years 60
```

See [World history chronicles](Generator-history).

## History, names and quests from one seed

```
python skills/procwright/scripts/pcg.py saga --seed 1 --hooks 3
```

See [Sagas: history, language and quests](Generator-saga).

## NPC conversations with no dead ends

```
python skills/procwright/scripts/pcg.py dialogue --seed 1 --role innkeeper
```

See [NPC dialogue graphs](Generator-dialogue).

## Quests built from a motivation

```
python skills/procwright/scripts/pcg.py quest --seed 1 --motivation knowledge
```

See [Quest trees](Generator-quest).

## Item affixes (prefix and suffix rolls)

```
python skills/procwright/scripts/pcg.py affix skills/procwright/examples/affixes.json --seed 3 -n 12
```

See [Item affixes (prefix and suffix rolls)](Generator-affix).

## Loot tables: roll, shuffle bag, pseudo-random distribution

```
python skills/procwright/scripts/pcg.py loot skills/procwright/examples/loot.json --seed 1 -n 200 --mode bag --stats
```

See [Loot tables: roll, shuffle bag, pseudo-random distribution](Generator-loot).

## Tetris piece randomizers

```
python skills/procwright/scripts/pcg.py pieces --seed 1 -n 42 --mode bag7
```

See [Tetris piece randomizers](Generator-pieces).

## Card decks with a mana curve

```
python skills/procwright/scripts/pcg.py cards --seed 1
```

See [Card decks with a mana curve](Generator-cards).

## Cocktail recipes from family templates

```
python skills/procwright/scripts/pcg.py cocktail --seed 1
```

See [Cocktail recipes from family templates](Generator-cocktail).
