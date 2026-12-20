# Circuit boards (pcb.py)

`pcb.py` (standard library, separate from `pcg.py`, since 0.93.0) generates printed circuit boards: an edge header, DIP chips and two-pin parts placed with clearance, nets of two or three pins between nearby parts, and copper traces routed on two layers.

**How it works.** Each grid cell is one routing pitch. Nets are routed shortest first by A* over (x, y, layer, heading): the eight compass steps, a 45-degree turn is cheap, a 90-degree turn dear, a hairpin banned, and a via (layer change) costs most. A diagonal may not cross another net's diagonal in the same 2x2 square of the same layer, and chip bodies block the top layer. Several seeded net orderings are tried (`--tries`) and the one that routes the most nets with the least wire wins. Every run then re-checks the board from its JSON alone: 45-degree steps, no shorts, no crossings, no trace over a foreign pad, every pin connected.

**Use it for:** PCB-look backgrounds and sci-fi panels, hacking or wiring minigames (which pin does this trace reach?), a routing puzzle built from the nets left unrouted on a crowded board. It is for looks and games, not fabrication (no trace widths or design rules).

```
python skills/procwright/scripts/pcb.py gen --seed 3 --png pcb.png
```

```text
pcb seed 3: 64x40, 17 parts, 34/34 nets routed (100%), 7 vias, 56 bends, wire 557.929, best ordering 0
check: ok
```

![pcb](images/pcb.png)

Copper on the top layer is orange, on the bottom layer blue; gold squares are pads, small rings are vias, dark blocks are chip bodies.

Expressive range over seeds:

```
python skills/procwright/scripts/pcb.py range --seeds 25
```

```text
pcb range over 25 seeds: completion mean 1.00 (min 1.00), nets 37.2, vias/net 0.13, bends 63.0, wire 573; check failures 0
```

Knobs: `--width`, `--height`, `--parts` (besides the header), `--density` (share of pads that start a net), `--tries`; `gen --json` prints the board (parts, nets, routes as `[x, y, layer]` cells).

## Contact sheet (since 0.99.0)

`sheet` routes seeds `<seed>-1` .. `<seed>-N` and lays the boards out three to a row, so you can compare layouts at a glance.

![pcb sheet](images/pcb-sheet.png)

```sh
python skills/procwright/scripts/pcb.py sheet --seed 1 --count 6 --png pcb-sheet.png
```

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
