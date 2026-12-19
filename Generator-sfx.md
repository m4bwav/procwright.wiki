# Retro sound effects (sfx)

`sfx`: one seeded sfxr-style sound effect per run. Each preset (coin, jump, laser, explosion, powerup, hit, blip) is a set of parameter ranges for one oscillator (square, saw, sine or noise), an exponential pitch slide or an arpeggio, vibrato, a punchy attack-and-decay envelope and a one-pole low-pass. The seed draws one point inside those ranges, so every seed is a new take on the same kind of sound; `--mutate 0..1` widens every range around its middle for stranger variants. The synthesis is ported from sfxwright's retro synth, rewritten stdlib-only on procwright's SplitMix64 RNG.

**Use it for:** pickup, jump, shot, hit and menu sounds in a game jam or prototype, a different coin sound per enemy type, placeholder audio that is the same on every machine.

```
python skills/procwright/scripts/pcg.py sfx --preset laser --seed 1
python skills/procwright/scripts/pcg.py sfx --preset coin --seed 1 --wav coin.wav
python skills/procwright/scripts/pcg.py sfx --preset laser --range 200 --mutate 0.5
```

![sfx](images/sfx.svg)

The image lists seed 1 of every preset: wave, length, start and end pitch, and the pitch over time (darker glyph = higher).

## Listen

- [▶ coin, seed 1 (MP3)](audio/sfx-coin-seed1.mp3)
- [▶ jump, seed 1 (MP3)](audio/sfx-jump-seed1.mp3)
- [▶ laser, seed 1 (MP3)](audio/sfx-laser-seed1.mp3)
- [▶ explosion, seed 1 (MP3)](audio/sfx-explosion-seed1.mp3)
- [▶ powerup, seed 1 (MP3)](audio/sfx-powerup-seed1.mp3)
- [▶ hit, seed 1 (MP3)](audio/sfx-hit-seed1.mp3)
- [▶ blip, seed 1 (MP3)](audio/sfx-blip-seed1.mp3)
- [▶ laser, seed 7, `--mutate 0.8` (MP3)](audio/sfx-laser-mutate-seed7.mp3)

Each is `pcg.py sfx --preset <name> --seed <n> --wav out.wav`. GitHub wikis strip in-page audio players, so each link opens the MP3 in your browser's own player.

## Checks

The JSON carries the drawn `params` and `stats` (seconds, start and end pitch, sweep in octaves, noise share, arpeggio steps). `--range N` gives min/median/max of length, sweep and start pitch over seeds 1..N, the wave mix and how many parameter sets are distinct. `--range 200` (0.73.0): 200 distinct sounds for every preset; median length coin 0.27 s, jump 0.21, laser 0.21, explosion 0.53, powerup 0.44, hit 0.13, blip 0.07; median sweep jump +1.15 octaves, powerup +1.58, laser -2.40, hit -2.96, explosion -3.50. The tests pin that laser, hit and explosion fall, coin, jump and powerup rise, and that `--mutate` widens the spread.

Same seed, same version, same output and the same WAV bytes on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes). Related: [Drum rhythms and a melody](Generator-rhythm), [Melody over chords, and whole songs](Generator-melody). For layered, physical or longer sound design (footsteps, rain, engines), use the sfxwright plugin.
