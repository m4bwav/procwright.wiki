One line per goal: what you want, the command, and the generator page with the picture.

## Organic caverns, mines, lairs

```
python skills/procwright/scripts/pcg.py cave --seed 1 --width 48 --height 32 --out cave.txt
```

See [Cave (cellular automata)](Generator-cave).

## Classic rooms-and-corridors dungeons

```
python skills/procwright/scripts/pcg.py bsp --seed 1 --width 48 --height 32 --out bsp.txt
```

See [BSP dungeon](Generator-bsp).

## Winding caves and tunnels with no rooms

```
python skills/procwright/scripts/pcg.py walk --seed 1 --width 48 --height 32 --out walk.txt
```

See [Drunkard walk](Generator-walk).

## Labyrinths with one path between any two cells

```
python skills/procwright/scripts/pcg.py maze --seed 1 --width 41 --height 31 --out maze.txt
```

See [Maze (recursive backtracker)](Generator-maze).

## Mazes that feel branchy rather than long

```
python skills/procwright/scripts/pcg.py prim --seed 1 --width 41 --height 31 --out prim.txt
```

See [Maze (randomized Prim)](Generator-prim).

## Coral, frost, cave tunnels, lightning-like branching

```
python skills/procwright/scripts/pcg.py dla --seed 1 --width 48 --height 32 --out dla.txt
```

See [Diffusion-limited aggregation](Generator-dla).

## Roots, rivers, veins, branching cave systems

```
python skills/procwright/scripts/pcg.py spacecol --seed 1 --width 48 --height 32 --out spacecol.txt
```

See [Space colonization](Generator-spacecol).

## Retro roguelike floors

```
python skills/procwright/scripts/pcg.py rogue --seed 1 --width 48 --height 32 --out rogue.txt
```

See [Rogue (1980) layout](Generator-rogue).

## Dungeons whose rooms pack tightly with no long corridors

```
python skills/procwright/scripts/pcg.py sieve --seed 1 --width 48 --height 32 --out sieve.txt
```

See [Polyomino room sieve](Generator-sieve).

## Collapsed temples, abandoned bases

```
python skills/procwright/scripts/pcg.py ruin --seed 1 --width 48 --height 32 --out ruin.txt
```

See [Ruined dungeon](Generator-ruin).

## Zelda-style key gating

```
python skills/procwright/scripts/pcg.py lockkey --seed 1 --width 48 --height 32 --out lockkey.txt
```

See [Lock-and-key dungeon](Generator-lockkey).

## Levels that return you to the start by a shortcut

```
python skills/procwright/scripts/pcg.py cyclic --seed 1 --width 48 --height 32 --out cyclic.txt
```

See [Cyclic dungeon](Generator-cyclic).

## Designing the play sequence first, then the space

```
python skills/procwright/scripts/pcg.py mission --seed 1 --width 64 --height 48 --out mission.txt
```

See [Mission graph to rooms](Generator-mission).

## Large maps from small hand-made chunks without grid seams

```
python skills/procwright/scripts/pcg.py herringbone --seed 1 --width 48 --height 32 --out herringbone.txt
```

See [Herringbone Wang tiles](Generator-herringbone).

## House and office interiors

```
python skills/procwright/scripts/pcg.py floorplan --seed 1 --width 32 --height 24 --out floorplan.txt
```

See [Building floorplan](Generator-floorplan).

## Levels from authored rooms, like Spelunky or Binding of Isaac chunks

```
python skills/procwright/scripts/pcg.py prefab --seed 1 --width 48 --height 32 --out prefab.txt
```

See [Prefab stitching](Generator-prefab).

## Heightmaps, clouds, textures, biome masks

```
python skills/procwright/scripts/pcg.py noise --seed 7 --octaves 5 --out noise.png
```

See [Noise and fBm](Generator-noise).

## Terrain that looks weathered instead of noisy

```
python skills/procwright/scripts/pcg.py erode --seed 3 --out erode.png
```

See [Hydraulic erosion](Generator-erode).

## Territories, biomes, cracked ground, stained glass

```
python skills/procwright/scripts/pcg.py voronoi --seed 5 --out voronoi.png
```

See [Voronoi regions](Generator-voronoi).

## Plants, trees, fractal curves

```
python skills/procwright/scripts/pcg.py lsys --axiom X --rules '{"X":"F+[[X]-X]-F[-FX]+X","F":"FF"}' -n 5 --angle 25 --svg plant.svg
```

See [L-system](Generator-lsys).

## Even scatter of trees, rocks and props

```
python skills/procwright/scripts/pcg.py poisson --seed 1 --width 96 --height 60 --radius 4 --out points.json
```

See [Poisson-disc scatter](Generator-poisson).

## Tiles that must fit their neighbours (pipes, roads, walls)

```
python skills/procwright/scripts/pcg.py wfc skills/procwright/examples/pipes.json --seed 1 --width 32 --height 20 --out pipes.txt
```

