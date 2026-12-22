<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `pcg.py` 0.106.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`seed`](#seed) | derive a stable sub-seed |
| [`noise`](#noise) | noise field to PNG + stats |
| [`scatter`](#scatter) | layered rock and plant scatter on a noise terrain (Infinigen-style density masks) |
| [`poisson`](#poisson) | Bridson Poisson-disc points |
| [`cave`](#cave) | cave grid |
| [`bsp`](#bsp) | bsp grid |
| [`walk`](#walk) | walk grid |
| [`maze`](#maze) | maze grid |
| [`prim`](#prim) | prim grid |
| [`dla`](#dla) | dla grid |
| [`spacecol`](#spacecol) | spacecol grid |
| [`rogue`](#rogue) | rogue grid |
| [`sieve`](#sieve) | sieve grid |
| [`ruin`](#ruin) | ruin grid |
| [`lockkey`](#lockkey) | lockkey grid |
| [`cyclic`](#cyclic) | cyclic grid |
| [`mission`](#mission) | mission grid |
| [`herringbone`](#herringbone) | herringbone grid |
| [`floorplan`](#floorplan) | floorplan grid |
| [`prefab`](#prefab) | prefab grid |
| [`wfc`](#wfc) | simple tiled WFC |
| [`lsys`](#lsys) | expand an L-system |
| [`grammar`](#grammar) | expand a Tracery-style grammar |
| [`markov`](#markov) | names from a word list |
| [`loot`](#loot) | weighted loot rolls (roll, bag or prd) with counts and droughts |
| [`pieces`](#pieces) | Tetris-style piece randomizers (random, nes, 7-bag, 14-bag, TGM history) with drought/flood stats |
| [`constellation`](#constellation) | star map: magnitude power law, MST/relative-neighbourhood constellation figures, Markov names, myth blurbs |
| [`ship`](#ship) | ship/vehicle deck plan: mirror-symmetric hull from a half-width profile, spine corridor, rooms packed along both sides with doors onto the spine, engine aft and bridge at the bow, airlock; checked sealed and connected; --wreck shears, holes, scatters debris and jams doors, then digs the bridge free |
| [`cards`](#cards) | card/deck generator: cards priced against a mana budget (vanilla 2c+1 curve, keyword and effect point costs, rarity premium), curve-targeted deck building, balance stats and an opening-hand Monte Carlo |
| [`cocktail`](#cocktail) | cocktail recipe grammar: family ratio templates, ingredient roles picked by flavour affinity with clash rules, ABV/sugar/acid balance bands after dilution, grammar names |
| [`crossword`](#crossword) | crossword fill: 180-degree symmetric blocks, backtracking fill from a bundled word list with most-constrained-slot and forward checking, fill- quality stats |
| [`racetrack`](#racetrack) | closed racing circuit: perturbed convex hull, Catmull-Rom spline, no self- crossing, corner/curvature stats |
| [`golf`](#golf) | golf hole or course: spline fairway with doglegs, bunkers, water, trees; par from yardage; green reachable in regulation by a shot graph |
| [`platform`](#platform) | Spelunky-style platformer level: room-grid solution path, random chunks, jump-reachability check and repair |
| [`rhythm`](#rhythm) | Euclidean drum rhythms + scale-constrained Markov melody as a note list |
| [`chords`](#chords) | functional-harmony chord progression (Markov over Roman numerals) voiced SATB with voice-leading checks |
| [`sfx`](#sfx) | seeded sfxr-style one-shot sound effect (coin, jump, laser, explosion, powerup, hit, blip); --wav renders it |
| [`melody`](#melody) | lead melody over a chords progression (chord tones on strong beats, arch contour, cadence); --song layers chords+drums+melody |
| [`quest`](#quest) | Doran-Parberry quest: motivation -> strategy -> recursive action tree, all leaves atomic |
| [`creature`](#creature) | creature part assembly: body plan tree, typed sockets filled or capped, mirrored limbs, part budget |
| [`galaxy`](#galaxy) | spiral-arm galaxy, each star with planets: Titius-Bode-like orbits, frost line, habitable zone |
| [`streets`](#streets) | city street network: Parish-Mueller road growth, snapping, planar graph, blocks from faces |
| [`affix`](#affix) | items with rarity tiers and affixes: exclusion groups, weighted rolls, value budget |
| [`texsynth`](#texsynth) | texture synthesis from an exemplar: image quilting (min-error cut) or Efros-Leung sampling, checked by window match |
| [`verse`](#verse) | poems in meter and rhyme: couplet, quatrain, trochaic, limerick, sonnet, haiku from a stress-and-rhyme lexicon, re-scanned by an independent checker |
| [`conlang`](#conlang) | constructed language: phoneme inventory, syllable structure, bans, spelling; lexicon, place and person names checked against the phonotactics |
| [`history`](#history) | faction history: wars, alliances, splits and falls on a region graph, as a dated chronicle checked by replay |
| [`saga`](#saga) | history + conlang + quest: a chronicle with every region, faction and ruler named in one language, and quest hooks from its open threads |
| [`dialogue`](#dialogue) | branching NPC conversation graph with flag conditions, checked by a state- graph walk: every node reachable, every path ends, no unset flag tested |
| [`ecosim`](#ecosim) | predator/prey/grass agent ecosystem on a torus: population series checked by ledger, coexistence and oscillation over seeds |
| [`forest`](#forest) | forest gap model with light competition: pioneers then shade-tolerant succession, checked by ledger and light re-count |
| [`sokoban`](#sokoban) | Sokoban puzzles by reverse play, each proven solvable by a push-optimal BFS; min pushes = difficulty |
| [`nonogram`](#nonogram) | nonogram (picross) puzzles: picture -> clues, repaired until line solving alone finds it, uniqueness re-checked by search |
| [`kakuro`](#kakuro) | kakuro (cross sums) puzzles: layout -> digits -> run sums, repaired until the search finds exactly one filling |
| [`slitherlink`](#slitherlink) | slitherlink loop puzzles: grown region -> boundary loop -> cell counts, clues removed while the search finds exactly one loop |
| [`polymaze`](#polymaze) | mazes on hex, polar (circular) or square cell graphs (backtracker, Prim, Wilson) with perfect/solvable checks and SVG |
| [`minesweeper`](#minesweeper) | minesweeper boards a logic solver clears from the first click without guessing (mines repaired off stuck frontiers) |
| [`starbattle`](#starbattle) | star battle puzzles: star layout -> grown regions, repaired until the search finds exactly one placement |
| [`hashi`](#hashi) | hashi (bridges) puzzles: grown island network -> bridge totals, kept when the search finds exactly one bridging |
| [`life`](#life) | Life-like and Generations cellular automata from a rule string (B3/S23, B2/S/C3), period detection |
| [`dress`](#dress) | dungeon furniture dressing by room role: tables, torches, chests, rubble on any dungeon grid, never blocking a path |
| [`autotile`](#autotile) | blob-47 autotiling bitmask pass over a grid: tile index per cell, coverage of the 47 set |
| [`connect`](#connect) | connectivity / path check on a grid file |
| [`range`](#range) | expressive range over seeds |
| [`sheet`](#sheet) | contact sheet PNG over seeds |
| [`chunks`](#chunks) | noise made in shuffled chunks must equal the whole field |
| [`rooms`](#rooms) | Poisson rooms, Delaunay, MST plus loops |
| [`keylock`](#keylock) | solvability of a key-and-door grid (BFS over cell and keys) |
| [`erode`](#erode) | hydraulic (droplet) erosion of an fBm heightmap |
| [`voronoi`](#voronoi) | Voronoi regions, optional Lloyd relaxation |
| [`path`](#path) | A\* least-cost path on a grid file with glyph costs |
| [`dmap`](#dmap) | Dijkstra map: distance from sources, farthest cell, flee map |
| [`populate`](#populate) | place enemies, treasure and checkpoints by Dijkstra depth from S |
| [`roads`](#roads) | rivers by flow accumulation, towns joined by slope-aware A\* roads with bridges |
| [`determinism`](#determinism) | run a pcg.py command twice and compare |

## Options for every command

```text
usage: pcg.py [-h] [--version]
              {seed,noise,scatter,poisson,cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab,wfc,lsys,grammar,markov,loot,pieces,constellation,ship,cards,cocktail,crossword,racetrack,golf,platform,rhythm,chords,sfx,melody,quest,creature,galaxy,streets,affix,texsynth,verse,conlang,history,saga,dialogue,ecosim,forest,sokoban,nonogram,kakuro,slitherlink,polymaze,minesweeper,starbattle,hashi,life,dress,autotile,connect,range,sheet,chunks,rooms,keylock,erode,voronoi,path,dmap,populate,roads,determinism} ...

pcg.py: procwright's standard-library procedural generation toolkit.

Every generator is seeded and deterministic: the same command, seed and version
give byte-identical output on every OS and Python 3.9+. Integer decisions,
stable hashes (blake2b), no built-in hash(), no global random.
Layered scatter (scatter): harvest id infinigen-scatter, https://arxiv.org/abs/2306.09310 (Infinigen, BSD-3), method only, 2026-12-19.

Commands (run `pcg.py <cmd> -h`):
  seed      derive a stable sub-seed from a master seed and labels
  noise     value/perlin/worley/simplex noise, fBm, ridged, domain warp -> PNG/PGM + stats
  poisson   Bridson Poisson-disc points -> JSON, with a spacing check
  scatter   layered rocks and plants: density = noise x slope x altitude masks, clearance, camera culling
  cave      cellular-automata cave grid
  bsp       BSP rooms-and-corridors dungeon grid
  walk      drunkard-walk grid
  wfc       simple tiled wave function collapse from a JSON tileset
  lsys      expand an L-system; optional turtle SVG
  grammar   expand a Tracery-style JSON grammar
  markov    names from a word list (order-n Markov) with a novelty filter
  rhythm    Euclidean (Bjorklund) drum rhythms + scale-constrained Markov melody -> note list
  quest     Doran-Parberry quest grammar: NPC motivation -> strategy -> action tree, with completability checks
  creature  body-plan part assembly: typed sockets filled or capped, mirrored limbs, part budget
  streets   city road network: Parish-Mueller growth with snapping, planar graph, blocks from faces;
            --lots puts a floorplan building on every street lot, door facing the street
  galaxy    spiral-arm star placement + per-star planetary systems (orbit ratios, frost line, habitable zone)
  loot      weighted loot rolls: independent, shuffle bag or pseudo-random distribution
  pieces    Tetris piece randomizers (7-bag, 14-bag, NES, TGM history) with drought and flood stats
  platform  Spelunky-style side-view level: solution path through a room grid, chunked rooms, jump-reachability check
  connect   connectivity and start-exit path check on a grid file
  range     expressive range: metrics over many seeds -> CSV + histograms
  sheet     contact sheet PNG of a grid generator over many seeds
  chunks    noise built in shuffled chunks must match the whole field
  rooms     Poisson rooms, Delaunay, minimum spanning tree plus loops -> JSON
  keylock   key-and-door solvability (BFS over cell and keys held)
  erode     droplet hydraulic erosion of an fBm heightmap -> PNG
  determinism  run a pcg.py command twice and compare output hashes

positional arguments:
  {seed,noise,scatter,poisson,cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab,wfc,lsys,grammar,markov,loot,pieces,constellation,ship,cards,cocktail,crossword,racetrack,golf,platform,rhythm,chords,sfx,melody,quest,creature,galaxy,streets,affix,texsynth,verse,conlang,history,saga,dialogue,ecosim,forest,sokoban,nonogram,kakuro,slitherlink,polymaze,minesweeper,starbattle,hashi,life,dress,autotile,connect,range,sheet,chunks,rooms,keylock,erode,voronoi,path,dmap,populate,roads,determinism}
    seed                derive a stable sub-seed
    noise               noise field to PNG + stats
    scatter             layered rock and plant scatter on a noise terrain (Infinigen-style density
                        masks)
    poisson             Bridson Poisson-disc points
    cave                cave grid
    bsp                 bsp grid
    walk                walk grid
    maze                maze grid
    prim                prim grid
    dla                 dla grid
    spacecol            spacecol grid
    rogue               rogue grid
    sieve               sieve grid
    ruin                ruin grid
    lockkey             lockkey grid
    cyclic              cyclic grid
    mission             mission grid
    herringbone         herringbone grid
    floorplan           floorplan grid
    prefab              prefab grid
    wfc                 simple tiled WFC
    lsys                expand an L-system
    grammar             expand a Tracery-style grammar
    markov              names from a word list
    loot                weighted loot rolls (roll, bag or prd) with counts and droughts
    pieces              Tetris-style piece randomizers (random, nes, 7-bag, 14-bag, TGM history)
                        with drought/flood stats
    constellation       star map: magnitude power law, MST/relative-neighbourhood constellation
                        figures, Markov names, myth blurbs
    ship                ship/vehicle deck plan: mirror-symmetric hull from a half-width profile,
                        spine corridor, rooms packed along both sides with doors onto the spine,
                        engine aft and bridge at the bow, airlock; checked sealed and connected;
                        --wreck shears, holes, scatters debris and jams doors, then digs the
                        bridge free
    cards               card/deck generator: cards priced against a mana budget (vanilla 2c+1
                        curve, keyword and effect point costs, rarity premium), curve-targeted
                        deck building, balance stats and an opening-hand Monte Carlo
    cocktail            cocktail recipe grammar: family ratio templates, ingredient roles picked
                        by flavour affinity with clash rules, ABV/sugar/acid balance bands after
                        dilution, grammar names
    crossword           crossword fill: 180-degree symmetric blocks, backtracking fill from a
                        bundled word list with most-constrained-slot and forward checking, fill-
                        quality stats
    racetrack           closed racing circuit: perturbed convex hull, Catmull-Rom spline, no self-
                        crossing, corner/curvature stats
    golf                golf hole or course: spline fairway with doglegs, bunkers, water, trees;
                        par from yardage; green reachable in regulation by a shot graph
    platform            Spelunky-style platformer level: room-grid solution path, random chunks,
                        jump-reachability check and repair
    rhythm              Euclidean drum rhythms + scale-constrained Markov melody as a note list
    chords              functional-harmony chord progression (Markov over Roman numerals) voiced
                        SATB with voice-leading checks
    sfx                 seeded sfxr-style one-shot sound effect (coin, jump, laser, explosion,
                        powerup, hit, blip); --wav renders it
    melody              lead melody over a chords progression (chord tones on strong beats, arch
                        contour, cadence); --song layers chords+drums+melody
    quest               Doran-Parberry quest: motivation -> strategy -> recursive action tree, all
                        leaves atomic
    creature            creature part assembly: body plan tree, typed sockets filled or capped,
                        mirrored limbs, part budget
    galaxy              spiral-arm galaxy, each star with planets: Titius-Bode-like orbits, frost
                        line, habitable zone
    streets             city street network: Parish-Mueller road growth, snapping, planar graph,
                        blocks from faces
    affix               items with rarity tiers and affixes: exclusion groups, weighted rolls,
                        value budget
    texsynth            texture synthesis from an exemplar: image quilting (min-error cut) or
                        Efros-Leung sampling, checked by window match
    verse               poems in meter and rhyme: couplet, quatrain, trochaic, limerick, sonnet,
                        haiku from a stress-and-rhyme lexicon, re-scanned by an independent
                        checker
    conlang             constructed language: phoneme inventory, syllable structure, bans,
                        spelling; lexicon, place and person names checked against the phonotactics
    history             faction history: wars, alliances, splits and falls on a region graph, as a
                        dated chronicle checked by replay
    saga                history + conlang + quest: a chronicle with every region, faction and
                        ruler named in one language, and quest hooks from its open threads
    dialogue            branching NPC conversation graph with flag conditions, checked by a state-
                        graph walk: every node reachable, every path ends, no unset flag tested
    ecosim              predator/prey/grass agent ecosystem on a torus: population series checked
                        by ledger, coexistence and oscillation over seeds
    forest              forest gap model with light competition: pioneers then shade-tolerant
                        succession, checked by ledger and light re-count
    sokoban             Sokoban puzzles by reverse play, each proven solvable by a push-optimal
                        BFS; min pushes = difficulty
    nonogram            nonogram (picross) puzzles: picture -> clues, repaired until line solving
                        alone finds it, uniqueness re-checked by search
    kakuro              kakuro (cross sums) puzzles: layout -> digits -> run sums, repaired until
                        the search finds exactly one filling
    slitherlink         slitherlink loop puzzles: grown region -> boundary loop -> cell counts,
                        clues removed while the search finds exactly one loop
    polymaze            mazes on hex, polar (circular) or square cell graphs (backtracker, Prim,
                        Wilson) with perfect/solvable checks and SVG
    minesweeper         minesweeper boards a logic solver clears from the first click without
                        guessing (mines repaired off stuck frontiers)
    starbattle          star battle puzzles: star layout -> grown regions, repaired until the
                        search finds exactly one placement
    hashi               hashi (bridges) puzzles: grown island network -> bridge totals, kept when
                        the search finds exactly one bridging
    life                Life-like and Generations cellular automata from a rule string (B3/S23,
                        B2/S/C3), period detection
    dress               dungeon furniture dressing by room role: tables, torches, chests, rubble
                        on any dungeon grid, never blocking a path
    autotile            blob-47 autotiling bitmask pass over a grid: tile index per cell, coverage
                        of the 47 set
    connect             connectivity / path check on a grid file
    range               expressive range over seeds
    sheet               contact sheet PNG over seeds
    chunks              noise made in shuffled chunks must equal the whole field
    rooms               Poisson rooms, Delaunay, MST plus loops
    keylock             solvability of a key-and-door grid (BFS over cell and keys)
    erode               hydraulic (droplet) erosion of an fBm heightmap
    voronoi             Voronoi regions, optional Lloyd relaxation
    path                A* least-cost path on a grid file with glyph costs
    dmap                Dijkstra map: distance from sources, farthest cell, flee map
    populate            place enemies, treasure and checkpoints by Dijkstra depth from S
    roads               rivers by flow accumulation, towns joined by slope-aware A* roads with
                        bridges
    determinism         run a pcg.py command twice and compare

options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
```

## seed

Derive a stable sub-seed

<details><summary>Usage and options</summary>

```text
usage: pcg.py seed [-h] parts [parts ...]

positional arguments:
  parts

options:
  -h, --help  show this help message and exit
```

</details>

## noise

Noise field to PNG + stats

<details><summary>Usage and options</summary>

```text
usage: pcg.py noise [-h] [--seed SEED] [--kind {perlin,value,worley,simplex}] [--width WIDTH]
                    [--height HEIGHT] [--scale SCALE] [--octaves OCTAVES]
                    [--lacunarity LACUNARITY] [--gain GAIN] [--ridged] [--warp WARP] [--out OUT]

options:
  -h, --help            show this help message and exit
  --seed SEED
  --kind {perlin,value,worley,simplex}
  --width WIDTH
  --height HEIGHT
  --scale SCALE
  --octaves OCTAVES
  --lacunarity LACUNARITY
  --gain GAIN
  --ridged
  --warp WARP           domain-warp strength (try 0.5-2; above 3 it turns to static)
  --out OUT
```

</details>

## scatter

Layered rock and plant scatter on a noise terrain (Infinigen-style density masks)

<details><summary>Usage and options</summary>

```text
usage: pcg.py scatter [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--camera CAMERA]
                      [--view VIEW] [--fov FOV] [--png PNG] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --camera CAMERA  x,y,heading_deg: drop what the camera cannot see
  --view VIEW      view distance with --camera
  --fov FOV        field of view in degrees with --camera
  --png PNG
  --out OUT
```

</details>

## poisson

Bridson Poisson-disc points

<details><summary>Usage and options</summary>

```text
usage: pcg.py poisson [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--radius RADIUS]
                      [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --radius RADIUS
  --out OUT
```

</details>

## cave

Cave grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py cave [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## bsp

Bsp grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py bsp [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## walk

Walk grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py walk [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## maze

Maze grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py maze [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## prim

Prim grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py prim [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## dla

Dla grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py dla [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## spacecol

Spacecol grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py spacecol [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## rogue

Rogue grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py rogue [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## sieve

Sieve grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py sieve [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## ruin

Ruin grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py ruin [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## lockkey

Lockkey grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py lockkey [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## cyclic

Cyclic grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py cyclic [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## mission

Mission grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py mission [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]
                      [--length LENGTH] [--locks LOCKS] [--loops LOOPS] [--valves VALVES]
                      [--secrets SECRETS] [--json]

options:
  -h, --help         show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
  --length LENGTH
  --locks LOCKS
  --loops LOOPS
  --valves VALVES    one-way valves on loop side paths
  --secrets SECRETS  hidden shortcuts % inside a lock region
  --json             print the mission graph and grid as JSON
```

</details>

## herringbone

Herringbone grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py herringbone [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## floorplan

Floorplan grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py floorplan [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
```

</details>

## prefab

Prefab grid

<details><summary>Usage and options</summary>

```text
usage: pcg.py prefab [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--out OUT]
                     [--prefabs PREFABS] [--rooms ROOMS] [--stats] [--range RANGE]

options:
  -h, --help         show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --out OUT
  --prefabs PREFABS  text file of room templates separated by blank lines; + on the rim = door
                     socket
  --rooms ROOMS      stop after this many rooms
  --stats            print the stitch checks as JSON
  --range RANGE      checks over seeds 1..N
```

</details>

## wfc

Simple tiled WFC

<details><summary>Usage and options</summary>

```text
usage: pcg.py wfc [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--restarts RESTARTS]
                  [--out OUT]
                  tileset

positional arguments:
  tileset

options:
  -h, --help           show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --restarts RESTARTS
  --out OUT
```

</details>

## lsys

Expand an L-system

<details><summary>Usage and options</summary>

```text
usage: pcg.py lsys [-h] --axiom AXIOM --rules RULES [-n N] [--seed SEED] [--angle ANGLE]
                   [--svg SVG]

options:
  -h, --help     show this help message and exit
  --axiom AXIOM
  --rules RULES  JSON, e.g. {"F":"F[+F]F[-F]F"}
  -n N
  --seed SEED
  --angle ANGLE
  --svg SVG
```

</details>

## grammar

Expand a Tracery-style grammar

<details><summary>Usage and options</summary>

```text
usage: pcg.py grammar [-h] [--origin ORIGIN] [--seed SEED] [-n N] [--lint] file

positional arguments:
  file

options:
  -h, --help       show this help message and exit
  --origin ORIGIN
  --seed SEED
  -n N
  --lint
```

</details>

## markov

Names from a word list

<details><summary>Usage and options</summary>

```text
usage: pcg.py markov [-h] [--seed SEED] [-n N] [--order ORDER] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --seed SEED
  -n N
  --order ORDER
```

</details>

## loot

Weighted loot rolls (roll, bag or prd) with counts and droughts

<details><summary>Usage and options</summary>

```text
usage: pcg.py loot [-h] [--seed SEED] [-n N] [--mode {roll,bag,prd}] [--stats] file

positional arguments:
  file                  JSON {item: integer weight}

options:
  -h, --help            show this help message and exit
  --seed SEED
  -n N
  --mode {roll,bag,prd}
  --stats               print counts and longest droughts only
```

</details>

## pieces

Tetris-style piece randomizers (random, nes, 7-bag, 14-bag, TGM history) with drought/flood stats

<details><summary>Usage and options</summary>

```text
usage: pcg.py pieces [-h] [--seed SEED] [-n N] [--mode {random,nes,bag7,bag14,tgm1,tgm2,tgm3}]
                     [--stats] [--compare COMPARE]

options:
  -h, --help            show this help message and exit
  --seed SEED
  -n N
  --mode {random,nes,bag7,bag14,tgm1,tgm2,tgm3}
  --stats               stats only, no sequence
  --compare COMPARE     compare every mode over seeds 1..N
```

</details>

## constellation

Star map: magnitude power law, MST/relative-neighbourhood constellation figures, Markov names, myth blurbs

<details><summary>Usage and options</summary>

```text
usage: pcg.py constellation [-h] [--seed SEED] [--size SIZE] [--stars STARS] [--limit LIMIT]
                            [--slope SLOPE] [--cut CUT] [--max-size MAX_SIZE] [--json] [--stats]
                            [--range RANGE]

options:
  -h, --help           show this help message and exit
  --seed SEED
  --size SIZE          sky box WxH
  --stars STARS
  --limit LIMIT        stars brighter than this magnitude form figures
  --slope SLOPE        log10 N(<m) slope; 0.6 is a uniform star field
  --cut CUT            drop MST edges longer than this x the median
  --max-size MAX_SIZE
  --json               print stars and constellations
  --stats              stats only
  --range RANGE        expressive range over seeds 1..N
```

</details>

## ship

Ship/vehicle deck plan: mirror-symmetric hull from a half-width profile, spine corridor, rooms packed along both sides with doors onto the spine, engine aft and bridge at the bow, airlock; checked sealed and connected; --wreck shears, holes, scatters debris and jams doors, then digs the bridge free

<details><summary>Usage and options</summary>

```text
usage: pcg.py ship [-h] [--seed SEED] [--kind KIND] [--wreck] [--check CHECK] [--json] [--stats]
                   [--range RANGE]

options:
  -h, --help     show this help message and exit
  --seed SEED
  --kind KIND    freighter, warship or yacht; default picks one
  --wreck        apply the damage pass
  --check CHECK  re-check a ship JSON file ({grid:[...], wreck:null|{...}})
  --json
  --stats        stats only
  --range RANGE  expressive range over seeds 1..N
```

</details>

## cards

Card/deck generator: cards priced against a mana budget (vanilla 2c+1 curve, keyword and effect point costs, rarity premium), curve-targeted deck building, balance stats and an opening-hand Monte Carlo

<details><summary>Usage and options</summary>

```text
usage: pcg.py cards [-h] [--seed SEED] [--pool POOL] [--archetype ARCHETYPE] [--size SIZE]
                    [--sims SIMS] [--card] [--check CHECK] [--json] [--stats] [--range RANGE]

options:
  -h, --help            show this help message and exit
  --seed SEED
  --pool POOL           cards in the generated pool
  --archetype ARCHETYPE
                        aggro, midrange or control
  --size SIZE
  --sims SIMS
  --card                print one card for --seed instead of a deck
  --check CHECK         re-check a card JSON file or a deck JSON file ({cards:[...]})
  --json
  --stats               stats only
  --range RANGE         expressive range over seeds 1..N
```

</details>

## cocktail

Cocktail recipe grammar: family ratio templates, ingredient roles picked by flavour affinity with clash rules, ABV/sugar/acid balance bands after dilution, grammar names

<details><summary>Usage and options</summary>

```text
usage: pcg.py cocktail [-h] [--seed SEED] [--family FAMILY] [--tries TRIES] [--check CHECK]
                       [--json] [--stats] [--range RANGE]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --family FAMILY  sour, daisy, stirred, old fashioned, highball, spritz, flip, bitter stirred;
                   default picks one
  --tries TRIES
  --check CHECK    re-check a recipe JSON file ({family, ingredients:[{name, oz}]})
  --json
  --stats          stats only
  --range RANGE    expressive range over seeds 1..N
```

</details>

## crossword

Crossword fill: 180-degree symmetric blocks, backtracking fill from a bundled word list with most-constrained-slot and forward checking, fill- quality stats

<details><summary>Usage and options</summary>

```text
usage: pcg.py crossword [-h] [--seed SEED] [--size SIZE] [--min-len MIN_LEN] [--max-len MAX_LEN]
                        [--extra EXTRA] [--tries TRIES] [--nodes NODES] [--words WORDS]
                        [--only-words] [--check CHECK] [--json] [--stats] [--range RANGE]

options:
  -h, --help         show this help message and exit
  --seed SEED
  --size SIZE
  --min-len MIN_LEN
  --max-len MAX_LEN  longest entry; the bundled list stops at 5
  --extra EXTRA      extra symmetric block pairs beyond those needed
  --tries TRIES
  --nodes NODES      search node budget per block pattern
  --words WORDS      word list file: one word per line, optional tier 1 or 2 after it; added to
                     the bundled list
  --only-words       use --words alone, not the bundled list
  --check CHECK      re-check a filled grid file (rows, # for blocks) against the word list
  --json
  --stats            stats only
  --range RANGE      expressive range over seeds 1..N
```

</details>

## racetrack

Closed racing circuit: perturbed convex hull, Catmull-Rom spline, no self- crossing, corner/curvature stats

<details><summary>Usage and options</summary>

```text
usage: pcg.py racetrack [-h] [--seed SEED] [--size SIZE] [--points POINTS] [--rough ROUGH]
                        [--min-dist MIN_DIST] [--max-turn MAX_TURN] [--json] [--stats]
                        [--range RANGE]

options:
  -h, --help           show this help message and exit
  --seed SEED
  --size SIZE          box WxH
  --points POINTS
  --rough ROUGH        midpoint displacement as a share of hull edge length
  --min-dist MIN_DIST
  --max-turn MAX_TURN  ease control corners turning more than this (degrees)
  --json               print control points and path
  --stats              stats only
  --range RANGE        expressive range over seeds 1..N
```

</details>

## golf

Golf hole or course: spline fairway with doglegs, bunkers, water, trees; par from yardage; green reachable in regulation by a shot graph

<details><summary>Usage and options</summary>

```text
usage: pcg.py golf [-h] [--seed SEED] [--par {0,3,4,5}] [--width WIDTH] [--holes HOLES] [--json]
                   [--stats] [--range RANGE]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --par {0,3,4,5}  0 rolls 3/4/5 at 2:5:2
  --width WIDTH    grid columns (10 yards each)
  --holes HOLES    a course of N holes (par 72 mix for 18)
  --json           print the grid and control points
  --stats          stats only
  --range RANGE    expressive range over seeds 1..N
```

</details>

## platform

Spelunky-style platformer level: room-grid solution path, random chunks, jump-reachability check and repair

<details><summary>Usage and options</summary>

```text
usage: pcg.py platform [-h] [--seed SEED] [--rooms ROOMS] [--room ROOM] [--jump JUMP]
                       [--reach REACH] [--chunks CHUNKS] [--stats] [--json] [--range RANGE]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --rooms ROOMS    room grid WxH
  --room ROOM      room size in tiles WxH
  --jump JUMP      jump height in tiles
  --reach REACH    cells across at jump height
  --chunks CHUNKS  max chunks per room
  --stats          print the re-check JSON after the level
  --json           level, path and stats as JSON
  --range RANGE    re-check seeds 1..N and summarise
```

</details>

## rhythm

Euclidean drum rhythms + scale-constrained Markov melody as a note list

<details><summary>Usage and options</summary>

```text
usage: pcg.py rhythm [-h] [--seed SEED] [--steps STEPS] [--bars BARS] [--voices VOICES]
                     [--scale SCALE] [--root ROOT] [--low LOW] [--high HIGH] [--hits HITS]
                     [--range N] [--wav PATH] [--mp4 PATH] [--bpm BPM] [--mid PATH]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --steps STEPS    steps per bar
  --bars BARS
  --voices VOICES  name:hits[:rotation],...
  --scale SCALE    blues|dorian|harmonic|major|minor|minpent|mixolydian|pentatonic|phrygian
  --root ROOT      tonic MIDI note (57 = A3)
  --low LOW
  --high HIGH
  --hits HITS      melody onsets per bar (default: seeded)
  --range N        stats over seeds 1..N instead of one rhythm
  --wav PATH       also render the drums and melody to a 16-bit mono WAV
  --mp4 PATH       also write an H.264+AAC MP4 whose video lights each part as it plays
                   (avclip.py, needs ffmpeg)
  --bpm BPM
  --mid PATH       also write the drums (GM, channel 10) and melody as a type 1 MIDI file
```

</details>

## chords

Functional-harmony chord progression (Markov over Roman numerals) voiced SATB with voice-leading checks

<details><summary>Usage and options</summary>

```text
usage: pcg.py chords [-h] [--seed SEED] [--length LENGTH] [--key KEY] [--minor]
                     [--cadence CADENCE] [--range N] [--wav PATH] [--mp4 PATH] [--bpm BPM]
                     [--mid PATH]

options:
  -h, --help         show this help message and exit
  --seed SEED
  --length LENGTH
  --key KEY          C C# D D# E F F# G G# A A# B
  --minor
  --cadence CADENCE  authentic|deceptive|half|plagal
  --range N          stats over seeds 1..N instead of one progression
  --wav PATH         also render the SATB chords to a 16-bit mono WAV
  --mp4 PATH         also write an H.264+AAC MP4 whose video lights each part as it plays
                     (avclip.py, needs ffmpeg)
  --bpm BPM
  --mid PATH         also write the SATB voices as a type 1 MIDI file (one track per voice)
```

</details>

## sfx

Seeded sfxr-style one-shot sound effect (coin, jump, laser, explosion, powerup, hit, blip); --wav renders it

<details><summary>Usage and options</summary>

```text
usage: pcg.py sfx [-h] [--seed SEED] [--preset PRESET] [--mutate MUTATE] [--range N] [--wav PATH]
                  [--mp4 PATH] [--chip NAME]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --preset PRESET  coin|jump|laser|explosion|powerup|hit|blip|select|hurt|teleport
  --mutate MUTATE  0..1: widen every preset range (0 = stay in the preset)
  --range N        stats over seeds 1..N instead of one sound
  --wav PATH       render the sound to a 16-bit mono WAV
  --mp4 PATH       also write an H.264+AAC MP4 whose video lights each part as it plays
                   (avclip.py, needs ffmpeg)
  --chip NAME      obey a chip's limits (NES: 2A03 2 pulse, triangle, noise; GB: DMG 2 pulse,
                   4-bit wave RAM, noise LFSR; SNES: S-DSP 8 BRR voices, ADSR, noise, echo+FIR;
                   GEN: YM2612 6 FM channels x 4 operators, 8 algorithms + SN76489 3 squares and
                   noise; SID: C64 3 voices, ADSR, ring mod, sync, filter; APPLE2: 1-bit speaker,
                   counted delay loops, pulse-width volume, two-voice duet; PCSPK: 8253 PIT
                   channel 2 square, PWM sample playback; OPL2: AdLib YM3812 9 channels x 2-op FM,
                   4 waveforms, rhythm mode; SB: Sound Blaster OPL2 FM + one 8-bit PCM DAC (time
                   constant, 64 KB DMA); PAULA: Amiga 4 DMA 8-bit sample channels, period >= 124,
                   volume 0..64, hard stereo, LED filter; 60 Hz driver frames, 50 Hz on PAULA) and
                   render through its channel model and mixer; adds preset jingle
                   (scripts/chip.py)
```

</details>

## melody

Lead melody over a chords progression (chord tones on strong beats, arch contour, cadence); --song layers chords+drums+melody

<details><summary>Usage and options</summary>

```text
usage: pcg.py melody [-h] [--seed SEED] [--length LENGTH] [--key KEY] [--minor]
                     [--cadence CADENCE] [--low LOW] [--high HIGH] [--density DENSITY] [--range N]
                     [--wav PATH] [--song PATH] [--mp4 PATH] [--voices VOICES] [--bpm BPM]
                     [--mid PATH]

options:
  -h, --help         show this help message and exit
  --seed SEED
  --length LENGTH    chords (bars)
  --key KEY          C C# D D# E F F# G G# A A# B
  --minor
  --cadence CADENCE  authentic|deceptive|half|plagal
  --low LOW
  --high HIGH
  --density DENSITY  0.25-2: higher = more short notes
  --range N          stats over seeds 1..N instead of one melody
  --wav PATH         render the melody alone to a 16-bit mono WAV
  --song PATH        render chords + bass + drums + melody as one WAV
  --mp4 PATH         also write an H.264+AAC MP4 whose video lights each part as it plays
                     (avclip.py, needs ffmpeg)
  --voices VOICES    drums for --song, name:hits[:rotation],...
  --bpm BPM
  --mid PATH         also write a type 1 MIDI file: the melody, or with --song chords + bass +
                     drums + melody
```

</details>

## quest

Doran-Parberry quest: motivation -> strategy -> recursive action tree, all leaves atomic

<details><summary>Usage and options</summary>

```text
usage: pcg.py quest [-h] [--seed SEED] [--depth DEPTH] [--motivation MOTIVATION] [--json]
                    [--range N]

options:
  -h, --help            show this help message and exit
  --seed SEED
  --depth DEPTH         recursion bound; deeper nonterminals take their atomic base rule
  --motivation MOTIVATION
                        ability|comfort|conquest|equipment|knowledge|protection|reputation|serenit
                        y|wealth (default: seeded)
  --json                print the tree and stats as JSON
  --range N             stats over seeds 1..N instead of one quest
```

</details>

## creature

Creature part assembly: body plan tree, typed sockets filled or capped, mirrored limbs, part budget

<details><summary>Usage and options</summary>

```text
usage: pcg.py creature [-h] [--seed SEED] [--parts PARTS] [--budget BUDGET] [--depth DEPTH]
                       [--json] [--range N]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --parts PARTS    part library JSON (default: built-in; see examples/creature_parts.json)
  --budget BUDGET
  --depth DEPTH
  --json           print the node list as JSON
  --range N        rule checks and variety over seeds 1..N
```

</details>

## galaxy

Spiral-arm galaxy, each star with planets: Titius-Bode-like orbits, frost line, habitable zone

<details><summary>Usage and options</summary>

```text
usage: pcg.py galaxy [-h] [--seed SEED] [--stars STARS] [--arms ARMS] [--system ID] [--out OUT]
                     [--json] [--range N]

options:
  -h, --help     show this help message and exit
  --seed SEED
  --stars STARS
  --arms ARMS
  --system ID    print one star's system only (same as inside the galaxy)
  --out OUT      write a top-down star map PNG
  --json         print the whole galaxy as JSON
  --range N      stats over seeds 1..N instead of one galaxy
```

</details>

## streets

City street network: Parish-Mueller road growth, snapping, planar graph, blocks from faces

<details><summary>Usage and options</summary>

```text
usage: pcg.py streets [-h] [--seed SEED] [--segments SEGMENTS] [--size SIZE] [--branch BRANCH]
                      [--out OUT] [--json] [--range N] [--field {grid,radial,mix}] [--lots]

options:
  -h, --help            show this help message and exit
  --seed SEED
  --segments SEGMENTS
  --size SIZE
  --branch BRANCH       percent chance per side that a road sprouts a street
  --out OUT             write a map PNG (blocks tinted, highways yellow)
  --json                print nodes, edges and blocks as JSON
  --range N             rule checks and variety over seeds 1..N
  --field {grid,radial,mix}
                        steer streets along a tensor field (grid districts, radial plazas, or a
                        mix); adds field_alignment_p50
  --lots                cut building lots along every block edge, a floorplan in each, door facing
                        the street; adds lot checks
```

</details>

## affix

Items with rarity tiers and affixes: exclusion groups, weighted rolls, value budget

<details><summary>Usage and options</summary>

```text
usage: pcg.py affix [-h] [--seed SEED] [-n N] [--stats] file

positional arguments:
  file         JSON {rarities: {name: {weight, affixes: [lo, hi], budget}}, bases: {name: {weight,
               value}}, affixes: [{name, kind, group, weight, cost, min, max, stat, min_rarity}]}

options:
  -h, --help   show this help message and exit
  --seed SEED
  -n N
  --stats      print the expressive-range stats only
```

</details>

## texsynth

Texture synthesis from an exemplar: image quilting (min-error cut) or Efros-Leung sampling, checked by window match

<details><summary>Usage and options</summary>

```text
usage: pcg.py texsynth [-h] [--exemplar EXEMPLAR] [--method {quilt,efros}] [--seed SEED]
                       [--width WIDTH] [--height HEIGHT] [--patch PATCH] [--overlap OVERLAP]
                       [-n N] [--tol TOL] [--window WINDOW] [--stats] [--range RANGE] [--out OUT]

options:
  -h, --help            show this help message and exit
  --exemplar EXEMPLAR   text grid or PPM file, or a built-in: bricks, pebbles, weave
  --method {quilt,efros}
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --patch PATCH
  --overlap OVERLAP
  -n N                  efros neighbourhood half-width
  --tol TOL             pick among candidates within (1+tol) of the best error
  --window WINDOW       k for the k x k window-match check
  --stats
  --range RANGE
  --out OUT
```

</details>

## verse

Poems in meter and rhyme: couplet, quatrain, trochaic, limerick, sonnet, haiku from a stress-and-rhyme lexicon, re-scanned by an independent checker

<details><summary>Usage and options</summary>

```text
usage: pcg.py verse [-h] [--seed SEED] [--form {couplet,haiku,limerick,quatrain,sonnet,trochaic}]
                    [--scheme SCHEME] [--meter METER] [--lexicon LEXICON] [--json] [--stats]
                    [--range RANGE] [--out OUT]

options:
  -h, --help            show this help message and exit
  --seed SEED
  --form {couplet,haiku,limerick,quatrain,sonnet,trochaic}
  --scheme SCHEME       custom rhyme scheme like AABBA (space = stanza break); uses --meter
  --meter METER         stress pattern per line like 01010101 (iambic tetrameter)
  --lexicon LEXICON     JSON list of 'word stress rhyme pos' rows replacing the built-in lexicon
  --json
  --stats               meter, rhyme and grammar re-scan only
  --range RANGE         checks and variety over seeds 1..N
  --out OUT
```

</details>

## conlang

Constructed language: phoneme inventory, syllable structure, bans, spelling; lexicon, place and person names checked against the phonotactics

<details><summary>Usage and options</summary>

```text
usage: pcg.py conlang [-h] [--seed SEED] [--words WORDS] [--places PLACES] [--people PEOPLE]
                      [--json] [--stats] [--range RANGE] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --words WORDS
  --places PLACES
  --people PEOPLE
  --json
  --stats          phonotactic and spelling checks only
  --range RANGE    checks and distinctness over seeds 1..N
  --out OUT
```

</details>

## history

Faction history: wars, alliances, splits and falls on a region graph, as a dated chronicle checked by replay

<details><summary>Usage and options</summary>

```text
usage: pcg.py history [-h] [--seed SEED] [--regions REGIONS] [--factions FACTIONS] [--years YEARS]
                      [--json] [--stats] [--range RANGE] [--out OUT]

options:
  -h, --help           show this help message and exit
  --seed SEED
  --regions REGIONS
  --factions FACTIONS
  --years YEARS
  --json               full history (map, factions, chronicle) as JSON
  --stats              replay checks only
  --range RANGE        replay checks and variety over seeds 1..N
  --out OUT
```

</details>

## saga

History + conlang + quest: a chronicle with every region, faction and ruler named in one language, and quest hooks from its open threads

<details><summary>Usage and options</summary>

```text
usage: pcg.py saga [-h] [--seed SEED] [--regions REGIONS] [--factions FACTIONS] [--years YEARS]
                   [--hooks HOOKS] [--depth DEPTH] [--json] [--dialogue] [--stats] [--range RANGE]
                   [--out OUT]

options:
  -h, --help           show this help message and exit
  --seed SEED
  --regions REGIONS
  --factions FACTIONS
  --years YEARS
  --hooks HOOKS
  --depth DEPTH        quest recursion bound per hook
  --json
  --dialogue           each quest giver's conversation offering its hooks (dialogue format)
  --stats              name, hook, quest and giver-dialogue checks only
  --range RANGE        checks and variety over seeds 1..N
  --out OUT
```

</details>

## dialogue

Branching NPC conversation graph with flag conditions, checked by a state- graph walk: every node reachable, every path ends, no unset flag tested

<details><summary>Usage and options</summary>

```text
usage: pcg.py dialogue [-h] [--seed SEED] [--role {guard,hermit,innkeeper,smuggler}]
                       [--topics TOPICS] [--check CHECK] [--json] [--stats] [--range RANGE]
                       [--out OUT]

options:
  -h, --help            show this help message and exit
  --seed SEED
  --role {guard,hermit,innkeeper,smuggler}
  --topics TOPICS       topics on the hub, 1-7 (prerequisites included)
  --check CHECK         check your own dialogue JSON ({start, nodes: {id: {text, choices: [{text,
                        if, set, goto|end}]}}})
  --json
  --stats               state-graph checks, path count, endings
  --range RANGE         checks, path counts and endings over seeds 1..N
  --out OUT
```

</details>

## ecosim

Predator/prey/grass agent ecosystem on a torus: population series checked by ledger, coexistence and oscillation over seeds

<details><summary>Usage and options</summary>

```text
usage: pcg.py ecosim [-h] [--seed SEED] [--w W] [--h H] [--prey PREY] [--predators PREDATORS]
                     [--steps STEPS] [--regrow REGROW] [--prey-gain PREY_GAIN]
                     [--pred-gain PRED_GAIN] [--prey-birth PREY_BIRTH] [--pred-birth PRED_BIRTH]
                     [--every EVERY] [--json] [--stats] [--range RANGE] [--out OUT]

options:
  -h, --help            show this help message and exit
  --seed SEED
  --w W
  --h H
  --prey PREY
  --predators PREDATORS
  --steps STEPS
  --regrow REGROW
  --prey-gain PREY_GAIN
  --pred-gain PRED_GAIN
  --prey-birth PREY_BIRTH
  --pred-birth PRED_BIRTH
  --every EVERY         print every Nth step of the series
  --json                params, full series, per-step events and final census
  --stats               ledger checks, outcome and oscillation only
  --range RANGE         checks, coexistence rate and period over seeds 1..N
  --out OUT
```

</details>

## forest

Forest gap model with light competition: pioneers then shade-tolerant succession, checked by ledger and light re-count

<details><summary>Usage and options</summary>

```text
usage: pcg.py forest [-h] [--seed SEED] [--w W] [--h H] [--years YEARS] [--start START]
                     [--rain RAIN] [--shade1 SHADE1] [--shade2 SHADE2] [--storm STORM]
                     [--storm-r STORM_R] [--species SPECIES] [--every EVERY] [--json] [--stats]
                     [--range RANGE] [--out OUT]

options:
  -h, --help         show this help message and exit
  --seed SEED
  --w W
  --h H
  --years YEARS
  --start START
  --rain RAIN
  --shade1 SHADE1
  --shade2 SHADE2
  --storm STORM
  --storm-r STORM_R
  --species SPECIES  JSON file of species (keys as FOREST_SPECIES)
  --every EVERY      print every Nth year of the series
  --json             params, series, per-year events, storms and final trees
  --stats            ledger and light checks, succession, dominance, thinning
  --range RANGE      checks, dominant species and succession rate over seeds 1..N
  --out OUT
```

</details>

## sokoban

Sokoban puzzles by reverse play, each proven solvable by a push-optimal BFS; min pushes = difficulty

<details><summary>Usage and options</summary>

```text
usage: pcg.py sokoban [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--boxes BOXES]
                      [--pulls PULLS] [--tries TRIES] [--limit LIMIT] [--solve SOLVE] [--json]
                      [--range RANGE] [--populate] [--enemies ENEMIES] [--treasure TREASURE]
                      [--out OUT]

options:
  -h, --help           show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --boxes BOXES
  --pulls PULLS        reverse-play steps from the solved state
  --tries TRIES        rooms tried; the one with the most pushes wins
  --limit LIMIT        solver state cap
  --solve SOLVE        XSB level file to solve instead of generating
  --json
  --range RANGE        checks over seeds 1..N
  --populate           add enemies m (block) and treasure t (pickups) without changing the push
                       count
  --enemies ENEMIES
  --treasure TREASURE
  --out OUT
```

</details>

## nonogram

Nonogram (picross) puzzles: picture -> clues, repaired until line solving alone finds it, uniqueness re-checked by search

<details><summary>Usage and options</summary>

```text
usage: pcg.py nonogram [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--fill FILL]
                       [--smooth SMOOTH] [--sym] [--tries TRIES] [--edits EDITS] [--solve SOLVE]
                       [--json] [--range RANGE] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --fill FILL      black share before smoothing
  --smooth SMOOTH  majority smoothing passes (blobs, not static)
  --sym            mirror the picture left-right
  --tries TRIES
  --edits EDITS    picture flips allowed per try to remove ambiguity
  --solve SOLVE    JSON file {rows, cols} to solve instead of generating
  --json
  --range RANGE    checks over seeds 1..N
  --out OUT
```

</details>

## kakuro

Kakuro (cross sums) puzzles: layout -> digits -> run sums, repaired until the search finds exactly one filling

<details><summary>Usage and options</summary>

```text
usage: pcg.py kakuro [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--white WHITE] [--sym]
                     [--tries TRIES] [--edits EDITS] [--min-white MIN_WHITE] [--blank]
                     [--solve SOLVE] [--json] [--range RANGE] [--out OUT]

options:
  -h, --help            show this help message and exit
  --seed SEED
  --width WIDTH         including the clue row and column
  --height HEIGHT
  --white WHITE         white (digit) share before cleanup
  --sym                 180-degree rotational symmetry of the layout
  --tries TRIES
  --edits EDITS         digit re-picks per layout to remove a second filling
  --min-white MIN_WHITE
                        smallest white share of the interior to keep (0 = any size)
  --blank               text render without the digits
  --solve SOLVE         puzzle JSON (solution rows with '#' for black, any other char white; clues
                        list) to count fillings of
  --json
  --range RANGE         checks over seeds 1..N
  --out OUT
```

</details>

## slitherlink

Slitherlink loop puzzles: grown region -> boundary loop -> cell counts, clues removed while the search finds exactly one loop

<details><summary>Usage and options</summary>

```text
usage: pcg.py slitherlink [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--fill FILL]
                          [--tries TRIES] [--blank] [--solve SOLVE] [--json] [--range RANGE]
                          [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --fill FILL      target share of cells inside the loop
  --tries TRIES
  --blank          text render without the loop
  --solve SOLVE    text file of clue rows (0-3 or .) to count loops of
  --json
  --range RANGE    checks over seeds 1..N
  --out OUT
```

</details>

## polymaze

Mazes on hex, polar (circular) or square cell graphs (backtracker, Prim, Wilson) with perfect/solvable checks and SVG

<details><summary>Usage and options</summary>

```text
usage: pcg.py polymaze [-h] [--seed SEED] [--shape {hex,polar,square}] [--width WIDTH]
                       [--height HEIGHT] [--algo {backtrack,prim,wilson}] [--braid BRAID]
                       [--svg SVG] [--path] [--json] [--range RANGE]

options:
  -h, --help            show this help message and exit
  --seed SEED
  --shape {hex,polar,square}
  --width WIDTH         columns (polar: rings)
  --height HEIGHT       rows (ignored for polar)
  --algo {backtrack,prim,wilson}
  --braid BRAID         share of dead ends opened into loops (0 = perfect maze)
  --svg SVG             write the maze as SVG
  --path                draw the solution in the SVG
  --json                print the whole maze graph, not just the checks
  --range RANGE         checks over seeds 1..N
```

</details>

## minesweeper

Minesweeper boards a logic solver clears from the first click without guessing (mines repaired off stuck frontiers)

<details><summary>Usage and options</summary>

```text
usage: pcg.py minesweeper [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--mines MINES]
                          [--click CLICK] [--tries TRIES] [--blank] [--solve SOLVE] [--json]
                          [--range RANGE] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --mines MINES
  --click CLICK    first click x,y (default the centre)
  --tries TRIES
  --blank          text render with mines only, no numbers
  --solve SOLVE    text file of rows ('*' mine, anything else safe) to replay from --click
  --json
  --range RANGE    checks over seeds 1..N
  --out OUT
```

</details>

## starbattle

Star battle puzzles: star layout -> grown regions, repaired until the search finds exactly one placement

<details><summary>Usage and options</summary>

```text
usage: pcg.py starbattle [-h] [--seed SEED] [--size SIZE] [--stars {1,2}] [--tries TRIES]
                         [--blank] [--solve SOLVE] [--json] [--range RANGE] [--out OUT]

options:
  -h, --help     show this help message and exit
  --seed SEED
  --size SIZE
  --stars {1,2}
  --tries TRIES
  --blank        text render without stars
  --solve SOLVE  text file of n rows of region letters to count placements of (with --stars)
  --json
  --range RANGE  checks over seeds 1..N
  --out OUT
```

</details>

## hashi

Hashi (bridges) puzzles: grown island network -> bridge totals, kept when the search finds exactly one bridging

<details><summary>Usage and options</summary>

```text
usage: pcg.py hashi [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--islands ISLANDS]
                    [--tries TRIES] [--blank] [--solve SOLVE] [--json] [--range RANGE] [--out OUT]

options:
  -h, --help         show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --islands ISLANDS
  --tries TRIES
  --blank            text render without bridges
  --solve SOLVE      text file of rows (island totals 1-8 or .) to count bridgings of
  --json
  --range RANGE      checks over seeds 1..N
  --out OUT
```

</details>

## life

Life-like and Generations cellular automata from a rule string (B3/S23, B2/S/C3), period detection

<details><summary>Usage and options</summary>

```text
usage: pcg.py life [-h] [--rule RULE] [--seed SEED] [--width WIDTH] [--height HEIGHT]
                   [--fill FILL] [--steps STEPS] [--wrap] [--grid GRID] [--out OUT] [--rle RLE]
                   [--png PNG] [--series] [--range RANGE]

options:
  -h, --help       show this help message and exit
  --rule RULE      B/S rule (default B3/S23), S/B like 23/3, Generations B2/S/C3 or /2/3, a
                   trailing H (hex) or V (von Neumann), Larger than Life
                   R5,C0,M1,S34..58,B34..45,NM, or a name: life, highlife, seeds, daynight, maze,
                   coral, replicator, brian, starwars, frogs, bosco, majority, waffle, globe
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --fill FILL      percent alive in the starting soup
  --steps STEPS
  --wrap           torus edges (default: dead border)
  --grid GRID      start from a pattern file (. dead, # or O alive, or Golly .rle) instead of a
                   soup; an RLE pattern is centred in --width x --height and its rule is used
                   unless --rule is given
  --out OUT        write the final grid as text
  --rle RLE        write the final grid as Golly RLE
  --png PNG        render the final grid
  --series         include the population per step
  --range RANGE    periods, populations and a rule check over seeds 1..N
```

</details>

## dress

Dungeon furniture dressing by room role: tables, torches, chests, rubble on any dungeon grid, never blocking a path

<details><summary>Usage and options</summary>

```text
usage: pcg.py dress [-h]
                    [--gen {cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab}]
                    [--seed SEED] [--width WIDTH] [--height HEIGHT] [--density DENSITY]
                    [--clutter CLUTTER] [--out OUT] [--png PNG] [--range RANGE]
                    [grid]

positional arguments:
  grid                  grid file (or use --gen)

options:
  -h, --help            show this help message and exit
  --gen {cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab}
                        dress a generator's output instead of a file
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --density DENSITY     furniture multiplier per room (default 1)
  --clutter CLUTTER     1 in N corridor cells gets rubble; 0 for none
  --out OUT             write the dressed grid as text (stats then go to stdout)
  --png PNG             render rooms tinted by role with items
  --range RANGE         with --gen: rule breaks, roles and item counts over seeds 1..N
```

</details>

## autotile

Blob-47 autotiling bitmask pass over a grid: tile index per cell, coverage of the 47 set

<details><summary>Usage and options</summary>

```text
usage: pcg.py autotile [-h]
                       [--gen {cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab}]
                       [--seed SEED] [--width WIDTH] [--height HEIGHT] [--solid SOLID]
                       [--edge {solid,empty}] [--out OUT] [--png PNG] [--range RANGE]
                       [--set {47,16,corner}] [--terrain TERRAIN]
                       [grid]

positional arguments:
  grid                  grid file (or use --gen)

options:
  -h, --help            show this help message and exit
  --gen {cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab}
                        autotile a generator's output instead of a file
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --solid SOLID         glyphs that count as solid (default #)
  --edge {solid,empty}  what lies off the grid
  --out OUT             write the tile-index grid as text
  --png PNG             render the tiles 9x per cell
  --range RANGE         with --gen: union tile coverage over seeds 1..N
  --set {47,16,corner}  47 blob, 16 Wang edge set, corner Wang/marching-squares on the dual grid
  --terrain TERRAIN     corner set with several terrains: glyph groups low to high, comma-
                        separated, e.g. '~,.,^#'
```

</details>

## connect

Connectivity / path check on a grid file

<details><summary>Usage and options</summary>

```text
usage: pcg.py connect [-h] [--start START] [--goal GOAL] grid

positional arguments:
  grid

options:
  -h, --help     show this help message and exit
  --start START  x,y (default: first floor cell)
  --goal GOAL    x,y (default: farthest floor cell)
```

</details>

## range

Expressive range over seeds

<details><summary>Usage and options</summary>

```text
usage: pcg.py range [-h] [--seeds SEEDS] [--width WIDTH] [--height HEIGHT] [--csv CSV]
                    [--diversity] [--heatmap HEATMAP] [--x X] [--y Y] [--radius RADIUS]
                    [--loops LOOPS]
                    {cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab,rooms}

positional arguments:
  {cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab,rooms}

options:
  -h, --help            show this help message and exit
  --seeds SEEDS
  --width WIDTH
  --height HEIGHT
  --csv CSV
  --diversity           add mean pairwise cell difference
  --heatmap HEATMAP     2D histogram PNG of --x against --y
  --x X
  --y Y
  --radius RADIUS       rooms only: Poisson radius
  --loops LOOPS         rooms only: share of non-tree edges
```

</details>

## sheet

Contact sheet PNG over seeds

<details><summary>Usage and options</summary>

```text
usage: pcg.py sheet [-h] [--seeds SEEDS] [--first FIRST] [--width WIDTH] [--height HEIGHT]
                    [--cols COLS] --out OUT
                    {cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab}

positional arguments:
  {cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab}

options:
  -h, --help            show this help message and exit
  --seeds SEEDS
  --first FIRST
  --width WIDTH
  --height HEIGHT
  --cols COLS
  --out OUT
```

</details>

## chunks

Noise made in shuffled chunks must equal the whole field

<details><summary>Usage and options</summary>

```text
usage: pcg.py chunks [-h] [--seed SEED] [--kind {perlin,value,worley,simplex}] [--size SIZE]
                     [--count COUNT]

options:
  -h, --help            show this help message and exit
  --seed SEED
  --kind {perlin,value,worley,simplex}
  --size SIZE
  --count COUNT
```

</details>

## rooms

Poisson rooms, Delaunay, MST plus loops

<details><summary>Usage and options</summary>

```text
usage: pcg.py rooms [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--radius RADIUS]
                    [--loops LOOPS]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --radius RADIUS
  --loops LOOPS    share of non-tree edges added back
```

</details>

## keylock

Solvability of a key-and-door grid (BFS over cell and keys)

<details><summary>Usage and options</summary>

```text
usage: pcg.py keylock [-h] grid

positional arguments:
  grid

options:
  -h, --help  show this help message and exit
```

</details>

## erode

Hydraulic (droplet) erosion of an fBm heightmap

<details><summary>Usage and options</summary>

```text
usage: pcg.py erode [-h] [--seed SEED] [--size SIZE] [--drops DROPS] [--out OUT] [--before BEFORE]
                    [--thermal THERMAL] [--talus TALUS]

options:
  -h, --help         show this help message and exit
  --seed SEED
  --size SIZE
  --drops DROPS
  --out OUT
  --before BEFORE
  --thermal THERMAL  thermal erosion passes after the droplets
  --talus TALUS
```

</details>

## voronoi

Voronoi regions, optional Lloyd relaxation

<details><summary>Usage and options</summary>

```text
usage: pcg.py voronoi [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--sites SITES]
                      [--relax RELAX] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --sites SITES
  --relax RELAX    Lloyd relaxation steps (2-3 evens the cells)
  --out OUT        PNG of the regions
```

</details>

## path

A\* least-cost path on a grid file with glyph costs

<details><summary>Usage and options</summary>

```text
usage: pcg.py path [-h] [--start START] [--goal GOAL] [--costs COSTS] grid

positional arguments:
  grid

options:
  -h, --help     show this help message and exit
  --start START  x,y (default: first floor cell)
  --goal GOAL    x,y (default: last floor cell)
  --costs COSTS  JSON glyph costs, e.g. {"~":5,"^":null}
```

</details>

## dmap

Dijkstra map: distance from sources, farthest cell, flee map

<details><summary>Usage and options</summary>

```text
usage: pcg.py dmap [-h] [--sources SOURCES] [--costs COSTS] [--flee FLEE] [--out OUT] grid

positional arguments:
  grid

options:
  -h, --help         show this help message and exit
  --sources SOURCES  x,y;x,y (default: first floor cell)
  --costs COSTS      JSON glyph costs, e.g. {"~":5,"^":null}
  --flee FLEE        safety map coefficient, e.g. 1.2
  --out OUT          text grid of distances (base-36 digits, capped at z; # wall, ? unreachable)
```

</details>

## populate

Place enemies, treasure and checkpoints by Dijkstra depth from S

<details><summary>Usage and options</summary>

```text
usage: pcg.py populate [-h]
                       [--gen {cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab}]
                       [--seed SEED] [--width WIDTH] [--height HEIGHT] [--enemies ENEMIES]
                       [--treasure TREASURE] [--spawns SPAWNS] [--ramp RAMP] [--safe SAFE]
                       [--range N] [--patrol K] [--leash LEASH] [--out OUT]
                       [grid]

positional arguments:
  grid                  grid file (or use --gen)

options:
  -h, --help            show this help message and exit
  --gen {cave,bsp,walk,maze,prim,dla,spacecol,rogue,sieve,ruin,lockkey,cyclic,mission,herringbone,floorplan,prefab}
                        generate the level instead of reading a file
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --enemies ENEMIES
  --treasure TREASURE
  --spawns SPAWNS       checkpoints P at even depth fractions
  --ramp RAMP           enemy weight exponent on depth (0 = flat)
  --safe SAFE           no enemies within this depth fraction of S
  --range N             with --gen: stats over seeds 1..N instead of one grid
  --patrol K            give each enemy a looped patrol of K waypoints (drawn as ',' on floor;
                        routes in JSON)
  --leash LEASH         patrol waypoints within this many steps of the post
  --out OUT
```

</details>

## roads

Rivers by flow accumulation, towns joined by slope-aware A\* roads with bridges

<details><summary>Usage and options</summary>

```text
usage: pcg.py roads [-h] [--seed SEED] [--width WIDTH] [--height HEIGHT] [--towns TOWNS]
                    [--sea SEA] [--river RIVER] [--slope SLOPE] [--bridge BRIDGE] [--reuse REUSE]
                    [--range N] [--sheet SHEET] [--out OUT]

options:
  -h, --help       show this help message and exit
  --seed SEED
  --width WIDTH
  --height HEIGHT
  --towns TOWNS
  --sea SEA        share of cells under sea level
  --river RIVER    drainage share of the map that makes a river cell
  --slope SLOPE    cost per unit rise (0 = slope-blind)
  --bridge BRIDGE  extra cost per river cell crossed
  --reuse REUSE    cost factor on cells already road
  --range N        stats over seeds 1..N instead of one map
  --sheet SHEET    contact sheet PNG of the seeds (with --range) or the one map
  --out OUT        grid text file
```

</details>

## determinism

Run a pcg.py command twice and compare

<details><summary>Usage and options</summary>

```text
usage: pcg.py determinism [-h] ...

positional arguments:
  rest

options:
  -h, --help  show this help message and exit
```

</details>
