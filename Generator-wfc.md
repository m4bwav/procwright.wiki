# Wave function collapse (tiled)

`wfc`: The simple tiled model: every cell starts with every tile allowed, the lowest-entropy cell is collapsed to a weighted tile choice, and the adjacency rules (`R` and `D`, with `L` and `U` derived) are propagated until the grid is solved or a contradiction triggers a restart.

**Use it for:** Pipe networks, road tiles, dungeon tiles, any grid whose tiles must fit their neighbours. The tileset is a JSON file of weights, adjacency and glyphs (see `examples/pipes.json`, straights only, and `examples/tubes.json`, all 16 pipe pieces: ends, corners, tees and crossings).

```
python skills/procwright/scripts/pcg.py wfc skills/procwright/examples/pipes.json --seed 1 --width 32 --height 20 --out pipes.txt
python skills/procwright/scripts/pcg.py wfc skills/procwright/examples/tubes.json --seed 1 --width 40 --height 24 --out tubes.txt
```

![wfc](images/wfc.png)

The image draws `wfc examples/tubes.json --seed 1 --width 40 --height 24` (since 0.102.0): 16 tiles named by their open sides (`NE` is a corner, `NES` a tee, `x` empty), with the one rule that touching edges must both be open or both closed. Gold dots mark dead ends. The older `pipes.json` only has straights and crossings, so every pipe spans the grid; the tileset sets how rich the output is. `tubes.json` glyphs are box-drawing characters, so write them with `--out` (UTF-8).

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
