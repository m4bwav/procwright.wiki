Mazes and puzzles: mazes and logic puzzles with one answer. One part of the [Recipes](Recipes); the others are in the sidebar.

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

## Norinori puzzles with one answer

```
python skills/procwright/scripts/norinori.py gen --seed 1 --solution --png nori.png
```

See [Norinori puzzles](Generator-norinori).

## LITS puzzles with one answer

```
python skills/procwright/scripts/lits.py gen --seed 1 --solution --png lits.png
```

See [LITS puzzles](Generator-lits).

## Heyawake puzzles with one answer

```
python skills/procwright/scripts/heyawake.py gen --seed 1 --solution --png heyawake.png
```

See [Heyawake puzzles](Generator-heyawake).

## Crosswords that fill with real words

```
python skills/procwright/scripts/pcg.py crossword --seed 1
```

See [Crossword fills](Generator-crossword).
