[Back to Commands](Commands)

# Text and tables

Names, languages, verse, dialogue, quests, sagas, cards, loot and cocktails. Each example is copied from a real run; see [Commands](Commands) for the versions used.

### grammar

Expands a Tracery-style JSON grammar from `--origin`.

```sh
python pcg.py grammar tale.json -n 3 --seed 1
```

```text
A tinker found an owl feather in the sunken library.
The miller found an owl feather in the pine hollow.
In the pine hollow, a tinker lost an iron key.
```

`--lint` lists symbols that are used but never defined, and rules no path reaches:

```sh
python pcg.py grammar tale.json --lint
```

```text
{"undefined": [], "unreachable": []}
```

### markov

Names from a word list, order `--order`, with every training word left out.

```sh
python pcg.py markov names.txt -n 8 --seed 1
```

```text
{"names": ["garic", "orund", "rowen", "quillowen", "peren", "faelowen", "faelen", "faelon"], "tries": 11, "note": "training words excluded"}
```

### loot

Draws from a JSON table of `{item: integer weight}`. Since 0.8.0. `--mode roll` draws each pick independently, `bag` deals a shuffled bag holding every item `weight` times and refills it when empty, and `prd` (pseudo-random distribution) takes exactly two entries, hit then miss: the hit chance starts low and rises after every miss, so the long-run rate matches the weights but droughts stay short. `--stats` prints counts and the longest run without each item, leaving out the draws.

```sh
python pcg.py loot loot.json -n 10 --seed 1 --mode bag
```

```text
{"n": 10, "counts": {"sword": 1, "potion": 6, "gold": 3}, "longest_drought": {"sword": 7, "potion": 2, "gold": 2}, "draws": ["potion", "potion", "gold", "potion", "potion", "gold", "potion", "sword", "gold", "potion"]}
```

with `loot.json` = `{"sword": 1, "potion": 6, "gold": 3}`. Over 1000 draws at seed 1, `roll` let the sword go 55 draws without dropping; `bag` capped it at 17. For a 1-in-5 crit (`{"crit": 1, "miss": 4}`, 10000 draws, seed 1), `prd` gave 2018 crits with a longest drought of 12, against 35 for `roll`:

```sh
python pcg.py loot crit.json -n 10000 --seed 1 --mode prd --stats
```

```text
{"n": 10000, "counts": {"crit": 2018, "miss": 7982}, "longest_drought": {"crit": 12, "miss": 4}}
```

### quest

Quest trees. Since 0.28.0. Doran and Parberry's 2011 grammar, built from about 3,000 MMORPG quests: an NPC motivation (knowledge, comfort, reputation, serenity, protection, conquest, wealth, ability, equipment) picks one of its strategies, and the strategy's nonterminals (`<get>`, `<goto>`, `<learn>`, `<steal>`, `<spy>`, `<capture>`, `<kill>`, `<subquest>`) expand by rules until only atomic actions remain. `<subquest>` can nest a whole new motivation. Rule 0 of every nonterminal is all-atomic and is forced once `--depth` is reached, so every branch closes. Leaves get place, NPC, item and foe targets. `--json` prints the tree with stats.

```sh
python pcg.py quest --seed 4 --depth 2
```

```text
conquest: attack enemy
  <goto>
    explore Ashford gate
    goto the bandit camp
  damage the cultists
```

`--range N` checks seeds 1..N: `non_atomic` must be 0 and every quest completable (walked in order, every give or exchange needs an item already held and every report a fact already learned).

```sh
python pcg.py quest --range 200
```

```json
{"seeds": 200, "distinct": 196, "non_atomic": 0, "completable": 200, "within_bound": 200, "actions_p50": 5, "actions_max": 28, "nesting_p50": 3, "subquests_p50": 0, "motivations": {"ability": 22, "comfort": 26, "conquest": 22, "equipment": 17, "knowledge": 23, "protection": 18, "reputation": 20, "serenity": 22, "wealth": 30}}
```

### affix

Diablo-style items from a JSON spec. Since 0.25.0. Each item draws a rarity by weight, a base by weight and an affix count from the rarity's `affixes: [lo, hi]`, then draws affixes by weight without replacement. An affix is eligible only while its exclusion `group` is untaken (no two cold-damage prefixes), its kind has a free slot (`max_prefix`, `max_suffix`, default 3 each), the item's rarity reaches its `min_rarity` (rarities rank in the order listed) and its `cost` fits what is left of the rarity's value `budget`. The stat value is uniform in `[min, max]`. Item k is seeded by (seed, k), so it stays the same whatever `-n` is. The name is the first prefix, the base and the first suffix. `--stats` prints only the expressive range: rarity mix, affix-count spread, budget use p50, distinct names and rolls, and two rule checks, `group_clashes` and `over_budget`, which must be 0.

