## What you need

Python 3.9 or newer. `pcg.py` uses the standard library only, so there is nothing to `pip install`. The examples on these pages ran on Windows 11 with Python 3.14.6. Linux and macOS are not tested yet.

## Install the skill

Claude Code:

```sh
claude plugin marketplace add m4bwav/procwright
claude plugin install procwright@procwright
```

Other agents (Copilot, Codex, Cursor, Gemini CLI): copy `skills/procwright/` into the agent's skills folder, or point the agent at `skills/procwright/SKILL.md`.

## Run pcg.py yourself

From a clone of the repository:

```sh
python skills/procwright/scripts/pcg.py --version
```

```text
0.4.0
```

A first cave, 40 by 12, seed 7. Without `--out` the grid goes to the terminal; with it, to a file:

```sh
python skills/procwright/scripts/pcg.py cave --seed 7 --width 40 --height 12 --out cave.txt
```

```text
########################################
#########################...############
#############...########.............###
####..####........#####...............##
###...................................##
###...................................##
###.......................##..........##
###......................########.....##
##.......................#########....##
##.....####..............##########..###
#############.......##..################
########################################
```

Then check that every floor cell is reachable:

```sh
python skills/procwright/scripts/pcg.py connect cave.txt
```

```text
{"floor_share": 0.4813, "regions": 1, "largest_share": 1.0, "span_path": 40, "start": [25, 1], "goal": [2, 9], "path": 31, "connected": true}
```

`regions: 1` means the cave is one connected space. Run the same two commands with seed 7 and you get the same cave.

Next: [Commands](Commands).
