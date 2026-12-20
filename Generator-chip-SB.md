# Sound Blaster sounds (sfx --chip SB)

`sfx --chip SB`: the ninth entry of procwright's chip-era catalog (since 0.91.0). The Sound Blaster 1.x/2.0 carries the AdLib's YM3812 (OPL2) FM chip plus a DSP with one mono 8-bit PCM DAC fed by DMA. The sample rate comes from a one-byte time constant, TC = 256 - 1000000 / rate (up to about 23 kHz on DSP 1.xx/2.00), one transfer holds at most 64 KB, and there is a single PCM stream: a new sample cuts the one playing. procwright writes OPL2 driver frames plus a `pcm` trigger per frame and the 8-bit samples, and checks all of it against those limits (`breaks` must be 0).

**Use it for:** DOS-era or retro PC games that pair FM music with digitized effects, or for sample bytes and TC values a real driver could send to the DSP.

```
python skills/procwright/scripts/pcg.py sfx --chip SB --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip SB --preset explosion --seed 1 --wav boom.wav
python skills/procwright/scripts/pcg.py sfx --chip SB --preset hit --range 100   # breaks, distinct, pcm rates
```

Mapping: tonal presets use the OPL2 mapping unchanged (the FM part renders byte for byte like `--chip OPL2`). Noise presets (explosion, hit) become a seeded digitized noise burst at 8000, 11025, 15000 or 22050 Hz. The jingle keeps the FM lead, third and bass and plays kick and snare as PCM samples instead of OPL rhythm mode, the usual split of the period: music on FM, drums and effects on the DAC. Simplified: the card's output filter is a one-pole low-pass at 0.45 x the sample rate. Details and sources: kb/chip-era.md.

## Listen

**▶ jump, seed 1**

https://github.com/user-attachments/assets/6e7ea8df-9165-443f-80ec-dfa7103757c4

**▶ coin, seed 1**

https://github.com/user-attachments/assets/0e5dd9b6-892f-4bc3-8ad2-1cd2b57210f2

**▶ laser, seed 1**

https://github.com/user-attachments/assets/29448f4f-834e-4e42-9b30-0e3d15dcc3e4

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/84281dda-6dbc-458a-8336-ac02a95698d9

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/1ce57652-6172-4458-b0a9-cc0a9387336a

**▶ hit, seed 1**

https://github.com/user-attachments/assets/d946d15e-7a5e-4557-8139-846e14436dce

**▶ blip, seed 1**

https://github.com/user-attachments/assets/78daad4d-97e2-4b8a-9f90-c89078f7357d

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/d761138a-456e-4000-8ab3-4f377f474d61

See also [AdLib OPL2 sounds](Generator-chip-OPL2), [PC speaker sounds](Generator-chip-PCSPK), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
