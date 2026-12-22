procwright is an agent skill for procedural generation in games and art. It comes with `pcg.py`, one standard-library Python file that generates noise, caves, dungeons, scatter, WFC tilings, L-systems, grammar text and Markov names, and then checks what it made: determinism, connectivity, solvability and expressive range over many seeds.

This wiki covers procwright 0.9.0.

## Pages

- [Getting started](Getting-Started): install the skill and run `pcg.py` for the first time.
- [Commands](Commands): every `pcg.py` subcommand with its options, an example and the output it printed.
- [Command list: pcg.py](Command-List): every command of `pcg.py` 0.106.0 with its options, from the tool's own help.
- [Command list: planet.py](Command-List-Planet): every command of `planet.py` 0.106.0 with its options, from the tool's own help.
- [Determinism](Determinism): what "same seed, same output" means here, and how to check it.
- [Evaluation](Evaluation): connectivity, solvability, expressive range, diversity and contact sheets.
- [Versions](Versions): what each release added and whether any seeded output moved.

## What the README leaves out

- Commands that take `--out` (`cave`, `bsp`, `walk`) write the grid to that file and print nothing. Without `--out` they print the grid.
- `noise` prints the raw value range, not [-1, 1]. The PNG is min-max normalised, so two PNGs can look alike when their raw ranges differ.
- In `keylock` grids a lower-case letter is a key and the upper-case letter is its door. `S` and `E` are start and exit, so there are no `s` or `e` doors.
- `markov` leaves out every word from the training list, so a generated name is never a copy of an input name.

Pictures of every generator: [Gallery](Gallery). Goal-first commands: [Recipes](Recipes).
