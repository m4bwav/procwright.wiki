# Amiga Paula sounds (sfx --chip PAULA)

`sfx --chip PAULA`: the tenth and last entry of procwright's chip-era catalog (since 0.92.0). The Amiga's Paula chip plays four DMA channels of 8-bit signed samples. Each channel's rate is 3546895 / period (PAL), with the period no shorter than 124, its volume runs 0..64, and sample lengths count 16-bit words. Panning is fixed: channels 0 and 3 go left, 1 and 2 right. The output has no interpolation, then goes through a fixed RC low-pass and the switchable LED filter. procwright writes the samples and one row per 50 Hz frame (sample, period, volume, key per channel) and checks every value against those limits (`breaks` must be 0).

**Use it for:** Amiga-style or tracker-flavoured retro games, or for sample bytes and period tables a real Amiga driver could play. Every instrument is generated (single-cycle tables and seeded noise), with no ripped samples.

```
python skills/procwright/scripts/pcg.py sfx --chip PAULA --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip PAULA --preset laser --seed 1 --wav laser.wav
python skills/procwright/scripts/pcg.py sfx --chip PAULA --preset explosion --range 100   # breaks, distinct, tuning
```

Mapping: tonal presets loop a procedural single cycle (square with the preset's duty, saw, sine or seeded additive) on channel 0. Its length is the longest of 64..2 bytes that keeps the highest pitch at period >= 124. Noise presets play a seeded 8 KB noise one-shot with the period sliding. The jingle uses the four-channel tracker layout: lead, harmony a third below, bass, and kick plus noise hat. The LED filter is on for about a third of seeds. Simplified: the WAV is the mono sum, and the stats keep the pan. There is no attach modulation. Details and sources: kb/chip-era.md.

## Listen

**▶ jump, seed 1**

https://github.com/user-attachments/assets/3c2f6752-3fae-4d97-ab72-5a89aa6f7557

**▶ coin, seed 1**

https://github.com/user-attachments/assets/bdfc7f25-132d-4bc2-bd64-9198c4d357b0

**▶ laser, seed 1**

https://github.com/user-attachments/assets/90ddcc4d-1166-4415-883e-e3be5db06898

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/23bcb0ab-93d2-45dd-b4d5-59766636851d

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/bf7d21eb-5597-406e-8618-3f3c8dbbd0ec

**▶ hit, seed 1**

https://github.com/user-attachments/assets/16c5d645-628f-4ce6-b22d-72d3812de5cf

**▶ blip, seed 1**

https://github.com/user-attachments/assets/666be05c-c3c4-454d-8ec4-8ef2ab5189b6

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/d7173926-3176-44df-b8e1-33b6e684c92c

See also [Sound Blaster sounds](Generator-chip-SB), [SNES sounds](Generator-chip-SNES), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
