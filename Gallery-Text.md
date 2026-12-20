Text and tables: names, languages, verse, dialogue, quests, sagas, cards, loot and cocktails. One part of the [Gallery](Gallery); the others are in the sidebar.

## [Tracery grammars](Generator-grammar)

Expands a Tracery-style JSON grammar: `#symbol#` is replaced by a seeded pick from that symbol's rules, recursively, with modifiers.

![grammar](images/grammar.svg)

```sh
python skills/procwright/scripts/pcg.py grammar skills/procwright/examples/tale.json --seed 1 -n 8
# picture: python tools/wiki_gallery.py images --only grammar
```

## [Markov names](Generator-markov)

Trains a character-level Markov chain of order `--order` on a list of words and samples new ones, rejecting any that repeat a training word.

![markov](images/markov.svg)

```sh
python skills/procwright/scripts/pcg.py markov skills/procwright/examples/names.txt --seed 1 -n 16
# picture: python tools/wiki_gallery.py images --only markov
```

## [Metered, rhyming verse](Generator-verse)

Fills line templates from a stress-marked lexicon so each line matches a meter (iambic, trochaic, anapestic) and line ends share rhyme keys per the scheme.

![verse](images/verse.svg)

```sh
python skills/procwright/scripts/pcg.py verse --seed 1 --form limerick
python skills/procwright/scripts/pcg.py verse --seed 1 --form haiku
# picture: python tools/wiki_gallery.py images --only verse
```

## [Constructed languages](Generator-conlang)

Builds a language per seed: phoneme inventory, syllable structure such as (C)(L)V(C), phonotactic bans and a spelling, then a lexicon, compound place names and person names that all obey it.

![conlang](images/conlang.svg)

```sh
python skills/procwright/scripts/pcg.py conlang --seed 1
# picture: python tools/wiki_gallery.py images --only conlang
```

## [World history chronicles](Generator-history)

Runs factions on a region graph for N years: settle, war, conquest, alliance, betrayal, split and fall, written as a dated chronicle.

![history](images/history.svg)

```sh
python skills/procwright/scripts/pcg.py history --seed 1
# picture: python tools/wiki_gallery.py images --only history
```

## [Sagas: history, language and quests](Generator-saga)

Runs `history`, `conlang` and `quest` together: the seed's language names every region, faction and ruler, and the chronicle's open threads (a fall, a betrayal, a war without peace) become quest hooks whose places, NPCs and items come only from the history's own names.

![saga](images/saga.svg)

```sh
python skills/procwright/scripts/pcg.py saga --seed 1
# picture: python tools/wiki_gallery.py images --only saga
```

## [NPC dialogue graphs](Generator-dialogue)

Builds an NPC conversation from a hub and a topic grammar per role (guard, hermit, innkeeper, smuggler), with flags set and tested by choices.

![dialogue](images/dialogue.svg)

```sh
python skills/procwright/scripts/pcg.py dialogue --seed 1
# picture: python tools/wiki_gallery.py images --only dialogue
```

## [Quest trees](Generator-quest)

Expands a quest from an NPC motivation (wealth, knowledge, protection and so on) with Doran and Parberry's action grammar: nonterminals like `<get>` and `<learn>` expand recursively to atomic actions such as goto, steal, read and give, bounded by `--depth`.

![quest](images/quest.svg)

```sh
python skills/procwright/scripts/pcg.py quest --seed 1
# picture: python tools/wiki_gallery.py images --only quest
```

## [Item affixes (prefix and suffix rolls)](Generator-affix)

Rolls a rarity, a base item and then prefixes and suffixes from a JSON table, Diablo/Path of Exile style.

![affix](images/affix.svg)

```sh
python skills/procwright/scripts/pcg.py affix skills/procwright/examples/affixes.json --seed 3 -n 12
# picture: python tools/wiki_gallery.py images --only affix
```

## [Loot tables: roll, shuffle bag, pseudo-random distribution](Generator-loot)

Draws from a JSON table of `{item: integer weight}`.

![loot](images/loot.svg)

```sh
python skills/procwright/scripts/pcg.py loot skills/procwright/examples/loot.json --seed 1 -n 200 --mode roll --stats
python skills/procwright/scripts/pcg.py loot skills/procwright/examples/loot.json --seed 1 -n 200 --mode bag --stats
# picture: python tools/wiki_gallery.py images --only loot
```

## [Tetris piece randomizers](Generator-pieces)

The falling-block randomizers games actually shipped: pure random, NES (one reroll on a repeat), 7-bag, 14-bag and the TGM history randomizers (tgm1, tgm2, tgm3).

![pieces](images/pieces.svg)

```sh
python skills/procwright/scripts/pcg.py pieces --seed 1 -n 42 --mode random
python skills/procwright/scripts/pcg.py pieces --seed 1 -n 42 --mode nes
python skills/procwright/scripts/pcg.py pieces --seed 1 -n 42 --mode bag7
python skills/procwright/scripts/pcg.py pieces --seed 1 -n 42 --mode tgm3
# picture: python tools/wiki_gallery.py images --only pieces
```

## [Card decks with a mana curve](Generator-cards)

Builds a pool of collectible cards (cost, rarity, minion stats or spell effects priced by a stat budget) and then a 30-card deck for an archetype, fitted to a target mana curve.

![cards](images/cards.svg)

```sh
python skills/procwright/scripts/pcg.py cards --seed 1
# picture: python tools/wiki_gallery.py images --only cards
```

## [Cocktail recipes from family templates](Generator-cocktail)

Fills a drink family (sour, stirred, highball and others) with ingredients by role, in the classic ratios, then scores harmony, volume, ABV, sugar and acid and lists rule breaks.

![cocktail](images/cocktail.svg)

```sh
python skills/procwright/scripts/pcg.py cocktail --seed 1
# picture: python tools/wiki_gallery.py images --only cocktail
```
