# Ray guns from parts (raygun.py)

`raygun.py` (standard library, separate from `pcg.py`, since 0.94.0) builds sci-fi ray guns from typed parts, rolls each part's stats, and names and grades the result.

**How it works.** Assembly is the [creature](Generator-creature) socket code with a weapon part library: a body (pistol, rifle or cannon) offers barrel, grip, core, sight and mod sockets; a barrel offers an emitter socket and mirrored fin sockets, so the fins above and below always match. Every socket is filled by a part that fits it, tag pairs that clash (plasma and cryo, compact and heavy) never meet, and total cost stays under `--budget`. Each part adds base stats (damage, rate, range, heat, mass), rolled within +-15 % on its own seeded stream; the mean signed roll sets the rarity (common to legendary) and the strongest stat picks the name ("Longshot Blaster"). Every run re-checks its gun: sockets filled, fits, mirrors equal, budget, clashes, a grip and an emitter present, stats and rolls in bounds.

**Use it for:** loot drops and shop stock in a looter shooter, weapon icons, or as a template for any socketed item (swords, ships, robots) by swapping the part library with `--parts`.

```
python skills/procwright/scripts/raygun.py gen --seed 1-1
```

```text
Longshot Blaster [uncommon]
  body_pistol
    barrel_long
      emitter_ring
      fin_blade (L)
      fin_blade (R)
    grip_ergo
    core_cell
    sight_dot
damage 7.1  rate 6.3  range 9.7  heat 2.9  mass 9.3
check: ok
```

```
python skills/procwright/scripts/raygun.py sheet --seed 1 --count 8 --png raygun.png
```

![raygun](images/raygun.png)

The strip above each gun is its rarity colour (grey common, green uncommon, blue rare, purple epic, orange legendary); the bars below are damage, rate, range, heat and mass. The core window and coils glow pink for plasma parts, cyan for cryo, green otherwise.

Expressive range over seeds:

```
python skills/procwright/scripts/raygun.py range --seeds 300
```

```text
300 seeds: 0 check failures, 262 distinct part trees, 8 names;
rarity common 52, uncommon 161, rare 77, epic 9, legendary 1
```

Knobs: `--budget` (part cost cap, default 12), `--parts` (a part library JSON of the same shape as `PARTS` in the script; parts may carry `s` stats and `len`/`ht` sizes), `gen --json` (the full part tree with per-node rolls), `gen --png`.

## Suffix affixes (since 0.99.0)

Rare, epic and legendary guns earn a second word from their second-best stat: of Embers (damage), of Haste (rate), of Reach (range), of Frost (low heat), of the Feather (low mass). Common and uncommon guns keep the plain name.

```sh
python skills/procwright/scripts/raygun.py gen --seed 6
```

```text
Searing Blaster of Haste [rare]
```

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