```sh
python pcg.py affix affixes.json -n 1000 --seed 5 --stats
```

```text
{"n": 1000, "rarity": {"magic": 296, "common": 590, "rare": 90, "legendary": 24}, "affix_count": {"0": 303, "1": 433, "2": 150, "3": 52, "4": 38, "5": 13, "6": 11}, "budget_use_p50": 0.393, "short_of_count": 0, "distinct_names": 117, "distinct_rolls": 525, "group_clashes": 0, "over_budget": 0}
```

with `affixes.json` from `skills/procwright/examples/` (4 rarities, 4 bases, 12 affixes in 9 groups). Among the first 40 items at seed 5 is a rare "Frozen Bow of the Leech" with cold damage 7, life on hit 8, attack speed 8% and dexterity 4, spending 21 of its 28 budget. `short_of_count` counts items that got fewer affixes than drawn because no eligible affix fitted; if it is high, raise the budgets or add cheap affixes.

### dialogue

A branching NPC conversation as a graph with flag conditions. Since 0.41.0. Each seed picks a role (`--role` innkeeper, guard, smuggler or hermit), a name, a place, a rumour and a ware, then `--topics` topics (1-7) from name, rumor, trade, persuade, quest, secret and threaten, pulling in prerequisites: quest needs rumor, secret needs rumor and persuade. The graph runs greet, then a hub, then one branch per topic. Each choice can carry `if` conditions (`"flag"` or `"!flag"`), `set` flags, and either a `goto` node or an `end` outcome. Every way back to the hub sets `done_<topic>`, so the hub loop shrinks and each conversation ends.

```sh
python pcg.py dialogue --seed 2 --topics 3
```

```text
Hollis (innkeeper), topics: rumor, persuade, quest
[greet] Hollis: "Another traveller at the Broken Oar. Speak."
  1. "Good day to you." -> hub
  2. "I'm in a hurry." -> hub set curt
  3. "Out of my way." -> hub set angered
  4. "[Leave]" -> END:left
[hub] Hollis: "Anything else?"
  1. "Heard any news?" -> rumor_1 if !done_rumor
  2. "I could use a friend here." -> persuade_1 if !angered !done_persuade
  3. "Tell me more about lights in the old mill." -> quest_1 if knows_rumor !done_quest
  4. "Farewell." -> END:farewell
[rumor_1] Hollis: "Word is, lights in the old mill."
  1. "Go on." -> rumor_2
  2. "Spare me the gossip." -> hub set done_rumor
[rumor_2] Hollis: "Mind you keep that to yourself."
  1. "Go on." -> rumor_3
  2. "Spare me the gossip." -> hub set done_rumor
[rumor_3] Hollis: "And that's not the half of it."
  1. "Interesting." -> hub set knows_rumor done_rumor
  2. "Spare me the gossip." -> hub set done_rumor
[persuade_1] Hollis: "Friends are earned, stranger."
  1. "Then let me earn it." -> hub set trusted done_persuade
  2. "You'd be wise to help me." -> END:hostile set angered
  3. "Fair enough." -> hub set done_persuade
[quest_1] Hollis: "If you mean lights in the old mill, someone ought to look into it. I'd pay."
  1. "I'll do it." -> END:quest set quest_accepted
  2. "How much?" -> quest_2
  3. "Not my problem." -> hub set done_quest
[quest_2] Hollis: "More than you'd think. Well?"
  1. "Deal." -> END:quest set quest_accepted
  2. "Still no." -> hub set done_quest
```

`--stats` checks the graph by walking every reachable (node, flags) state from the start, not just the node graph, so it catches a choice gated on a flag that can only be set after it. A rule break is a goto to a missing node, a test of a flag nothing sets, an unreachable node, a choice never enabled, a flag never set on a reachable path, a state with no enabled choice, or a loop in the state graph (a path that could go on forever). It also reports the number of distinct paths, the endings reachable and the longest path. The exit code is 1 on any rule break.

```sh
python pcg.py dialogue --seed 2 --topics 3 --stats
```

```json
{"rule_breaks": [], "nodes": 8, "choices": 22, "flags": 8, "states": 72, "paths": 118, "endings": ["farewell", "hostile", "left", "quest"], "longest": 11}
```

`--check my.json` runs the same checks on a graph you wrote: `{"start": "a", "nodes": {"a": {"text": "...", "choices": [{"text": "...", "if": ["met"], "set": ["k"], "goto": "b"}, {"text": "Bye", "end": "farewell"}]}}}`. `--range N` runs the checks over seeds 1..N and reports path counts and how many seeds can reach each ending.

