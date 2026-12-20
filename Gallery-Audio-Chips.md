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

BRR sample voices with ADSR and the S-DSP echo.

**▶ jingle**

https://github.com/user-attachments/assets/8baff355-3e59-49ff-b9a0-3b9a3ff0c04d

```sh
python skills/procwright/scripts/pcg.py sfx --chip SNES --preset jingle --seed 1 --mp4 snes-jingle-seed1.mp4
```

**▶ coin**

https://github.com/user-attachments/assets/464248ea-e826-42ae-8107-4bbc91ba7a1f

```sh
python skills/procwright/scripts/pcg.py sfx --chip SNES --preset coin --seed 1 --mp4 snes-coin-seed1.mp4
```

**▶ explosion**

https://github.com/user-attachments/assets/bda14b31-cdf9-4ba7-9af4-32018de5c578

```sh
python skills/procwright/scripts/pcg.py sfx --chip SNES --preset explosion --seed 1 --mp4 snes-explosion-seed1.mp4
```

## [Genesis chip sounds](Generator-chip-GEN)

YM2612 FM patches with the SN76489 PSG.

**▶ jingle**

https://github.com/user-attachments/assets/7b0d5e0d-e6ae-413b-9ef8-d37cfbf6c006

```sh
python skills/procwright/scripts/pcg.py sfx --chip GEN --preset jingle --seed 1 --mp4 gen-jingle-seed1.mp4
```

**▶ coin**

https://github.com/user-attachments/assets/1ba3eaf1-3149-4843-918c-00b61898d2d3

```sh
python skills/procwright/scripts/pcg.py sfx --chip GEN --preset coin --seed 1 --mp4 gen-coin-seed1.mp4
```

**▶ explosion**

https://github.com/user-attachments/assets/1b496c7d-257a-4f31-aa50-1d83e186b3d3

```sh
python skills/procwright/scripts/pcg.py sfx --chip GEN --preset explosion --seed 1 --mp4 gen-explosion-seed1.mp4
```

```sh
python skills/procwright/scripts/pcg.py sfx --chip GEN --preset jingle --seed 1 --mp4 gen-jingle-seed1.mp4
```

## [Commodore 64 SID chip sounds](Generator-chip-SID)

Three SID voices with ADSR, ring mod, hard sync and the resonant filter.

**▶ jingle**

https://github.com/user-attachments/assets/cf0694da-90be-46be-b945-7e882460e8be

```sh
python skills/procwright/scripts/pcg.py sfx --chip SID --preset jingle --seed 1 --mp4 sid-jingle-seed1.mp4
```

**▶ coin**

https://github.com/user-attachments/assets/717d1f78-1c85-4416-a0d0-450b39061b9d

```sh
python skills/procwright/scripts/pcg.py sfx --chip SID --preset coin --seed 1 --mp4 sid-coin-seed1.mp4
```

**▶ explosion**

https://github.com/user-attachments/assets/2b90bffb-54ca-4f59-bd86-0bc3020624e9

```sh
python skills/procwright/scripts/pcg.py sfx --chip SID --preset explosion --seed 1 --mp4 sid-explosion-seed1.mp4
```

```sh
python skills/procwright/scripts/pcg.py sfx --chip SID --preset jingle --seed 1 --mp4 sid-jingle-seed1.mp4
```

## [Apple II speaker sounds](Generator-chip-APPLE2)

One bit and a 6502 counting cycles: square tones that fade by narrowing the pulse, LFSR noise and a two-voice duet.

**▶ jingle**

https://github.com/user-attachments/assets/f7334767-b93f-43ff-9907-4b245a3443ad

```sh
python skills/procwright/scripts/pcg.py sfx --chip APPLE2 --preset jingle --seed 1 --mp4 apple2-jingle-seed1.mp4
```

**▶ coin**

https://github.com/user-attachments/assets/3689bba1-59a5-4385-b335-8c2263d8a389

```sh
python skills/procwright/scripts/pcg.py sfx --chip APPLE2 --preset coin --seed 1 --mp4 apple2-coin-seed1.mp4
```

**▶ explosion**

https://github.com/user-attachments/assets/12374b18-e0fa-4d6d-be7c-0e536bcfb327

```sh
python skills/procwright/scripts/pcg.py sfx --chip APPLE2 --preset explosion --seed 1 --mp4 apple2-explosion-seed1.mp4
```

```sh
python skills/procwright/scripts/pcg.py sfx --chip APPLE2 --preset jingle --seed 1 --mp4 apple2-jingle-seed1.mp4
```

## [PC speaker sounds](Generator-chip-PCSPK)

The 8253 timer's one square wave, cut off rather than faded, plus PWM-played noise and a 60 Hz arpeggio jingle.

**▶ jingle**

