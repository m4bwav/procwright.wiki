Music: chords, drum rhythms and melodies, each with a player. One part of the [Recipes](Recipes); the others are in the sidebar.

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