```sh
python pcg.py dialogue --range 30
```

```json
{"seeds": 30, "rule_breaks": 0, "distinct": 30, "paths": {"min": 106, "p50": 373, "max": 1438}, "longest_p50": 11, "ending_seeds": {"farewell": 30, "fight": 15, "hostile": 27, "left": 30, "quest": 13}}
```

### saga

History, language and quests from one seed. Since 0.45.0. `saga` runs `history`, `conlang` and `quest` together: the seed's language names every region, faction and ruler, and the chronicle's open threads (a fall, a betrayal, a war with no peace, a conquest of a living loser) become quest hooks. Each hook's quest draws its places, NPCs, items and foes only from the history's own names. `--hooks` caps the hooks, `--depth` bounds each quest, `--json` prints everything.

```sh
python pcg.py saga --seed 1
```

```text
Language: pattern (C)(L)V(C), vowels a i u á ii
Itliiká, ruled by Iinshrashushit
Tanu, ruled by Mañii
Ñundu, ruled by Kishka
Iimishlat, ruled by Nutishit
Shiiliinluk, ruled by Ñakriishunshit
Fayara, ruled by Frasiimfu
Udutki, ruled by Diiyusashit
Iñii, ruled by Yiñi
Yushta, ruled by Dushláshit
Dukaru, ruled by Yukáshit
Nami, ruled by Shádán
Year 0: Itliiká rose in Diiniifláshlasim.
Year 0: Tanu rose in Shitatitusrá.
...
```

`--stats` replays the history, parses every name in the language and spells it back, matches each hook to its event, checks every quest target comes from the history and every quest is completable. `--range 30`: 0 rule breaks, 30 distinct, hooks p50 2.

Since 0.46.0 `--dialogue` gives each quest giver's ruler a conversation in the `dialogue` format: the hub has one topic per hook, the ruler tells the event, then offers the quest; accepting ends with `quest:<n>`. The checks run `dialogue` checks on every graph and make sure each hook is offered once, by its own giver, with the accept ending reachable. `--stats` and `--range` include them. Names that start with a glottal mark now capitalise the next letter (`'Adu`).

```sh
python pcg.py saga --seed 1 --dialogue
```

```text
Mañii (ruler), topics: h0, h1
[greet] Mañii: "Mañii of Tanu receives you."
  1. "I come to serve." -> hub
  2. "[Leave]" -> END:left
[h0_1] Mañii: "In the year 195, Dukaru broke faith with Tanu."
  1. "What would you have me do?" -> h0_2 set heard_h0
  2. "[Back]" -> hub set done_h0
[h0_2] Mañii: "Check on npc. Begin with this: goto Shitatfláshlasim."
  1. "I'll do it." -> END:quest:0 set accepted_h0
  2. "Not now." -> hub set done_h0
