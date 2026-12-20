# Genesis chip sounds (sfx --chip GEN)

`sfx --chip GEN`: the fourth entry of procwright's chip-era catalog (since 0.85.0). The Sega Genesis / Mega Drive has two sound chips: the Yamaha YM2612 (6 FM channels of 4 operators each, 8 algorithms, feedback on operator 1, pitch as an 11-bit F-number and a 3-bit block) and the SN76489-style PSG inside the video chip (3 square tones with 10-bit dividers, 4-bit attenuation in 2 dB steps, and a noise channel on Sega's 16-bit LFSR). procwright writes one driver row per 60 Hz frame for both chips and seeded FM patches (algorithm, feedback, and MUL, DT, TL, AR, D1R, SL, D2R and RR per operator), checks every value against the chips' limits (`breaks` must be 0), then renders through an FM model with a 9-bit channel DAC, the PSG, and the Model 1 board's low-pass.

**Use it for:** Mega Drive homebrew and 16-bit-style jam games, FM patch data a Genesis driver could load (`patches`, `frames`), or sounds with that metallic FM bite.

```
python skills/procwright/scripts/pcg.py sfx --chip GEN --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip GEN --preset laser --seed 1 --wav laser.wav
python skills/procwright/scripts/pcg.py sfx --chip GEN --preset coin --range 100   # breaks, distinct, channels, tuning
```

Mapping: square sounds play on a PSG tone (a true square), saw on a one-operator FM voice pushed into a saw by feedback, sine on a seeded two-operator bell or e-piano, noise on the PSG noise channel clocked by tone 3 so sweeps keep their pitch motion (periodic noise for `hit`). The jingle uses both chips: an FM lead (seeded brass, e-piano or bell), an FM bass, a PSG harmony a third below and a PSG noise hat. Simplified: an approximate envelope rate table, DT as a fixed few cents, no LFO or SSG-EG. Limits, recipes and sources (Sega's technical overview, Plutiedev, SMS Power): `skills/procwright/kb/chip-era.md`. Next chips in the series: C64 SID, Apple II, PC speaker, AdLib, Sound Blaster, Amiga.

## Listen

**▶ jump, seed 1**

https://github.com/user-attachments/assets/2a8dc3e5-ac0d-4aaa-902b-23e7f430b5df

**▶ coin, seed 1**

https://github.com/user-attachments/assets/1ba3eaf1-3149-4843-918c-00b61898d2d3

**▶ laser, seed 1**

https://github.com/user-attachments/assets/a43a5a32-606a-4174-8432-80c5f4cc528f

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/1b496c7d-257a-4f31-aa50-1d83e186b3d3

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/693e6965-15b1-40d7-8bb6-104aa8a24649

**▶ hit, seed 1**

https://github.com/user-attachments/assets/eb56f1d7-3cb5-4064-a2a4-f6da13274162

**▶ blip, seed 1**

https://github.com/user-attachments/assets/5b062dd2-554e-4313-ba3d-56551eb4cf09

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/7b0d5e0d-e6ae-413b-9ef8-d37cfbf6c006

See also [SNES chip sounds](Generator-chip-SNES), [Game Boy chip sounds](Generator-chip-GB), [NES chip sounds](Generator-chip-NES), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
