# Retro sound effects (sfx)

`sfx`: one seeded sfxr-style sound effect per run. Each preset (coin, jump, laser, explosion, powerup, hit, blip, and since 0.78.0 select, hurt, teleport from sfxwright) is a set of parameter ranges for one oscillator (square, saw, sine or noise), an exponential pitch slide or an arpeggio, vibrato, a punchy attack-and-decay envelope and a one-pole low-pass. The seed draws one point inside those ranges, so every seed is a new take on the same kind of sound; `--mutate 0..1` widens every range around its middle for stranger variants. The synthesis is ported from sfxwright's retro synth, rewritten stdlib-only on procwright's SplitMix64 RNG.

**Use it for:** pickup, jump, shot, hit and menu sounds in a game jam or prototype, a different coin sound per enemy type, placeholder audio that is the same on every machine.

```
python skills/procwright/scripts/pcg.py sfx --preset laser --seed 1
python skills/procwright/scripts/pcg.py sfx --preset coin --seed 1 --wav coin.wav
python skills/procwright/scripts/pcg.py sfx --preset laser --range 200 --mutate 0.5
```

![sfx](images/sfx.svg)

The image lists seed 1 of every preset: wave, length, start and end pitch, and the pitch over time (darker glyph = higher).

Real-chip versions of these presets, checked against the NES 2A03's limits: [NES chip sounds](Generator-chip-NES) (`--chip NES`).

## Listen

**▶ coin, seed 1**

https://github.com/user-attachments/assets/b7ac13b9-bbd5-46df-8c11-eeab47224e18

**▶ jump, seed 1**

https://github.com/user-attachments/assets/8af3ceac-4337-4832-a477-8f97a88e8d5b

**▶ laser, seed 1**

https://github.com/user-attachments/assets/db28f5e3-2933-4ac7-960f-8e60f6ec93a0

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/2d59d0ef-13ad-491a-a83f-ec3aed2a8c2c

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/700dead2-c51c-4414-b649-b6d68faeb8be

**▶ hit, seed 1**

https://github.com/user-attachments/assets/4a206ccc-ea57-449f-a54a-dd4c7ac64274

**▶ blip, seed 1**

https://github.com/user-attachments/assets/f1d93099-c074-4818-85ab-0d869ac22ca4

**▶ laser, seed 7, `--mutate 0.8`**

https://github.com/user-attachments/assets/2400bd1c-d593-4390-9c2b-cc40ddd46848


**▶ select, seed 1** (from sfxwright 0.19.0)

https://github.com/user-attachments/assets/e86e7f13-3095-4d65-bf76-666a1f8b87dd

**▶ hurt, seed 1**

https://github.com/user-attachments/assets/df9678f4-d414-4bfb-a710-e032371a171b

**▶ teleport, seed 1**

https://github.com/user-attachments/assets/687eefe0-0f03-4f68-8b49-e3853bd245ad

Each is `pcg.py sfx --preset <name> --seed <n> --mp4 out.mp4` (0.74.0, `avclip.py`): the whole waveform, the played part tinted blue, with a playhead at the current sample (x = t / duration x width).

## Checks

The JSON carries the drawn `params` and `stats` (seconds, start and end pitch, sweep in octaves, noise share, arpeggio steps). `--range N` gives min/median/max of length, sweep and start pitch over seeds 1..N, the wave mix and how many parameter sets are distinct. `--range 200` (0.73.0): 200 distinct sounds for every preset; median length coin 0.27 s, jump 0.21, laser 0.21, explosion 0.53, powerup 0.44, hit 0.13, blip 0.07; median sweep jump +1.15 octaves, powerup +1.58, laser -2.40, hit -2.96, explosion -3.50. The tests pin that laser, hit and explosion fall, coin, jump and powerup rise, select and teleport rise, hurt falls, and that `--mutate` widens the spread.

Same seed, same version, same output and the same WAV bytes on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes). Related: [Drum rhythms and a melody](Generator-rhythm), [Melody over chords, and whole songs](Generator-melody). For layered, physical or longer sound design (footsteps, rain, engines), use the sfxwright plugin.
