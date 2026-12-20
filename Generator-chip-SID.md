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

**▶ jump, seed 1**

https://github.com/user-attachments/assets/76a70aee-89ad-43a2-bc6d-9dd5bb8c6c64

**▶ coin, seed 1**

https://github.com/user-attachments/assets/717d1f78-1c85-4416-a0d0-450b39061b9d

**▶ laser, seed 1**

https://github.com/user-attachments/assets/6226d6ad-968e-433f-afe5-081ed51b072b

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/2b90bffb-54ca-4f59-bd86-0bc3020624e9

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/5fd32163-3731-4baa-8cc4-fa6400909d97

**▶ hit, seed 1**

https://github.com/user-attachments/assets/27a6b3b5-5e04-49e7-b82e-641e82f23dd3

**▶ blip, seed 1**

https://github.com/user-attachments/assets/99a703fe-7d51-44f2-be93-7d43d6cea01f

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/cf0694da-90be-46be-b945-7e882460e8be

See also [Genesis chip sounds](Generator-chip-GEN), [SNES chip sounds](Generator-chip-SNES), [Game Boy chip sounds](Generator-chip-GB), [NES chip sounds](Generator-chip-NES), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
