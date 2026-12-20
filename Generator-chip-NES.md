# NES chip sounds (sfx --chip NES)

`sfx --chip NES`: the first entry of procwright's chip-era catalog (since 0.80.0). A seeded sound effect is turned into the register writes a NES sound driver would make, one row per 60 Hz frame, on the Ricoh 2A03's own channels: two pulse waves (duty 12.5, 25, 50 or 75 %, 4-bit volume, 11-bit period), a triangle with no volume control, and a 15-bit LFSR noise channel with 16 fixed periods and a metallic 93-step mode. Every value is checked against those limits (`breaks` must be 0), then rendered through a model of the channels and the console's nonlinear mixer and filters. A new `jingle` preset writes a short fanfare on all four channels.

**Use it for:** retro game jams and demakes that must sound like real 8-bit hardware, sound effects a homebrew NES driver can actually play (the `frames` list is the register script), checking how far a design detunes on the 2A03's period table.

```
python skills/procwright/scripts/pcg.py sfx --chip NES --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip NES --preset coin --seed 1 --wav coin.wav
python skills/procwright/scripts/pcg.py sfx --chip NES --preset explosion --range 100   # breaks, distinct, channels, tuning error
```

Categories: jump, coin, laser, explosion, powerup, hit, blip (menu), select, hurt, teleport, jingle. The jingle video lights each channel's row while it sounds; one-shots show the waveform with a moving playhead. Generic sounds only. Limits, recipes and sources: `skills/procwright/kb/chip-era.md`. Next: [Game Boy](Generator-chip-GB) (0.81.0), then SNES, Genesis, C64 SID, Apple II, PC speaker, AdLib, Sound Blaster, Amiga.

## Listen

**▶ jump, seed 1**

https://github.com/user-attachments/assets/25df4193-a7cf-4259-906a-57792ab7ce62

**▶ coin, seed 1**

https://github.com/user-attachments/assets/b69fa6b1-494e-49c8-83e1-f4710fba5a2b

**▶ laser, seed 1**

https://github.com/user-attachments/assets/1b2d470d-4589-4535-908a-f4fd33c87fdf

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/c7f89d59-dbe0-4986-afab-c02afadf2a3d

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/74f91026-33a5-4979-b3e5-10177a7c70a8

**▶ hit, seed 1**

https://github.com/user-attachments/assets/fa91f579-721e-48ed-8d5f-972c7d34b43e

**▶ blip, seed 1**

https://github.com/user-attachments/assets/c2e26e68-a34d-4b13-9727-b37d259c8e24

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/833d3ae0-d489-4f11-b300-6b8ce0e798aa

See also [Retro sound effects](Generator-sfx), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
