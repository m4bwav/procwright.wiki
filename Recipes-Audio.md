Audio: chords, drum rhythms, melodies and sound effects, each with a player. One part of the [Recipes](Recipes); the others are in the sidebar.

## Drum rhythms and a melody

```
python skills/procwright/scripts/pcg.py rhythm --seed 1
python skills/procwright/scripts/pcg.py rhythm --seed 1 --wav rhythm.wav   # render it
```

**▶ rhythm-seed1**

https://github.com/user-attachments/assets/d4b8f830-5a40-4348-9b0d-346b51d8d311

See [Drum rhythms and a melody](Generator-rhythm).

## Four-part chord progressions

```
python skills/procwright/scripts/pcg.py chords --seed 1
python skills/procwright/scripts/pcg.py chords --seed 1 --wav chords.wav   # render it
```

**▶ chords-seed1**

https://github.com/user-attachments/assets/2033609a-01a6-44c3-a45b-97a99ce23022

See [Four-part chord progressions](Generator-chords).

## A melody over chords, or a whole song

```
python skills/procwright/scripts/pcg.py melody --seed 1
python skills/procwright/scripts/pcg.py melody --seed 1 --song song.wav   # chords + bass + drums + melody
python skills/procwright/scripts/pcg.py melody --seed 1 --song song.wav --mid song.mid   # same song as MIDI tracks for a DAW
```

**▶ song**

https://github.com/user-attachments/assets/0ca01cfd-9ddc-40e4-a219-570398b0870e

**▶ melody alone**

https://github.com/user-attachments/assets/6586dc05-3c8c-4021-8d1c-0a6d0b8d5f8a

See [Melody over chords, and whole songs](Generator-melody).

## Retro sound effects (coin, jump, laser, explosion)

```
python skills/procwright/scripts/pcg.py sfx --preset coin --seed 1 --wav coin.wav
python skills/procwright/scripts/pcg.py sfx --preset laser --range 200 --mutate 0.5   # expressive range
```

**▶ coin**

https://github.com/user-attachments/assets/b7ac13b9-bbd5-46df-8c11-eeab47224e18

**▶ laser**

https://github.com/user-attachments/assets/db28f5e3-2933-4ac7-960f-8e60f6ec93a0

**▶ explosion**

https://github.com/user-attachments/assets/2d59d0ef-13ad-491a-a83f-ec3aed2a8c2c

See [Retro sound effects](Generator-sfx).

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