See [Wave function collapse (tiled)](Generator-wfc).

## Dungeon room graph with a few loops

```
python skills/procwright/scripts/pcg.py rooms --seed 1 --width 100 --height 60 --radius 9 --loops 0.15
```

See [Room graph (Delaunay + MST + loops)](Generator-rooms).

## Shortest path across a level, with terrain costs

```
python skills/procwright/scripts/pcg.py path cave.txt --start 30,1 --goal 21,30
```

See [A* path on a grid](Generator-path).

## Distance field for chase, flee and pacing

```
python skills/procwright/scripts/pcg.py dmap cave.txt --out dist.txt
```

See [Dijkstra map](Generator-dmap).

## Enemies, treasure and checkpoints paced by depth

```
python skills/procwright/scripts/pcg.py populate --gen bsp --seed 1 --width 60 --height 40 --out level.txt
```

See [Populate a level](Generator-populate).

## Roads that follow valleys and share trunks

```
python skills/procwright/scripts/pcg.py roads --seed 1 --range 4 --sheet roads.png
```

See [Roads between towns over terrain](Generator-roads).

## Wall/floor grid to tilemap indices

```
python skills/procwright/scripts/pcg.py autotile --gen cave --seed 1 --png tiles.png
```

See [Autotiling (47 blob, 16 Wang, corner)](Generator-autotile).

## A hex or circular maze with its solution drawn

```
python skills/procwright/scripts/pcg.py polymaze --seed 3 --shape polar --width 12 --svg round.svg --path
```

See [Hex, circular and square mazes](Generator-polymaze).

## Minesweeper boards that never force a guess

```
python skills/procwright/scripts/pcg.py minesweeper --seed 3 --width 30 --height 16 --mines 99
```

See [Minesweeper with no guessing](Generator-minesweeper).

## Life, Generations and range rules on a grid

```
python skills/procwright/scripts/pcg.py life --seed 2 --width 96 --height 64 --steps 60 --png life.png
```

See [Cellular automata: Life, Generations, Larger than Life](Generator-life).

## Bigger texture from a small sample

```
python skills/procwright/scripts/pcg.py texsynth --exemplar bricks --seed 1 --width 64 --height 32 --patch 6
```

See [Texture synthesis from an exemplar](Generator-texsynth).

## A galaxy whose star systems generate on demand

```
python skills/procwright/scripts/pcg.py galaxy --seed 4 --stars 4000 --out galaxy.png
```

See [Spiral galaxy with star systems](Generator-galaxy).

## City streets, blocks and lots

```
python skills/procwright/scripts/pcg.py streets --seed 1 --out streets.png
```

See [City streets by road growth](Generator-streets).

## A night sky with named constellations

```
python skills/procwright/scripts/pcg.py constellation --seed 1 --json
```

See [Constellations, star names and myths](Generator-constellation).

## Forest that grows by competing for light

```
python skills/procwright/scripts/pcg.py forest --seed 1 --years 400
```

See [Forest succession (gap model)](Generator-forest).

## Predator and prey populations that cycle

```
python skills/procwright/scripts/pcg.py ecosim --seed 1 --stats
```

See [Predator, prey and grass ecosystem](Generator-ecosim).

## Platformer levels that are always beatable

```
python skills/procwright/scripts/pcg.py platform --seed 1
```

See [Side-view platformer levels](Generator-platform).

## A golf hole or 18-hole course with a fair par

```
python skills/procwright/scripts/pcg.py golf --seed 1 --holes 18 --stats
```

See [Golf holes and courses](Generator-golf).

## Race tracks that never cross themselves

```
python skills/procwright/scripts/pcg.py racetrack --seed 1 --stats
```

See [Closed racetrack circuits](Generator-racetrack).

## Ship deck plans with every room reachable

```
python skills/procwright/scripts/pcg.py ship --seed 1 --kind freighter
```

See [Ship and vehicle deck plans](Generator-ship).

## Sokoban levels proven solvable

```
python skills/procwright/scripts/pcg.py sokoban --seed 1 --boxes 3 --out level.xsb
```

See [Sokoban puzzles](Generator-sokoban).

## Nonograms with one answer

```
python skills/procwright/scripts/pcg.py nonogram --seed 1 --width 15 --height 15
```

See [Nonogram (picross) puzzles](Generator-nonogram).

## Kakuro with a unique filling

```
python skills/procwright/scripts/pcg.py kakuro --seed 4 --blank
```

See [Kakuro (cross sums) puzzles](Generator-kakuro).

## Slitherlink with exactly one loop

```
python skills/procwright/scripts/pcg.py slitherlink --seed 1 --blank
```

See [Slitherlink loop puzzles](Generator-slitherlink).

## Star battle grids with one placement

```
python skills/procwright/scripts/pcg.py starbattle --seed 1 --size 8 --blank
```

