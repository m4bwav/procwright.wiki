# Ship and vehicle deck plans

`ship`: a mirror-symmetric hull from a half-width profile (stern step, flat midships, bow taper by kind: blunt freighter, long pointed warship, curved yacht), a spine corridor on the centre line, engine room aft and bridge forward, then rooms 3 to 6 cells wide packed along both sides, each with one door onto the spine. `--kind` picks freighter, warship or yacht; `--wreck` applies a damage pass. `--json` dumps the plan, `--check file.json` re-checks one, and `--range` reports rule breaks, rooms and reachable share over seeds.

**Use it for:** spaceship or boat interiors, boarding missions, FTL-style crew games.

```
python skills/procwright/scripts/pcg.py ship --seed 1 --kind freighter
```

![ship](images/ship.png)

The image is seeds 1, 2 and 3, then seed 1 with `--wreck`; hull dark, doors gold, rooms coloured by role (engine red, bridge blue, cabins green).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
