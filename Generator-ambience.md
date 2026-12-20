# Weather and night ambience loops (ambience.py)

`skills/procwright/scripts/ambience.py` (since 0.105.0) makes seeded background loops that repeat without a click or a level jump: rain, wind, thunder, crickets, and the mixes storm (rain + wind + thunder) and night (crickets + soft wind). Everything is synthesized from noise and sines, with no samples.

**Use it for:** a game's weather or day-night background bed, an ambient layer under music, or a placeholder until recorded ambience arrives. Same preset and seed, same loop on every machine.

```
python skills/procwright/scripts/ambience.py gen --preset storm --seed 1 --seconds 8 --mp4 storm.mp4
python skills/procwright/scripts/ambience.py gen --preset rain --seed 4 --seconds 20 --wav rain.wav
python skills/procwright/scripts/ambience.py range --preset night --seeds 30   # seam check over seeds
```

## How the loop stays seamless

- Slow changes (wind gusts, the whistle band's sweep, rain sway) are sums of sines with a whole number of cycles per loop, so they end where they began.
- Noise beds are rendered half a second longer than the loop, and that overlap is cross-faded (equal power) into the head, so the last sample runs straight on into the first.
- Drops, thunder strikes and cricket chirps are placed inside the loop and added with a wrapped index: a thunder tail that runs past the end sounds at the start.

Every run checks itself and prints OK or FAIL. The step from the last sample to the first must be no bigger than the 99.9th percentile of all steps. The bed's level jump across the seam (0.25 s each side) must be no worse than the worst jump at 15 cuts inside the loop, plus 1 dB. `range` reports 0 failures over 30 seeds for every preset.

## The layers

| Layer | Recipe |
|---|---|
| rain | high-passed white noise bed, plus 18-40 drops a second: a decaying 1.8-6 kHz sine with a noise tick |
| wind | brown noise (one-pole at 80 Hz) plus a swept low-pass band at 250-900 Hz, gain from three gust sines |
| thunder | one or two strikes: a high-passed crack (50 ms), then low-passed rumble decaying over 2-4 s with 2-4 rolls |
| crickets | 2-4 crickets at 3.8-5.2 kHz, each chirp 2-4 sine pulses at 22-36 a second, a whole number of chirps per loop |

## The video

`--mp4` draws the whole loop's waveform with a playhead; the played part is tinted. A strip on top is cut into segments named by what sounds (`gust`, `thunder`, `gust+thunder`, `c1` for the first cricket; rain is named only when it sounds alone). The segment under the playhead lights and its name shows large in the corner.

![ambience](images/ambience.png)

## Listen

Players for rain, wind, thunder, crickets, storm and night (seed 1, 8 s) are rendered (files in this wiki's audio/ folder, `ambience-<preset>-seed1.mp4`) and wait for their inline upload.

See also [Retro sound effects](Generator-sfx), [Gallery: Sound effects](Gallery-Audio-Sfx), [Recipes: Sound effects](Recipes-Audio-Sfx).
