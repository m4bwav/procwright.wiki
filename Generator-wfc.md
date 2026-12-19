# Wave function collapse (tiled)

`wfc`: The simple tiled model: every cell starts with every tile allowed, the lowest-entropy cell is collapsed to a weighted tile choice, and the adjacency rules (`R` and `D`, with `L` and `U` derived) are propagated until the grid is solved or a contradiction triggers a restart.

**Use it for:** Pipe networks, road tiles, dungeon tiles, any grid whose tiles must fit their neighbours. The tileset is a JSON file of weights, adjacency and glyphs (see `examples/pipes.json`).

```
python skills/procwright/scripts/pcg.py wfc skills/procwright/examples/pipes.json --seed 1 --width 32 --height 20 --out pipes.txt
```

![wfc](images/wfc.png)

The image draws `wfc examples/pipes.json --seed 1 --width 32 --height 20`: the pipes tileset only allows straight runs and crossings, so every pipe spans the grid. Richer tilesets give richer output.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
