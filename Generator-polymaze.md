# Hex, circular and square mazes

`polymaze`: mazes on a hex, polar (circular, "theta") or square cell graph, each proven perfect and solvable.

**How it works:** the grid is built as a cell graph first. Hex cells use offset rows with six neighbours; a polar maze has one centre cell, six cells in the first ring, and a ring doubles its cell count whenever its cells would grow wider than 1.5 units, so cells stay close to square. A spanning tree is then carved over the graph by the recursive backtracker (long winding corridors), randomized Prim (bushy, many short dead ends) or Wilson's loop-erased random walk (a uniform spanning tree, no texture bias). `--braid` opens that share of dead ends into a neighbour, adding loops. The start is cell 0 (the centre on a polar maze) and the exit is the cell farthest from it.

**Checks:** every passage joins two grid neighbours; the maze is connected, so solvable from anywhere; it is perfect (exactly one path between any two cells) when connected and passages = cells - 1; plus loops, solution length and share, and dead-end share. `--range N` runs the checks over seeds 1..N and exits 1 on any rule break.

**Use it for:** round maze puzzles, hex-grid strategy and board games, labyrinth levels off the square grid, and printable mazes with a known solution length.

```
python skills/procwright/scripts/pcg.py polymaze --seed 3 --shape hex --width 18 --height 14 --svg hex.svg --path
python skills/procwright/scripts/pcg.py polymaze --seed 3 --shape polar --width 12 --svg round.svg --path
python skills/procwright/scripts/pcg.py polymaze --shape polar --algo wilson --range 30
python skills/procwright/scripts/pcg.py polymaze --shape hex --braid 0.5 --json
```

Over 30 seeds the dead-end share is about 0.1 for the backtracker, 0.3 for Wilson and 0.35 for Prim on every shape, and the backtracker's solution is two to five times longer.

![polymaze hex](images/polymaze-hex.svg)

![polymaze polar](images/polymaze-polar.svg)

Seed 3, backtracker: an 18x14 hex maze and a 12-ring circular maze. Green is the start, blue the exit, red the solution.

The square-grid generators with an ASCII output are [maze](Generator-maze) and [prim](Generator-prim).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
