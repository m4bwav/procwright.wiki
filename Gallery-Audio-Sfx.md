Sound effects: seeded retro sound effects and seamless weather ambience loops, each with a player. One part of the [Gallery](Gallery); the others are in the sidebar.

## [Retro sound effects](Generator-sfx)

One seeded sfxr-style sound effect per run.

![sfx](images/sfx.svg)

```sh
python skills/procwright/scripts/pcg.py sfx --preset coin --seed 1
python skills/procwright/scripts/pcg.py sfx --preset jump --seed 1
python skills/procwright/scripts/pcg.py sfx --preset laser --seed 1
python skills/procwright/scripts/pcg.py sfx --preset explosion --seed 1
python skills/procwright/scripts/pcg.py sfx --preset powerup --seed 1
python skills/procwright/scripts/pcg.py sfx --preset hit --seed 1
python skills/procwright/scripts/pcg.py sfx --preset blip --seed 1
# picture: python tools/wiki_gallery.py images --only sfx
```

**▶ coin**

https://github.com/user-attachments/assets/b7ac13b9-bbd5-46df-8c11-eeab47224e18

```sh
python skills/procwright/scripts/pcg.py sfx --preset coin --seed 1 --mp4 sfx-coin-seed1.mp4
```

**▶ jump**

https://github.com/user-attachments/assets/8af3ceac-4337-4832-a477-8f97a88e8d5b

```sh
python skills/procwright/scripts/pcg.py sfx --preset jump --seed 1 --mp4 sfx-jump-seed1.mp4
```

**▶ laser**

https://github.com/user-attachments/assets/db28f5e3-2933-4ac7-960f-8e60f6ec93a0

```sh
python skills/procwright/scripts/pcg.py sfx --preset laser --seed 1 --mp4 sfx-laser-seed1.mp4
```

**▶ explosion**

https://github.com/user-attachments/assets/2d59d0ef-13ad-491a-a83f-ec3aed2a8c2c

```sh
python skills/procwright/scripts/pcg.py sfx --preset explosion --seed 1 --mp4 sfx-explosion-seed1.mp4
```

**▶ powerup**

https://github.com/user-attachments/assets/700dead2-c51c-4414-b649-b6d68faeb8be

```sh
python skills/procwright/scripts/pcg.py sfx --preset powerup --seed 1 --mp4 sfx-powerup-seed1.mp4
```

**▶ hit**

https://github.com/user-attachments/assets/4a206ccc-ea57-449f-a54a-dd4c7ac64274

```sh
python skills/procwright/scripts/pcg.py sfx --preset hit --seed 1 --mp4 sfx-hit-seed1.mp4
```

**▶ blip**

https://github.com/user-attachments/assets/f1d93099-c074-4818-85ab-0d869ac22ca4

```sh
python skills/procwright/scripts/pcg.py sfx --preset blip --seed 1 --mp4 sfx-blip-seed1.mp4
```

## [Weather and night ambience loops](Generator-ambience)

Seamless rain, wind, thunder and cricket loops; the strip lights whichever part sounds (frames from rain, storm and night, seed 1).

**▶ storm**

https://github.com/user-attachments/assets/ce899dd3-cab7-42e7-88d6-2221d3b33abf

```sh
python skills/procwright/scripts/ambience.py gen --preset storm --seed 1 --mp4 ambience-storm-seed1.mp4
```

**▶ rain**

https://github.com/user-attachments/assets/ed134cc2-c883-4f17-865e-4e300aa1974c

```sh
python skills/procwright/scripts/ambience.py gen --preset rain --seed 1 --mp4 ambience-rain-seed1.mp4
```

**▶ night**

https://github.com/user-attachments/assets/05e07330-fcd3-4d38-9a2e-a43b1e24ddff

```sh
python skills/procwright/scripts/ambience.py gen --preset night --seed 1 --mp4 ambience-night-seed1.mp4
```

Still frames from rain, storm and night, seed 1: the strip names the part that sounds.

![ambience](images/ambience.png)

```sh
python skills/procwright/scripts/ambience.py gen --preset rain --seed 1 --mp4 ambience-rain-seed1.mp4
python skills/procwright/scripts/ambience.py gen --preset storm --seed 1 --mp4 ambience-storm-seed1.mp4
python skills/procwright/scripts/ambience.py gen --preset night --seed 1 --mp4 ambience-night-seed1.mp4
```