...
```

### verse

Poems in meter and rhyme. Since 0.44.0. A built-in lexicon of about 230 words gives each word its stress per syllable (`1`, `0`, or `x` for a content one-syllable word that may take either), a rhyme key from the last stressed vowel on (`ight`, `ore`) and its parts of speech; 16 part-of-speech templates make the lines (determiner, adjective, noun, verb ...). Each line first picks an end word that fits the end of the meter and the rhyme, then fills the rest so every syllable lands on the right beat. Forms: `couplet` (AABB, iambic tetrameter), `quatrain` (ABAB, iambic pentameter), `trochaic` (AABB, trochaic tetrameter), `limerick` (AABBA), `sonnet` (ABAB CDCD EFEF GG, pentameter) and `haiku` (5-7-5 syllables, unrhymed). `--scheme AABBA --meter 01010101` makes your own form, `--lexicon words.json` (a JSON list of `"word stress rhyme pos"` strings) uses your own words, `--json` prints lines with their template and stress.

```sh
python pcg.py verse --form limerick --seed 1
```

```text
Each forest streams over his pyre,
The thunder beholds no desire,
No lost bay waits still,
Lone bark hides our chill,
No raven returns in the spire.
```

The lines scan and rhyme but do not mean much; add theme tags to your lexicon, or use the poem as a skeleton to rewrite and check again. `--stats` re-scans the printed text alone: every word known, every line a template, stress on the meter, the same rhyme within a letter, different rhymes across letters and no end word used twice. `--range N` runs those checks over seeds 1..N.

```sh
python pcg.py verse --range 30 --form sonnet
```

```json
{"form": "sonnet", "poems": 30, "fails": 0, "rule_breaks": 0, "distinct": 30, "rhyme_families": 28, "templates": 6, "distinct_end_words": 90, "vocab_used": 192, "attempts_max": 9}
```

### conlang

A constructed language per seed, with words and names that follow its rules. Since 0.37.0. Each seed picks a phoneme inventory (stops, fricatives, nasals, liquids and glides, vowels a i u plus up to four more), a syllable pattern such as `(C)(L)V(N)` (onset required or optional, obstruent plus l/r clusters or not, no coda, a nasal coda or a small coda set), banned consonant pairs at syllable joins, sometimes no two vowels in a row, and a spelling of one grapheme per phoneme (`sh`, `kh`, `ng` or `ñ` and so on). It then makes a glossed lexicon (`--words`, default 40: water, river, stone ...), place names compounded from two lexicon roots (`--places`) and person names with an optional family suffix (`--people`). `--json` prints the language, the phoneme lists and the spellings; `--out` writes to a file.

```sh
python pcg.py conlang --seed 1 --words 12 --places 4 --people 5
```

```text
language 1  syllable (C)(L)V(C)  words of 2-3 syllables
consonants: t k d f s ʃ<sh> m n ŋ<ñ> l r j<y>
vowels: a i u aː<á> iː<ii>
banned: ts, ʃn, nk, mʃ, VV
lexicon: dimku 'water', fláshlasim 'river', iifá 'stone', friiki 'hill', áfrukñá 'mountain', ulá 'sea', mákim 'sun', ñiiluk 'moon', ñañiisiik 'fire', flakyik 'tree', ámudii 'forest', yiitkliikyá 'town'
places: Mákimfriiki 'sun-hill', Iifáyiitkliikyá 'stone-town', Mákimfláshlasim 'sun-river', Ñiilukfláshlasim 'moon-river'
people: Lákyitushám, Iiyukám, Akinsit, Tishmushám, Kiniisiish
```

`--stats` re-checks every word with an independent syllable parse (inventory, bans, no doubled consonants, the pattern, the syllable count) and its spelling. `--range N` also measures how distinct the languages are: for each ordered pair, `cross_pass` is the share of one language's words that the other's rules accept, and `jaccard` the inventory overlap.

```sh
python pcg.py conlang --range 30
```

```json
{"languages": 30, "rule_breaks": 0, "distinct": 30, "patterns": ["(C)(L)V(C)", "(C)(L)V(N)", "(C)V", "(C)V(C)", "(C)V(N)", "C(L)V", "C(L)V(C)", "C(L)V(N)", "CV", "CV(C)", "CV(N)"], "cross_pass_p50": 0.05, "cross_pass_p90": 0.225, "cross_pass_max": 1.0, "jaccard_p50": 0.423}
```

### history

Faction history on a region graph, as a dated chronicle. Since 0.36.0. `--regions` seeded points are joined to their 2 nearest neighbours, and `--factions` factions rise on random regions. Each year factions settle free neighbouring regions, bordering factions declare war, ally or betray an alliance, wars end in peace or roll a battle weighted by power, land and allies (the winner takes a border region), a faction with no land falls, and a faction of 4 or more regions may split, the rebels taking a region and a neighbour and starting at war with their parent. Event kinds: `found settle war peace alliance betrayal conquest fall split secede`. `--json` prints the map, the factions (founded, fell, parent) and the chronicle; `--out` writes to a file.

```sh
python pcg.py history --seed 1
```

```text
Year 0: Athquelfal rose in region 11.
Year 0: Elwenor rose in region 8.
Year 0: Ondgor rose in region 12.
Year 0: Gorzanmar rose in region 14.
Year 2: Ondgor settled region 2.
Year 4: Ondgor settled region 13.
Year 5: Gorzanmar settled region 4.
Year 5: Ondgor and Gorzanmar swore an alliance.
...
Year 47: region 3 left Gorzanmar for Normar.
Year 49: Normar took region 6 from Gorzanmar.
Year 52: Harlorgor declared war on Normar.
Year 52: Harlorgor took region 14 from Normar.
Year 53: Harlorgor took region 6 from Normar.
```

`--stats` and `--range N` replay the chronicle on their own and count rule breaks: a year going back, an event naming a fallen or unknown faction, a claim on a region that is not adjacent, a conquest outside a war, peace without war, betrayal without an alliance, a fall while still holding land, or a replayed map or survivor list that differs from the final state.

```sh
python pcg.py history --range 50
```

```json
{"seeds": 50, "rule_breaks": 0, "distinct": 50, "survivors": {"min": 1, "p50": 4, "max": 7}, "factions_ever": {"min": 7, "p50": 14, "max": 21}, "events": {"min": 66, "p50": 145, "max": 204}, "kinds": {"alliance": 595, "betrayal": 354, "conquest": 2260, "fall": 481, "found": 200, "peace": 737, "secede": 474, "settle": 600, "split": 491, "war": 797}}
```
