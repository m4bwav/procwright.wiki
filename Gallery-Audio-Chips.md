Chip-era sound: seeded sounds that obey one console or computer sound chip, each with a player. One part of the [Gallery](Gallery); the others are in the sidebar.

## [NES chip sounds](Generator-chip-NES)

**▶ jingle, all four 2A03 channels**

https://github.com/user-attachments/assets/833d3ae0-d489-4f11-b300-6b8ce0e798aa

```sh
python skills/procwright/scripts/pcg.py sfx --chip NES --preset jingle --seed 1 --mp4 nes-jingle-seed1.mp4
```

**▶ coin**

https://github.com/user-attachments/assets/b69fa6b1-494e-49c8-83e1-f4710fba5a2b

```sh
python skills/procwright/scripts/pcg.py sfx --chip NES --preset coin --seed 1 --mp4 nes-coin-seed1.mp4
```

**▶ explosion (noise LFSR)**

https://github.com/user-attachments/assets/c7f89d59-dbe0-4986-afab-c02afadf2a3d

```sh
python skills/procwright/scripts/pcg.py sfx --chip NES --preset explosion --seed 1 --mp4 nes-explosion-seed1.mp4
```

## [Game Boy chip sounds](Generator-chip-GB)

**▶ jingle, all four DMG channels (wave-RAM bass)**

https://github.com/user-attachments/assets/164f1c36-3f69-4404-995f-c851967ff3f1

```sh
python skills/procwright/scripts/pcg.py sfx --chip GB --preset jingle --seed 1 --mp4 gb-jingle-seed1.mp4
```

**▶ laser**

https://github.com/user-attachments/assets/ff30f4f4-4789-4ed3-af8c-be72b3b6ae24

```sh
python skills/procwright/scripts/pcg.py sfx --chip GB --preset laser --seed 1 --mp4 gb-laser-seed1.mp4
```

**▶ hit (7-bit noise)**

https://github.com/user-attachments/assets/8caeb039-4324-46a7-af32-eac1f1483f46

```sh
python skills/procwright/scripts/pcg.py sfx --chip GB --preset hit --seed 1 --mp4 gb-hit-seed1.mp4
```

## [SNES chip sounds](Generator-chip-SNES)

BRR sample voices with ADSR and the S-DSP echo; players pending upload (see the generator page).

## [Genesis chip sounds](Generator-chip-GEN)

YM2612 FM patches with the SN76489 PSG; players pending upload (see the generator page).

```sh
python skills/procwright/scripts/pcg.py sfx --chip GEN --preset jingle --seed 1 --mp4 gen-jingle-seed1.mp4
```

## [Commodore 64 SID chip sounds](Generator-chip-SID)

Three SID voices with ADSR, ring mod, hard sync and the resonant filter; players pending upload (see the generator page).

```sh
python skills/procwright/scripts/pcg.py sfx --chip SID --preset jingle --seed 1 --mp4 sid-jingle-seed1.mp4
```

## [Apple II speaker sounds](Generator-chip-APPLE2)

One bit and a 6502 counting cycles: square tones that fade by narrowing the pulse, LFSR noise and a two-voice duet; players pending upload (see the generator page).

```sh
python skills/procwright/scripts/pcg.py sfx --chip APPLE2 --preset jingle --seed 1 --mp4 apple2-jingle-seed1.mp4
```

## [PC speaker sounds](Generator-chip-PCSPK)

The 8253 timer's one square wave, cut off rather than faded, plus PWM-played noise and a 60 Hz arpeggio jingle; players pending upload (see the generator page).

```sh
python skills/procwright/scripts/pcg.py sfx --chip PCSPK --preset jingle --seed 1 --mp4 pcspk-jingle-seed1.mp4
```

## [AdLib OPL2 sounds](Generator-chip-OPL2)

Two-operator FM on the AdLib card: odd-harmonic squares, feedback saws and noise, and a jingle with rhythm-mode drums; players pending upload (see the generator page).

```sh
python skills/procwright/scripts/pcg.py sfx --chip OPL2 --preset jingle --seed 1 --mp4 opl2-jingle-seed1.mp4
```

## [Sound Blaster sounds](Generator-chip-SB)

OPL2 FM for tonal sounds, 8-bit PCM noise bursts through the DSP for explosions and hits, and a jingle with sampled kick and snare; players pending upload (see the generator page).

```sh
python skills/procwright/scripts/pcg.py sfx --chip SB --preset jingle --seed 1 --mp4 sb-jingle-seed1.mp4
```

## [Amiga Paula sounds](Generator-chip-PAULA)

Four 8-bit sample channels with hard stereo: generated single-cycle instruments and noise one-shots, and a four-channel tracker jingle (lead, harmony, bass, drums); players pending upload (see the generator page).

```sh
python skills/procwright/scripts/pcg.py sfx --chip PAULA --preset jingle --seed 1 --mp4 paula-jingle-seed1.mp4
```
