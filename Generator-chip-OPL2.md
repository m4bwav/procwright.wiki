# AdLib OPL2 sounds (sfx --chip OPL2)

`sfx --chip OPL2`: the eighth entry of procwright's chip-era catalog (since 0.90.0). The AdLib card's Yamaha YM3812 (OPL2) has 9 channels of 2-operator FM at 49716 Hz: a 10-bit F-number and 3-bit block per channel, a connection bit (FM or additive), feedback on the modulator, and four operator waveforms (sine, half-sine, abs-sine, quarter sine). It has no noise channel; rhythm mode turns channels 7-9 into kick, snare, tom, cymbal and hi-hat. procwright writes one driver frame per 1/60 s plus the 2-op patches and checks every register value against those limits (`breaks` must be 0).

**Use it for:** DOS-era or retro PC jam games with AdLib or Sound Blaster FM music, or patch and F-number values a real driver could write to port 388h (`patches`: fb, cnt, two operators; `frames`: block, fnum, patch, vol per channel, `rhy` drum triggers).

```
python skills/procwright/scripts/pcg.py sfx --chip OPL2 --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip OPL2 --preset explosion --seed 1 --wav boom.wav
python skills/procwright/scripts/pcg.py sfx --chip OPL2 --preset coin --range 100   # breaks, distinct, tuning
```

Mapping: square is FM with the modulator at twice the carrier (odd harmonics only), saw is feedback 6, sine an additive organ patch, noise feedback-7 self-modulation. The jingle puts a brass, e-piano or bell lead on channel 1, a third below on channel 2, bass on channel 3 and rhythm mode drums on 7-9 (the check fails any melody note there). Envelopes run in dB from the YM3812 rate table; the output goes through the YM3014B floating-point DAC (10-bit mantissa). Simplified: no key scaling, no tremolo or vibrato LFO, the rhythm voices drawn rather than built from the chip's shared operators. Details and sources: kb/chip-era.md.

## Listen

**▶ jump, seed 1**

https://github.com/user-attachments/assets/13785753-e921-4f53-a461-d23e8d3e273a

**▶ coin, seed 1**

https://github.com/user-attachments/assets/b25fac0f-75d9-4fd1-82e0-65ba75b92401

**▶ laser, seed 1**

https://github.com/user-attachments/assets/1a958178-4e71-4288-a1e2-292d9b34dd2c

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/cf813aac-3c85-4f69-96a2-828c35355417

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/54dae621-f765-4418-b2c3-5f1468d96b71

**▶ hit, seed 1**

https://github.com/user-attachments/assets/527110ce-3aec-448e-82fc-c0a080a15031

**▶ blip, seed 1**

https://github.com/user-attachments/assets/fb30ff78-90d2-46ec-a64f-5e765cced3a9

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/36e2e4b8-0ec1-4dd9-b557-05c81cbbc88a

See also [PC speaker sounds](Generator-chip-PCSPK), [Genesis chip sounds](Generator-chip-GEN), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
