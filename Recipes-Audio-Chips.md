Chip-era sound: seeded sounds that obey one console or computer sound chip, each with a player. One part of the [Recipes](Recipes); the others are in the sidebar.

## Sound effects and a jingle that obey the NES chip

```
python skills/procwright/scripts/pcg.py sfx --chip NES --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip NES --preset laser --range 100   # 0 breaks expected
```

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/833d3ae0-d489-4f11-b300-6b8ce0e798aa

**▶ laser, seed 1**

https://github.com/user-attachments/assets/1b2d470d-4589-4535-908a-f4fd33c87fdf

See [NES chip sounds](Generator-chip-NES).

## Sound effects and a jingle that obey the Game Boy chip

```
python skills/procwright/scripts/pcg.py sfx --chip GB --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip GB --preset coin --range 100   # 0 breaks expected
```

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/164f1c36-3f69-4404-995f-c851967ff3f1

**▶ coin, seed 1**

https://github.com/user-attachments/assets/4356fb0a-6366-49aa-9ef3-5d858b033937

See [Game Boy chip sounds](Generator-chip-GB).

## Sound effects and a jingle that obey the SNES chip

```
python skills/procwright/scripts/pcg.py sfx --chip SNES --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip SNES --preset laser --range 100   # 0 breaks expected
```

See [SNES chip sounds](Generator-chip-SNES).

## Sound effects and a jingle that obey the Genesis chips

```
python skills/procwright/scripts/pcg.py sfx --chip GEN --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip GEN --preset laser --range 100   # 0 breaks expected
```

See [Genesis chip sounds](Generator-chip-GEN).

## Sound effects and a jingle that obey the Commodore 64 SID

```
python skills/procwright/scripts/pcg.py sfx --chip SID --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip SID --preset laser --range 100   # 0 breaks expected
```

See [Commodore 64 SID chip sounds](Generator-chip-SID).

## Sound effects and a duet jingle for the Apple II speaker

```
python skills/procwright/scripts/pcg.py sfx --chip APPLE2 --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip APPLE2 --preset coin --range 100   # 0 breaks expected
```

See [Apple II speaker sounds](Generator-chip-APPLE2).

## Sound effects and a jingle for the PC speaker

```
python skills/procwright/scripts/pcg.py sfx --chip PCSPK --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip PCSPK --preset coin --range 100   # 0 breaks expected
```

See [PC speaker sounds](Generator-chip-PCSPK).

## Sound effects and a jingle for the AdLib OPL2

```
python skills/procwright/scripts/pcg.py sfx --chip OPL2 --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip OPL2 --preset coin --range 100   # 0 breaks expected
```

See [AdLib OPL2 sounds](Generator-chip-OPL2).

## Sound effects and a jingle for the Sound Blaster

```
python skills/procwright/scripts/pcg.py sfx --chip SB --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip SB --preset explosion --range 100   # 0 breaks expected
```

See [Sound Blaster sounds](Generator-chip-SB).

## Sound effects and a tracker jingle for the Amiga

```
python skills/procwright/scripts/pcg.py sfx --chip PAULA --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip PAULA --preset explosion --range 100   # 0 breaks expected
```

See [Amiga Paula sounds](Generator-chip-PAULA).
