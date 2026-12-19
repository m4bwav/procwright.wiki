# Creatures from body parts

`creature`: picks a root body and fills its typed sockets (head, wing, leg, tail) from a part library, mirroring paired limbs and capping sockets when the part budget runs out. Checks count open sockets, bad fits, asymmetry and clashes; `--parts` takes your own library (see `examples/creature_parts.json`).

**Use it for:** monster and critter variety, Spore-like builders, enemy spawns.

```
python skills/procwright/scripts/pcg.py creature --seed 1
```

![creature](images/creature.svg)

The image is the seed 1 creature's part tree.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