https://github.com/user-attachments/assets/0642830c-6964-424a-8e67-e0cd1fc4c573

```sh
python skills/procwright/scripts/pcg.py sfx --chip PCSPK --preset jingle --seed 1 --mp4 pcspk-jingle-seed1.mp4
```

**▶ coin**

https://github.com/user-attachments/assets/6ceff6d2-62d3-4ff0-916d-4f8353763d34

```sh
python skills/procwright/scripts/pcg.py sfx --chip PCSPK --preset coin --seed 1 --mp4 pcspk-coin-seed1.mp4
```

**▶ explosion**

https://github.com/user-attachments/assets/7ea54d52-6b12-4cdd-98de-ae4463ced2f7

```sh
python skills/procwright/scripts/pcg.py sfx --chip PCSPK --preset explosion --seed 1 --mp4 pcspk-explosion-seed1.mp4
```

```sh
python skills/procwright/scripts/pcg.py sfx --chip PCSPK --preset jingle --seed 1 --mp4 pcspk-jingle-seed1.mp4
```

## [AdLib OPL2 sounds](Generator-chip-OPL2)

Two-operator FM on the AdLib card: odd-harmonic squares, feedback saws and noise, and a jingle with rhythm-mode drums.

**▶ jingle**

https://github.com/user-attachments/assets/36e2e4b8-0ec1-4dd9-b557-05c81cbbc88a

```sh
python skills/procwright/scripts/pcg.py sfx --chip OPL2 --preset jingle --seed 1 --mp4 opl2-jingle-seed1.mp4
```

**▶ coin**

https://github.com/user-attachments/assets/b25fac0f-75d9-4fd1-82e0-65ba75b92401

```sh
python skills/procwright/scripts/pcg.py sfx --chip OPL2 --preset coin --seed 1 --mp4 opl2-coin-seed1.mp4
```

**▶ explosion**

https://github.com/user-attachments/assets/cf813aac-3c85-4f69-96a2-828c35355417

```sh
python skills/procwright/scripts/pcg.py sfx --chip OPL2 --preset explosion --seed 1 --mp4 opl2-explosion-seed1.mp4
```

```sh
python skills/procwright/scripts/pcg.py sfx --chip OPL2 --preset jingle --seed 1 --mp4 opl2-jingle-seed1.mp4
```

## [Sound Blaster sounds](Generator-chip-SB)

OPL2 FM for tonal sounds, 8-bit PCM noise bursts through the DSP for explosions and hits, and a jingle with sampled kick and snare.

**▶ jingle**

https://github.com/user-attachments/assets/d761138a-456e-4000-8ab3-4f377f474d61

```sh
python skills/procwright/scripts/pcg.py sfx --chip SB --preset jingle --seed 1 --mp4 sb-jingle-seed1.mp4
```

**▶ coin**

https://github.com/user-attachments/assets/0e5dd9b6-892f-4bc3-8ad2-1cd2b57210f2

```sh
python skills/procwright/scripts/pcg.py sfx --chip SB --preset coin --seed 1 --mp4 sb-coin-seed1.mp4
```

**▶ explosion**

https://github.com/user-attachments/assets/84281dda-6dbc-458a-8336-ac02a95698d9

```sh
python skills/procwright/scripts/pcg.py sfx --chip SB --preset explosion --seed 1 --mp4 sb-explosion-seed1.mp4
```

```sh
python skills/procwright/scripts/pcg.py sfx --chip SB --preset jingle --seed 1 --mp4 sb-jingle-seed1.mp4
```

## [Amiga Paula sounds](Generator-chip-PAULA)

Four 8-bit sample channels with hard stereo: generated single-cycle instruments and noise one-shots, and a four-channel tracker jingle (lead, harmony, bass, drums).

**▶ jingle**

https://github.com/user-attachments/assets/d7173926-3176-44df-b8e1-33b6e684c92c

```sh
python skills/procwright/scripts/pcg.py sfx --chip PAULA --preset jingle --seed 1 --mp4 paula-jingle-seed1.mp4
```

**▶ coin**

https://github.com/user-attachments/assets/bdfc7f25-132d-4bc2-bd64-9198c4d357b0

```sh
python skills/procwright/scripts/pcg.py sfx --chip PAULA --preset coin --seed 1 --mp4 paula-coin-seed1.mp4
```

**▶ explosion**

https://github.com/user-attachments/assets/23bcb0ab-93d2-45dd-b4d5-59766636851d

```sh
python skills/procwright/scripts/pcg.py sfx --chip PAULA --preset explosion --seed 1 --mp4 paula-explosion-seed1.mp4
```

```sh
python skills/procwright/scripts/pcg.py sfx --chip PAULA --preset jingle --seed 1 --mp4 paula-jingle-seed1.mp4
```
