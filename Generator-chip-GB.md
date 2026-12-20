# Game Boy chip sounds (sfx --chip GB)

`sfx --chip GB`: the second entry of procwright's chip-era catalog (since 0.81.0). A seeded sound effect becomes the register writes a Game Boy sound driver would make, one row per frame, on the DMG APU's four channels: two pulse waves (duty 12.5, 25, 50 or 75 %, 4-bit volume, 11-bit frequency, f = 131072 / (2048 - x)), a wave channel that plays 32 4-bit samples from wave RAM with only four output levels (mute, 100, 50, 25 %) and no volume, and a noise LFSR whose clock is set by a divisor and a shift, with a short 7-bit mode. Every value is checked against those limits (`breaks` must be 0) and the one wave-RAM table each sound uses is checked too; then the sound is rendered through a model of the channels, the linear DAC sum and the output capacitor's high-pass.

**Use it for:** Game Boy homebrew and jam games that should sound like the handheld, register scripts a GB driver can play (`frames` plus `wave_ram`), hearing how saw and sine timbres survive on the wave channel where the NES had to fake them.

```
python skills/procwright/scripts/pcg.py sfx --chip GB --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip GB --preset laser --seed 1 --wav laser.wav
python skills/procwright/scripts/pcg.py sfx --chip GB --preset hit --range 100   # breaks, distinct, channels, tuning error
```

Differences from `--chip NES`: saw and sine sounds go to the wave channel (saw or sine table) instead of a thin pulse or the triangle; the wave channel fades in 4 coarse steps; hit uses the 7-bit noise; the jingle's bass plays on the wave channel with a seeded table (triangle, sine, organ or 25 % square) and the noise tick alternates 15- and 7-bit. Categories: jump, coin, laser, explosion, powerup, hit, blip (menu), select, hurt, teleport, jingle. Generic sounds only. Limits, recipes and sources (Pan Docs, gbdev wiki): `skills/procwright/kb/chip-era.md`. Next chips in the series: Genesis, C64 SID, Apple II, PC speaker, AdLib, Sound Blaster, Amiga.

## Listen

**▶ jump, seed 1**

https://github.com/user-attachments/assets/f9ec4cf9-6d88-4905-8d8f-713989ca1ded

**▶ coin, seed 1**

https://github.com/user-attachments/assets/4356fb0a-6366-49aa-9ef3-5d858b033937

**▶ laser, seed 1**

https://github.com/user-attachments/assets/ff30f4f4-4789-4ed3-af8c-be72b3b6ae24

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/78cf29d7-318f-46a2-aae9-c9ded841a7fb

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/fd69d8ef-6fbd-4968-8815-e2225d0460f0

**▶ hit, seed 1**

https://github.com/user-attachments/assets/8caeb039-4324-46a7-af32-eac1f1483f46

**▶ blip, seed 1**

https://github.com/user-attachments/assets/04b6da1a-2cf4-4588-a7ae-4f9d6eaff26d

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/164f1c36-3f69-4404-995f-c851967ff3f1

See also [NES chip sounds](Generator-chip-NES), [Retro sound effects](Generator-sfx), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
