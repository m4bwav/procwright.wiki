# SNES chip sounds (sfx --chip SNES)

`sfx --chip SNES`: the third entry of procwright's chip-era catalog (since 0.84.0). The SNES has no oscillators: its S-DSP plays 8 voices of BRR-compressed samples out of 64 KB of audio RAM, each with a 14-bit pitch, an ADSR envelope and a signed 8-bit volume, plus one shared noise clock and a hardware echo with feedback and an 8-tap FIR filter. procwright builds every instrument procedurally (a single 32-sample cycle of square, saw, sine or a seeded additive wave) and encodes it to BRR itself, searching each 9-byte block's shift and filter, so no sample is ripped from anything. The driver rows (one per 60 Hz frame) are checked against the chip's limits (`breaks` must be 0): pitch range, BRR headers and nibbles, ADSR fields, one noise rate at a time, echo values with a FIR tap sum of at most 128, and the audio-RAM budget (samples plus 2 KB per 16 ms echo step). The sound is then rendered at the DSP's own 32 kHz.

**Use it for:** 16-bit-style homebrew and jam games, sounds with the console's echo tail, instrument data a SNES driver could load (`instruments` with their BRR blocks, `echo`, `frames`).

```
python skills/procwright/scripts/pcg.py sfx --chip SNES --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip SNES --preset laser --seed 1 --wav laser.wav
python skills/procwright/scripts/pcg.py sfx --chip SNES --preset coin --range 100   # breaks, distinct, voices, tuning, ARAM
```

Differences from `--chip NES` and `--chip GB`: timbre comes from samples, so square, saw and sine all keep their shape; laser, coin, powerup, teleport and explosion get a seeded echo (32-96 ms, flat, lowpass, soft or bright FIR); the jingle uses four voices (additive lead, a third-below harmony, sine bass, noise snare) with echo on the lead. Simplified: linear interpolation where the chip uses a 4-tap Gaussian, and a mono mix. Limits, recipes and sources (fullsnes, SNESdev wiki, the SNES Development Manual): `skills/procwright/kb/chip-era.md`. Next chips in the series: [Genesis](Generator-chip-GEN), C64 SID, Apple II, PC speaker, AdLib, Sound Blaster, Amiga.

## Listen

**▶ jump, seed 1**

https://github.com/user-attachments/assets/c101b92b-896c-49e2-b89a-824d25ba2d3c

**▶ coin, seed 1**

https://github.com/user-attachments/assets/464248ea-e826-42ae-8107-4bbc91ba7a1f

**▶ laser, seed 1**

https://github.com/user-attachments/assets/824dc3a9-2102-4b29-b635-34521f525107

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/bda14b31-cdf9-4ba7-9af4-32018de5c578

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/188995b0-d577-44b4-b501-364dce91b4a4

**▶ hit, seed 1**

https://github.com/user-attachments/assets/85317b47-4499-46cc-a9b5-459fdbac0532

**▶ blip, seed 1**

https://github.com/user-attachments/assets/fd2541a0-dbda-4279-9de2-1c17ffc66076

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/8baff355-3e59-49ff-b9a0-3b9a3ff0c04d

See also [Game Boy chip sounds](Generator-chip-GB), [NES chip sounds](Generator-chip-NES), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
