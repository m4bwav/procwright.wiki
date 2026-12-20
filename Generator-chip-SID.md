# Commodore 64 SID chip sounds (sfx --chip SID)

`sfx --chip SID`: the fifth entry of procwright's chip-era catalog (since 0.86.0). The Commodore 64's MOS 6581/8580 SID has 3 voices, each with a 16-bit frequency register, a choice of triangle, sawtooth, pulse (12-bit width) or noise (a 23-bit LFSR), its own 4-bit ADSR envelope gated by the driver, ring modulation and hard sync off the previous voice, and one resonant multimode filter (11-bit cutoff, low, band or high pass) shared by any voices routed to it. procwright writes one driver row per 60 Hz frame and checks every value against those limits (`breaks` must be 0).

**Use it for:** C64 homebrew and 8-bit computer style jam games, SID register data a driver could replay (`frames`), or sounds with the SID's filter sweeps and sync growl.

```
python skills/procwright/scripts/pcg.py sfx --chip SID --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip SID --preset laser --seed 1 --wav laser.wav
python skills/procwright/scripts/pcg.py sfx --chip SID --preset coin --range 100   # breaks, distinct, channels, tuning
```

Mapping: square sounds play as pulse with the sound's duty as pulse width (a `teleport` sweeps it), saw stays sawtooth (a saw `laser` is hard-synced to a silent voice 3 for the sync sweep), sine becomes a triangle ring-modulated by voice 3 (metallic blips), noise runs through the low-pass with the cutoff sweeping shut. A SID voice has no per-frame volume, so each sound's volume curve becomes one ADSR. The jingle: a pulse lead with a slow pulse-width sweep, a filtered sawtooth bass, and voice 3 shared between a noise hat on each eighth and a triangle harmony a third below. Simplified: the 8580's near-linear cutoff curve (every 6581 differs), a state-variable filter, approximate decay slopes, no combined waveforms. Details and sources: kb/chip-era.md.

## Listen

Players for jump, coin, laser, explosion, powerup, hit, blip and jingle (seed 1) are rendered (`tools/wiki_gallery.py --only sid`, files in this wiki's audio/ folder) and wait for their inline upload.

See also [Genesis chip sounds](Generator-chip-GEN), [SNES chip sounds](Generator-chip-SNES), [Game Boy chip sounds](Generator-chip-GB), [NES chip sounds](Generator-chip-NES), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
