# Metered, rhyming verse

`verse`: fills line templates from a stress-marked lexicon so each line matches a meter (iambic, trochaic, anapestic) and line ends share rhyme keys per the scheme. Forms: couplet, quatrain, trochaic, limerick, sonnet, haiku (syllable counts); `--scheme` and `--meter` make your own. `--stats` re-scans every line for meter and rhyme.

**Use it for:** in-game songs, riddles, epitaphs, prophecies.

```
python skills/procwright/scripts/pcg.py verse --seed 1 --form limerick
```

![verse](images/verse.svg)

The image is a seed 1 limerick and a seed 1 haiku.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
