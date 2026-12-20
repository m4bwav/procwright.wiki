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

Players for jump, coin, laser, explosion, powerup, hit, blip and jingle (seed 1) are rendered (`tools/wiki_gallery.py --only opl2`, files in this wiki's audio/ folder) and wait for their inline upload.

See also [PC speaker sounds](Generator-chip-PCSPK), [Genesis chip sounds](Generator-chip-GEN), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
