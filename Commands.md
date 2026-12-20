Every `pcg.py` subcommand in 0.25.0. Each example ran against the `v0.4.0` tag (maze, dla and spacecol against `v0.7.0`, loot against `v0.8.0`, dmap against `v0.9.0`), from a folder holding `pcg.py` and copies of the files in `skills/procwright/examples/`. Run `pcg.py <command> -h` for the full option list.

The generator commands are split into sub-pages by family, the same families as the [Gallery](Gallery) and [Recipes](Recipes).

| Page | Commands |
|---|---|
| [Dungeons and caves](Commands-Dungeons) | `cave`, `bsp`, `walk`, `sieve`, `ruin`, `herringbone`, `floorplan`, `rogue`, `rooms`, `prefab` |
| [Dungeon graphs](Commands-Dungeon-graphs) | `lockkey`, `cyclic`, `mission` |
| [Mazes and puzzles](Commands-Mazes-and-puzzles) | `maze`, `prim`, `nonogram`, `sokoban`, `hashi`, `norinori`, `lits`, `heyawake` |
| [Levels, tracks and courses](Commands-Levels) | `path`, `dmap`, `populate`, `dress` |
| [Music](Commands-Audio) | `rhythm`, `ambience.py` |
| [Terrain and nature](Commands-Terrain-and-nature) | `noise`, `erode`, `voronoi`, `poisson`, `roads`, `streets`, `ecosim`, `forest`, `voxcave` |
| [Patterns, tiles and space](Commands-Patterns-and-space) | `dla`, `spacecol`, `wfc`, `lsys`, `creature`, `galaxy`, `life`, `texsynth`, `autotile`, `pcb.py`, `raygun.py`, `agate.py`, `sprite.py`, `icon.py` |
| [Text and tables](Commands-Text) | `grammar`, `markov`, `loot`, `quest`, `affix`, `dialogue`, `saga`, `verse`, `conlang`, `history` |

## Seeding

### seed

Derives a stable 64-bit sub-seed from a master seed and any number of labels, so each subsystem gets its own stream.

```sh
python pcg.py seed 42 world chunk 3 7
```

```text
14832156144211178500
```

## Checks

`connect`, `keylock`, `range`, `sheet`, `chunks` and `determinism` are covered on [Evaluation](Evaluation) and [Determinism](Determinism).
