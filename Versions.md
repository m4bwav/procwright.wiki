Releases are tags on [m4bwav/procwright](https://github.com/m4bwav/procwright/releases). procwright is not on a package registry; install it as a plugin or copy the skill folder.

## 0.74.0 (2026-12-19)

`--mp4 PATH` on `rhythm`, `chords`, `melody` (with `--song`) and `sfx`: an H.264+AAC MP4 whose video lights each note, chord, drum hit or waveform position as it plays, cut from the same event list that made the audio. New shared script `scripts/avclip.py` (stdlib plus ffmpeg) that musicwright and sfxwright reuse. Audio examples on this wiki are now inline video players. Seeded WAV bytes unchanged.

## 0.69.0 (2026-12-19)

New `golf` command: golf holes and par-72 courses with doglegs, bunkers, water and trees, par from measured yardage, every green reachable in regulation by a shot graph. Other outputs unchanged.

## 0.65.0 (2026-12-19)

New `hashi` command: bridges puzzles from a grown island network, each kept only when the search finds exactly one bridging (count tested against brute force), `--solve` for your own. Other outputs unchanged.

## 0.53.0 (2026-12-19)

New `nonogram` command: picross puzzles repaired until line solving alone finds the picture, so each is unique with no guessing; solution count re-checked by search (tested against brute force), `--solve` for your own clues. Other outputs unchanged.

## 0.52.2 and 0.52.1 (2026-12-19)

planet.py 0.3.1 and 0.3.2: greener earthlike ground colours, and `profile` takes ground colours only from dry pixels at land sites. pcg.py output unchanged.

## 0.52.0 (2026-12-19)

`streets --field grid|radial|mix`: tensor-field street directions (Chen et al. 2008), with `field_alignment` in the output. Networks without `--field` unchanged.

## 0.51.1 (2026-12-19)

`spacecol` is faster with the same output: 256x256 6.4 s to 1.7 s, 512x512 74 s to 20 s, 1024x1024 in 472 s. Attractors sit in grid buckets and a new branch node only checks buckets it could get closer to.

## 0.51.0 (2026-12-19)

planet.py 0.3.0: `profile` writes a colony backdrop JSON (sky, surface colours, hills, a height slice) for one spot on a planet; `stats` crater slope is a maximum-likelihood estimate with a standard error. pcg.py output unchanged.

## 0.50.0 (2026-12-19)

New `scripts/voxcave.py`: 3D voxel caves by cellular automaton or Perlin worms, region stats, `--connect tunnel`, Z-slice sheet, `range`. pcg.py output unchanged.

## 0.49.0 (2026-12-19)

`sokoban --populate`: enemies and coins on a Sokoban level without changing its push count (`pcg.sokoban_populate`, `pcg.sokoban_populate_stats`). `populate` re-checks every run (`pcg.populate_stats`) and adds `rule_breaks` to its JSON; placements did not move.

## 0.48.0 (2026-12-19)

planet.py 0.2.2: gas-giant orbit views, carbon, titan, earthlike, eyeball and lava render fixes. pcg.py output unchanged.

## 0.47.0 (2026-12-19)

`forest`: a gap model where trees compete for light and pioneers give way to shade-tolerant species (`pcg.forest`, `pcg.forest_stats`). No existing output moved.

## 0.46.0 (2026-12-19)

`saga --dialogue`: each quest giver's ruler offers its hooks in a checked `dialogue` graph (`pcg.saga_dialogues`, `pcg.saga_dialogue_stats`). Names starting with a glottal mark now capitalise the letter after it (`'Adu`, was `'adu`); those conlang and saga names moved, nothing else did.

## 0.45.0 (2026-12-19)

`saga`: history, conlang and quest on one seed; every region, faction and ruler named in the seed's language, quest hooks from the chronicle's open threads with targets only from its names (`pcg.saga`, `pcg.saga_stats`, `pcg.saga_range`). `quest()` takes optional `pools=`. No existing output moved.

## 0.44.0 (2026-12-19)

`verse`: poems in meter and rhyme (couplet, quatrain, trochaic, limerick, sonnet, haiku, or your own scheme and meter), re-checked from the printed text (`pcg.verse`, `pcg.verse_stats`, `pcg.verse_range`). No existing output moved.

## 0.43.0 (2026-12-19)

`autotile --set 16` (Wang edge set) and `--set corner` (Wang corner set on the dual grid), and `--terrain` for multi-terrain transitions, all checked edge to edge with every neighbour (`pcg.wang_edge`, `pcg.wang_corner`, `pcg.corner_layer`, `pcg.wang_edge_stats`, `pcg.wang_corner_stats`). No existing output moved.

## 0.42.0 (2026-12-19)

`life`: Larger than Life range-r rules (Golly `R5,C0,M1,S34..58,B34..45,NM` form; named bosco, majority, waffle, globe), hexagonal (`B2/S34H`) and von Neumann (`V`) neighbourhoods, Golly RLE read (`--grid x.rle`) and write (`--rle`) (`pcg.life_rle`, `pcg.life_rle_parse`, `pcg.ltl_rule`, `pcg.life_offsets`). No existing output moved.

## 0.41.0 (2026-12-19)

`dialogue` command: seeded NPC conversation graphs with flag conditions; `--stats` walks the node-and-flags state graph to prove every node is reachable, every path ends and no choice tests a flag that nothing sets; `--check` runs the same checks on your own JSON graph; `--range` reports path counts and endings over seeds (`pcg.dialogue`, `pcg.dialogue_stats`, `pcg.dialogue_range`). No existing output moved.

## 0.40.0 (2026-12-19)

`ecosim` command: a predator, prey and grass agent ecosystem with a seeded agent order; `--stats` checks every step against a births-and-deaths ledger and reports the outcome and the oscillation period, and `--range` reports the coexistence rate over seeds (`pcg.ecosim`, `pcg.ecosim_stats`, `pcg.ecosim_range`, `pcg.eco_period`). No existing output moved.

## 0.39.0 (2026-12-19)

`streets --lots`: building lots along every street, each with a `floorplan` whose front door faces the street, checked so no building leaves its lot or block and every door reaches its street (`pcg.street_lots`, `pcg.lots_stats`). The skill description was shortened to fit the 1024-character limit. No existing output moved.

## 0.38.0 (2026-12-19)

`texsynth` command: texture synthesis from a text-grid, PPM or built-in exemplar by image quilting with a minimum-error seam cut or Efros-Leung sampling; `--stats` and `--range` check every cell against its exemplar source and measure window match against a shuffled baseline (`pcg.texsynth`, `pcg.texsynth_quilt`, `pcg.texsynth_efros`, `pcg.texsynth_stats`). No existing output moved.

## 0.37.0 (2026-12-19)

`conlang` command: constructed languages (phoneme inventory, syllable pattern, phonotactic bans, spelling) with a glossed lexicon, place names and person names, checked by an independent syllable parse; `--range` measures how distinct the languages are (`pcg.conlang`, `pcg.conlang_valid`, `pcg.conlang_stats`, `pcg.conlang_cross`). No existing output moved.

## 0.36.0 (2026-12-19)

`history` command: factions on a region graph over N years (settle, war, conquest, alliance, betrayal, split, fall) as a dated chronicle, with `--stats`/`--range` replay checks that no fallen faction acts and every event names live factions (`pcg.history`, `pcg.history_stats`, `pcg.history_text`). No existing output moved.

## 0.35.0 (2026-12-19)

`sokoban` command: box-pushing puzzles by reverse play, each proven solvable by a push-optimal BFS, minimum pushes as difficulty, `--solve` for your own levels, `--range` replay and re-solve check (`pcg.sokoban`, `pcg.soko_solve`, `pcg.sokoban_stats`). No existing output moved.

## 0.34.0 (2026-12-19)

`prefab` grid generator: hand-made room templates with rim door sockets stitched door to door in all rotations, overlap rejected, dead sockets sealed, `--prefabs` file, `--range` connectivity re-check (`pcg.prefab`, `pcg.prefab_stitch`, `pcg.prefab_stats`). No existing output moved.

## 0.33.0 (2026-12-19)

`life` command: Life-like and Generations cellular automata from a rule string (B3/S23, B2/S/C3, named rules), still-life, oscillator and extinction detection, torus option, `--range` rule check (`pcg.life`, `pcg.life_rule`, `pcg.life_step`, `pcg.life_check`). No existing output moved.

## 0.32.0 (2026-12-19)

`autotile` command: blob-47 autotiling bitmask pass over any grid file or generator output, neighbour re-check, tile coverage over seeds, PNG render (`pcg.autotile`, `pcg.autotile_stats`, `pcg.BLOB47`). No existing output moved.

## 0.31.0 (2026-12-19)

`streets` command: Parish-Mueller city road growth with snapping and crossing cuts, a planar graph, blocks from its faces, rule checks over seeds (`pcg.streets`, `pcg.streets_stats`). No existing output moved.

## 0.30.0 (2026-12-19)

`creature` command: body-plan part assembly from a part library, typed sockets each filled or capped, mirrored left/right subtrees, tag clash pairs and a cost budget, rule checks over seeds (`pcg.creature`, `pcg.creature_stats`). No existing output moved.

## 0.29.0 (2026-12-19)

`galaxy` command: spiral-arm star placement with a planetary system per star, Titius-Bode-like orbit ratios, frost line and habitable zone, rule checks over seeds (`pcg.galaxy`, `pcg.star_system`, `pcg.galaxy_stats`). No existing output moved.

## 0.28.0 (2026-12-19)

`quest` command: Doran-Parberry quest grammar with completability checks (`pcg.quest`, `pcg.quest_stats`, `pcg.quest_text`). No existing output moved.

## 0.27.0 (2026-12-19)

`rhythm` command: Euclidean drum rhythms by Bjorklund's algorithm plus a scale-constrained Markov melody as a note list (`pcg.euclid`, `pcg.rhythm`, `pcg.rhythm_stats`). No existing output moved.

## 0.26.0 (2026-12-19)

`floorplan` generator: building interiors by recursive room subdivision with spanning-tree doors, one loop door and a front entrance (`pcg.floorplan`). No existing output moved.

## 0.25.0 (2026-12-19)

`affix` command: items with weighted rarity tiers, affix exclusion groups, prefix and suffix caps, `min_rarity` gates and a value budget per rarity (`pcg.affixes`, `pcg.affix_stats`). No existing output moved.

## 0.24.0 (2026-12-19)

`herringbone` generator: Sean Barrett's herringbone Wang tiles with hash-coloured edges (`pcg.herringbone`). No existing output moved.

## 0.22.0 and 0.23.0 (2026-12-19)

planet.py 0.2.0 and 0.2.1: photoreal planet rendering, 26 archetypes, `ground`, `orbit` and `space` views, `ground --pano` panoramas. pcg.py unchanged.

## 0.21.0 (2026-12-19)

`mission` gains `--valves` (one-way loop returns), `--secrets` (hidden `%` shortcuts that never skip a door), `--length/--locks/--loops` and `--json` (the mission graph). `pcg.mission_plan`, `keylock(g, secrets=False)`. No existing output moved.

## 0.20.0 (2026-12-19)

`roads` command: priority-flood rivers on a heightmap and towns joined by slope-aware A* roads with bridges (`pcg.roads`). No existing output moved.

## 0.19.0 (2026-12-19)

`populate --patrol K` gives each enemy a looped patrol route that keeps clear of checkpoints (`pcg.patrol`). Populate output did not move.

## 0.18.1 (2026-12-19)

Performance pass: `spacecol` and `dla` run much faster with byte-identical output.

## 0.18.0 (2026-12-19)

New `populate` command: enemies, treasure and checkpoints placed by Dijkstra depth from the start, with `--ramp`, `--safe` and `--range` pacing stats. A golden test now pins every grid generator. No seeded output moved.

## 0.17.0 (2026-12-19)

New `mission` generator: a Dormans mission graph built by rewrite rules and embedded on a grid of rooms, with two keyed doors that are true gates. No seeded output of other commands moved.

## 0.16.0 (2026-12-18)

New `cyclic` generator: a Dormans lock-and-key cycle with a one-way valve (`>` or `<`) on a sieve room tree. `keylock` honours valves and `range` reports `valves`. No seeded output of other commands moved.

## 0.15.0 (2026-12-18)

New `lockkey` generator: a lock-and-key dungeon on a sieve room tree with a start, an exit and up to three keyed doors, each a true gate. `range` reports `locks` and `solve_steps` for any grid with `S` and `E`. No seeded output of other commands moved.

## 0.14.0 (2026-12-18)

New `ruin` generator (sieve rooms after three weathering passes) and the `weather` pass in Python, after rhinoc/xprite-phase: exposed walls crumble first, floor never returns to wall, the map stays one region. No seeded output of other commands moved.

## 0.13.0 (2026-12-18)

New `sieve` generator: polyomino room sieving, one blob cut into irregular rooms joined by doors. Works with `range` and `sheet`. No seeded output of other commands moved.

## 0.12.0 (2026-12-18)

New `scripts/planet.py` (needs numpy, scipy and Pillow): whole-planet terrain for eight archetypes (earthlike, superearth, moon, mars, venus, lava, deadworld, europa) with globe renders, map export and a `check` command for physical plausibility. pcg.py unchanged.

## 0.11.0 (2026-12-18)

New `prim` generator: a perfect maze by randomized Prim, bushier than `maze`. Works with `range` and `sheet`. No seeded output of other commands moved.

## 0.10.0 (2026-12-18)

New `rogue` generator: the classic Rogue 3x3 grid of rooms, joined by a spanning tree plus one loop. Works with `range` and `sheet`. No seeded output of other commands moved.

## 0.9.2 (2026-12-18)

`wfc`, `grammar`, `loot` and `markov` now exit with a clean error when their input file is missing or is not valid JSON, instead of a traceback. No seeded output moved.

## 0.9.1 (2026-12-18)

`dmap`, `path` and `keylock` now exit with a clean error when the grid file is missing. No seeded output moved.

## 0.9.0 (2026-12-18)

Added `dmap`: Dijkstra maps with multiple sources, glyph costs, the farthest cell and a flee (safety) map. No seeded output moved.

## 0.8.1 (2026-12-18)

`loot --mode prd` with three or more entries now exits with a clean error instead of a traceback.

## 0.8.0 (2026-12-18)

Added `loot`: weighted drops with independent rolls, a shuffle bag or pseudo-random distribution. No seeded output moved.

## 0.7.0 (2026-12-18)

Added `spacecol`: a space colonization tree. No seeded output moved.

## 0.6.0 (2026-12-18)

Added `dla`: diffusion-limited aggregation. No seeded output moved.

## 0.5.0 (2026-12-18)

Added `maze`: a perfect maze by recursive backtracker. No seeded output moved.

## 0.4.0 (2026-12-18)

Added `range rooms`: graph metrics (rooms, edges, cycles, depth, dead ends, mean degree) over many `rooms` seeds. No seeded output moved.

## 0.3.0 (2026-12-18)

Added `voronoi` (with Lloyd `--relax`), `path` (A* with glyph costs) and `erode --thermal`/`--talus`. No seeded output moved; `thermal_moved` appears only with its flag.

## 0.2.0 (2026-12-18)

Added to `pcg.py`:

- `noise --kind worley` and `--kind simplex`.
- `chunks`, `rooms`, `keylock` and `erode`.
- `range --diversity` and `range --heatmap`.

No seeded output from 0.1.0 moved. The new `range` fields appear only when their flag is given, so 0.1.0 `range` output stays the same.

## 0.1.0 (2026-12-18)

First release: `seed`, `noise` (perlin and value), `poisson`, `cave`, `bsp`, `walk`, `wfc`, `lsys`, `grammar`, `markov`, `connect`, `range`, `sheet` and `determinism`.

## Upgrading

Nothing to change: every earlier command and option works the same in 0.7.0. For this wiki the 0.1.0 commands on these pages were run under both tags: every output matched except the `--version` line.
