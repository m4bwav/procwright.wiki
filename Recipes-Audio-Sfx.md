Sound effects: seeded retro sound effects and seamless weather ambience loops, each with a player. One part of the [Recipes](Recipes); the others are in the sidebar.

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

## Seamless weather and night loops (rain, wind, thunder, crickets)

```
python skills/procwright/scripts/ambience.py gen --preset storm --seed 1 --seconds 8 --mp4 storm.mp4
python skills/procwright/scripts/ambience.py gen --preset night --seed 2 --seconds 20 --wav night.wav
python skills/procwright/scripts/ambience.py range --preset rain --seeds 30   # 0 seam failures expected
```

Layer presets: storm = rain + wind + thunder, night = crickets + soft wind.

**▶ storm, seed 1, 8 s**

https://github.com/user-attachments/assets/ce899dd3-cab7-42e7-88d6-2221d3b33abf

```sh
python skills/procwright/scripts/ambience.py gen --preset storm --seed 1 --seconds 8 --mp4 storm.mp4
```

See [Weather and night ambience loops](Generator-ambience).
