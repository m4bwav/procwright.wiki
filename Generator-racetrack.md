# Closed racetrack circuits

`racetrack`: random points, their convex hull, a midpoint per hull edge pushed in or out by up to `--rough` of the edge, control points pushed apart to `--min-dist`, corners sharper than `--max-turn` degrees eased, then a closed Catmull-Rom spline. A loop that touches itself or leaves the box is re-rolled. `--json` adds the control points and sampled path; `racetrack_stats` re-checks from the path alone (no self-crossing, inside the box, total turning 360 degrees) and reports corners, left and right turns, tightest radius and longest straight; `--range` summarises those over seeds.

**Use it for:** top-down racing games, kart tracks, time-trial circuits.

```
python skills/procwright/scripts/pcg.py racetrack --seed 1 --stats
```

![racetrack](images/racetrack.png)

The image is seeds 1-4, centre line of each track, start point red.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
