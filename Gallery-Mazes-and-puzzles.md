Mazes and puzzles: mazes and logic puzzles with one answer. One part of the [Gallery](Gallery); the others are in the sidebar.

## [Maze (recursive backtracker)](Generator-maze)

Iterative recursive backtracker on odd cells: a perfect maze (a spanning tree), long winding corridors, few dead ends.

![maze](images/maze.png)

```sh
python skills/procwright/scripts/pcg.py sheet maze --seeds 8 --cols 4 --out maze.png
```

## [Maze (randomized Prim)](Generator-prim)

Randomized Prim: grow from one cell, open a random frontier wall each step.

![prim](images/prim.png)

```sh
python skills/procwright/scripts/pcg.py sheet prim --seeds 8 --cols 4 --out prim.png
```

## [Hex, circular and square mazes](Generator-polymaze)

Mazes on a hex, polar (circular, "theta") or square cell graph, each proven perfect and solvable.

![polymaze hex](images/polymaze-hex.svg)

```sh
python skills/procwright/scripts/pcg.py polymaze --seed 3 --shape hex --width 18 --height 14 --svg polymaze-hex.svg --path
```

Mazes on a hex, polar (circular, "theta") or square cell graph, each proven perfect and solvable.

![polymaze polar](images/polymaze-polar.svg)

```sh
python skills/procwright/scripts/pcg.py polymaze --seed 3 --shape polar --width 12 --svg polymaze-polar.svg --path
```

## [Minesweeper with no guessing](Generator-minesweeper)

Boards a logic-only solver clears from the first click, so the player never faces a 50/50.

![minesweeper](images/minesweeper.png)

```sh
# shows: Expert no-guess board (30x16, 99 mines): mines red, numbers in 3x5 digits, first click green.
# pcg as a library: pcg.minesweeper(3, 30, 16, 99)
# pcg as a library: pcg.mine_text(b)
# picture: python tools/wiki_gallery.py images --only minesweeper
```

## [Sokoban puzzles](Generator-sokoban)

A walled room, boxes placed on goals, then `--pulls` reverse moves (walk, or pull a box) from the solved state.

![sokoban](images/sokoban.png)

```sh
python skills/procwright/scripts/pcg.py sokoban --seed 1 --out sokoban.png.xsb
python skills/procwright/scripts/pcg.py sokoban --seed 2 --out sokoban.png.xsb
python skills/procwright/scripts/pcg.py sokoban --seed 3 --out sokoban.png.xsb
python skills/procwright/scripts/pcg.py sokoban --seed 4 --out sokoban.png.xsb
# picture: python tools/wiki_gallery.py images --only sokoban
```

## [Nonogram (picross) puzzles](Generator-nonogram)

Draws a picture (`--fill` black share, `--smooth` majority passes for blobby shapes, `--sym` mirror), takes run-length clues per row and column, then line-solves from blank.

![nonogram](images/nonogram.png)

```sh
python skills/procwright/scripts/pcg.py nonogram --seed 1 --json
# picture: python tools/wiki_gallery.py images --only nonogram
```

## [Kakuro (cross sums) puzzles](Generator-kakuro)

Lays out black and white cells (`--white` share, `--sym` 180-degree symmetry), splits runs longer than 9, fills digits 1-9 with no repeat per run by backtracking and takes each run's sum as its clue.

![kakuro](images/kakuro.png)

```sh
python skills/procwright/scripts/pcg.py kakuro --seed 4 --json
# picture: python tools/wiki_gallery.py images --only kakuro
```

## [Slitherlink loop puzzles](Generator-slitherlink)

Grows a cell region (`--fill`, default half the grid) that keeps the outside connected and avoids diagonal checkerboards, so its boundary is one simple loop.

![slitherlink](images/slitherlink.png)

```sh
python skills/procwright/scripts/pcg.py slitherlink --seed 1
# picture: python tools/wiki_gallery.py images --only slitherlink
```

## [Star battle puzzles](Generator-starbattle)

Places 1 or 2 stars (`--stars`) per row, column and region with no two touching, grows one region per star, then counts placements with `star_count`.

![starbattle](images/starbattle.png)

```sh
python skills/procwright/scripts/pcg.py starbattle --seed 1
# picture: python tools/wiki_gallery.py images --only starbattle
```

## [Hashi (bridges) puzzles](Generator-hashi)

Grows a spanning island network from one island, walking 2 or more cells over open water and landing a new island joined by 1 or 2 bridges.

![hashi](images/hashi.png)

```sh
python skills/procwright/scripts/pcg.py hashi --seed 1
# picture: python tools/wiki_gallery.py images --only hashi
```

## [Norinori puzzles](Generator-norinori)

Packs isolated dominoes densely, grows and pairs regions around them, and repairs the regions until the search finds exactly one shading; each puzzle is shown beside its answer.

![norinori](images/norinori.png)

```sh
python skills/procwright/scripts/norinori.py sheet --seed 1 --count 4 --png norinori.png
```

## [LITS puzzles](Generator-lits)

Plants connected tetrominoes, grows a region around each, then anneals the region walls until the search finds exactly one shading; each puzzle is shown beside its answer.

![lits](images/lits.png)

```sh
python skills/procwright/scripts/lits.py sheet --seed 1 --count 4 --png lits.png
```

## [Heyawake puzzles](Generator-heyawake)

Cuts the grid into rectangular rooms, takes the clue-free solver's first shading as the answer, cuts rooms where a second answer differs, then drops spare clues; each puzzle is shown beside its answer.

![heyawake](images/heyawake.png)

```sh
python skills/procwright/scripts/heyawake.py sheet --seed 1 --count 4 --png heyawake.png
```

## [Crossword fills](Generator-crossword)

Lays 180-degree symmetric blocks so every entry runs 3 to 5 letters, then fills the grid by backtracking from a bundled two-tier word list: most-constrained slot first, forward checking, no word used twice.

![crossword](images/crossword.svg)

```sh
python skills/procwright/scripts/pcg.py crossword --seed 1
# picture: python tools/wiki_gallery.py images --only crossword
```
