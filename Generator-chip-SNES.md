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

Players for jump, coin, laser, explosion, powerup, hit, blip and jingle (seed 1) are rendered (`tools/wiki_gallery.py --only snes`, files in this wiki's audio/ folder) and wait for their inline upload.

See also [Game Boy chip sounds](Generator-chip-GB), [NES chip sounds](Generator-chip-NES), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
