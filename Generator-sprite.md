# Pixel sprites (sprite.py)

`sprite.py` (standard library, separate from `pcg.py`, since 0.100.0) makes seeded pixel-art characters, monsters and ships by the mirrored-mask method, each one checked before it is returned.

**How it works.** Each kind is a left-half template (after Dave Bollinger's pixel spaceships, written clean-room): every cell is always empty, always body, maybe body, body-or-outline (never a hole), or an accent cell (eyes, cockpit). The seed settles the maybes, the half is mirrored, only the largest 4-connected piece of body stays, and every empty cell touching the body becomes a dark outline. One hue per sprite, lit from the top with a little per-cell jitter, and an accent hue on the accent cells. The check: mirror-symmetric, one piece, closed outline, fill inside the kind's band; a sprite that fails is rerolled.

**Use it for:** enemy rosters and NPC crowds, shmup fleets, placeholder art and icons. Add your own kind by adding a template to `TEMPLATES` in the script.

```
python skills/procwright/scripts/sprite.py gen --seed 3
```

```text
..............
..............
....oooooo....
...o######o...
....o*##*o....
....o####o....
....o####o....
....o####o....
...o######o...
..o########o..
...o######o...
....o####o....
...o##oo##o...
...o##oo##o...
...o##oo##o...
....o#oo#o....
.....o..o.....
..............
humanoid 14x18 fill 0.24 hue 0.719 attempt 0 check: ok
```

`.` empty, `#` body, `o` outline, `*` accent.

```
python skills/procwright/scripts/sprite.py sheet --seed 1 --count 16 --kind mix --png sprite.png
```

![sprite](images/sprite.png)

Expressive range over seeds:

```
python skills/procwright/scripts/sprite.py range --kind mix --seeds 200
```

```text
{"seeds": 200, "kind": "mix", "check_failures": 0, "distinct": 200, "fill_p10": 0.223, "fill_p50": 0.262, "fill_p90": 0.326, "rerolls": 1}
```

Knobs: `--kind humanoid|monster|ship|mix`, `--scale` (pixels per cell, default 8), `gen --json` (grid and colours), `gen --png`, `sheet --count`.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery-Patterns-and-space) or the [Recipes](Recipes-Patterns-and-space).