See [Star battle puzzles](Generator-starbattle).

## Hashi puzzles with one bridging

```
python skills/procwright/scripts/pcg.py hashi --seed 1 --blank
```

See [Hashi (bridges) puzzles](Generator-hashi).

## Crosswords that fill with real words

```
python skills/procwright/scripts/pcg.py crossword --seed 1
```

See [Crossword fills](Generator-crossword).

## Sentences from a Tracery grammar

```
python skills/procwright/scripts/pcg.py grammar skills/procwright/examples/tale.json --seed 1 -n 4
```

See [Tracery grammars](Generator-grammar).

## Fantasy names trained on a word list

```
python skills/procwright/scripts/pcg.py markov skills/procwright/examples/names.txt --seed 1 -n 12
```

See [Markov names](Generator-markov).

## Poems in meter and rhyme

```
python skills/procwright/scripts/pcg.py verse --seed 1 --form limerick
```

See [Metered, rhyming verse](Generator-verse).

## A naming language per culture

```
python skills/procwright/scripts/pcg.py conlang --seed 1
```

See [Constructed languages](Generator-conlang).

## A dated chronicle of rising and falling factions

```
python skills/procwright/scripts/pcg.py history --seed 1 --years 60
```

See [World history chronicles](Generator-history).

## History, names and quests from one seed

```
python skills/procwright/scripts/pcg.py saga --seed 1 --hooks 3
```

See [Sagas: history, language and quests](Generator-saga).

## NPC conversations with no dead ends

```
python skills/procwright/scripts/pcg.py dialogue --seed 1 --role innkeeper
```

See [NPC dialogue graphs](Generator-dialogue).

## Quests built from a motivation

```
python skills/procwright/scripts/pcg.py quest --seed 1 --motivation knowledge
```

See [Quest trees](Generator-quest).

## Creatures assembled from parts

```
python skills/procwright/scripts/pcg.py creature --seed 1
```

See [Creatures from body parts](Generator-creature).

## Item affixes (prefix and suffix rolls)

```
python skills/procwright/scripts/pcg.py affix skills/procwright/examples/affixes.json --seed 3 -n 12
```

See [Item affixes (prefix and suffix rolls)](Generator-affix).

## Loot tables: roll, shuffle bag, pseudo-random distribution

```
python skills/procwright/scripts/pcg.py loot skills/procwright/examples/loot.json --seed 1 -n 200 --mode bag --stats
```

See [Loot tables: roll, shuffle bag, pseudo-random distribution](Generator-loot).

## Tetris piece randomizers

```
python skills/procwright/scripts/pcg.py pieces --seed 1 -n 42 --mode bag7
```

See [Tetris piece randomizers](Generator-pieces).

## Card decks with a mana curve

```
python skills/procwright/scripts/pcg.py cards --seed 1
```

See [Card decks with a mana curve](Generator-cards).

## Cocktail recipes from family templates

```
python skills/procwright/scripts/pcg.py cocktail --seed 1
```

See [Cocktail recipes from family templates](Generator-cocktail).

## Drum rhythms and a melody

```
python skills/procwright/scripts/pcg.py rhythm --seed 1
python skills/procwright/scripts/pcg.py rhythm --seed 1 --wav rhythm.wav   # render it
```

**▶ rhythm-seed1**

https://github.com/user-attachments/assets/d4b8f830-5a40-4348-9b0d-346b51d8d311

See [Drum rhythms and a melody](Generator-rhythm).

## Four-part chord progressions

```
python skills/procwright/scripts/pcg.py chords --seed 1
python skills/procwright/scripts/pcg.py chords --seed 1 --wav chords.wav   # render it
```

**▶ chords-seed1**

https://github.com/user-attachments/assets/2033609a-01a6-44c3-a45b-97a99ce23022

See [Four-part chord progressions](Generator-chords).

## A melody over chords, or a whole song

```
python skills/procwright/scripts/pcg.py melody --seed 1
python skills/procwright/scripts/pcg.py melody --seed 1 --song song.wav   # chords + bass + drums + melody
```

**▶ song**

https://github.com/user-attachments/assets/0ca01cfd-9ddc-40e4-a219-570398b0870e

**▶ melody alone**

https://github.com/user-attachments/assets/6586dc05-3c8c-4021-8d1c-0a6d0b8d5f8a

See [Melody over chords, and whole songs](Generator-melody).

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

## Whole planets (planet.py)

```
python skills/procwright/scripts/planet.py make mars --width 2048 --out out/
```

See [Whole planets (planet.py)](Generator-planet).

## 3D voxel caves (voxcave.py)

```
python skills/procwright/scripts/voxcave.py ca --seed 1 --width 48 --height 48 --depth 8 --connect tunnel --sheet caves.png
```

See [3D voxel caves (voxcave.py)](Generator-voxcave).
