# Apple II speaker sounds (sfx --chip APPLE2)

`sfx --chip APPLE2`: the sixth entry of procwright's chip-era catalog (since 0.88.0). The Apple II has no sound chip. Reading $C030 flips the speaker cone between two positions, so the 6502 (1020484 Hz) makes every edge itself in a counted delay loop and does nothing else while a sound plays. There is no volume, no timer and only one sound at a time. procwright writes one driver segment per 1/60 s of CPU time and checks every loop count against those limits (`breaks` must be 0).

**Use it for:** Apple II homebrew in 6502 assembly, 1-bit "beeper" style sounds for any retro jam game, or loop counts a real routine could replay (`frames`: `nh`/`nl` half-period counts, `n` noise step, `n1`/`n2` duet counters).

```
python skills/procwright/scripts/pcg.py sfx --chip APPLE2 --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip APPLE2 --preset explosion --seed 1 --wav boom.wav
python skills/procwright/scripts/pcg.py sfx --chip APPLE2 --preset coin --range 100   # breaks, distinct, tuning
```

Mapping: each half of a tone lasts 13 + 5 n cycles (n a 16-bit count), so pitch is the two counts together and volume is the share of the high half: a sound fades by narrowing its pulse to as little as 3 %. Saw becomes a thin 20 % pulse and sine a plain square. Noise is a software 16-bit LFSR whose step delay follows the pitch, skipping flips as it fades. The jingle is a duet routine: two 8-bit counters in one 32-cycle loop, the speaker flipping when either runs out (the XOR of two squares), so its notes are tuned only to within about a third of a semitone. Simplified: the cone is a one-pole 7 kHz low-pass, cycle counts ignore page crossings, and there is no speaker-DAC sample playback. Details and sources: kb/chip-era.md.

## Listen

**▶ jump, seed 1**

https://github.com/user-attachments/assets/1988f13a-7dc6-4cf2-ae93-1eff7057c4c8

**▶ coin, seed 1**

https://github.com/user-attachments/assets/3689bba1-59a5-4385-b335-8c2263d8a389

**▶ laser, seed 1**

https://github.com/user-attachments/assets/aee971dc-2ce2-4a5f-920c-b93f27e0d9d2

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/12374b18-e0fa-4d6d-be7c-0e536bcfb327

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/ce075fba-6454-4caf-8cfb-84f5acef6d28

**▶ hit, seed 1**

https://github.com/user-attachments/assets/e4d95fd4-65bc-44e7-927a-43c5c491c2f7

**▶ blip, seed 1**

https://github.com/user-attachments/assets/e921ebad-e0e1-45c4-9dec-820382fb1583

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/f7334767-b93f-43ff-9907-4b245a3443ad

See also [Commodore 64 SID chip sounds](Generator-chip-SID), [Genesis chip sounds](Generator-chip-GEN), [NES chip sounds](Generator-chip-NES), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
