Music: chords, drum rhythms and melodies, each with a player. One part of the [Gallery](Gallery); the others are in the sidebar.

## [Drum rhythms and a melody](Generator-rhythm)

Euclidean (Bjorklund) drum patterns for kick, snare and hat, plus a melody line from a scale-constrained Markov walk that stays in range, prefers steps over leaps and ends on the tonic.

![rhythm](images/rhythm.svg)

```sh
python skills/procwright/scripts/pcg.py rhythm --seed 1
# picture: python tools/wiki_gallery.py images --only rhythm
```

**▶ seed 1**

https://github.com/user-attachments/assets/d4b8f830-5a40-4348-9b0d-346b51d8d311

```sh
python skills/procwright/scripts/pcg.py rhythm --seed 1 --mp4 rhythm-seed1.mp4
```

**▶ seed 2 dorian**

https://github.com/user-attachments/assets/49110c15-898f-4495-b01b-92eaf9effe5d

```sh
python skills/procwright/scripts/pcg.py rhythm --seed 2 --scale dorian --bars 4 --mp4 rhythm-seed2-dorian.mp4
```

## [Four-part chord progressions](Generator-chords)

Picks a progression by harmonic function (tonic, predominant, dominant) ending on a chosen cadence, then voices it in four parts (SATB) by the common-practice rules.

![chords](images/chords.svg)

```sh
python skills/procwright/scripts/pcg.py chords --seed 1
# picture: python tools/wiki_gallery.py images --only chords
```

**▶ seed 1 C major**

https://github.com/user-attachments/assets/2033609a-01a6-44c3-a45b-97a99ce23022

```sh
python skills/procwright/scripts/pcg.py chords --seed 1 --mp4 chords-seed1.mp4
```

**▶ seed 3 A minor**

https://github.com/user-attachments/assets/e5dd8264-8df2-4914-95cc-941cd9b7d746

```sh
python skills/procwright/scripts/pcg.py chords --seed 3 --minor --key A --mp4 chords-seed3-minor.mp4
```

## [Melody over chords, and whole songs](Generator-melody)

Writes a lead line over a `chords` progression, one bar per chord.

![melody](images/melody.svg)

```sh
python skills/procwright/scripts/pcg.py melody --seed 1
# picture: python tools/wiki_gallery.py images --only melody
```

**▶ seed 1 song**

https://github.com/user-attachments/assets/0ca01cfd-9ddc-40e4-a219-570398b0870e

```sh
python skills/procwright/scripts/pcg.py melody --seed 1 --song melody-seed1-song.wav --mp4 melody-seed1-song.mp4
```

**▶ seed 1 melody alone**

https://github.com/user-attachments/assets/6586dc05-3c8c-4021-8d1c-0a6d0b8d5f8a

```sh
python skills/procwright/scripts/pcg.py melody --seed 1 --mp4 melody-seed1.mp4
```

**▶ seed 3 A minor song**

https://github.com/user-attachments/assets/777365c7-242b-45d7-9fd6-5dac3ff7f3c6

```sh
python skills/procwright/scripts/pcg.py melody --seed 3 --minor --key A --bpm 90 --song melody-seed3-minor-song.wav --mp4 melody-seed3-minor-song.mp4
```
