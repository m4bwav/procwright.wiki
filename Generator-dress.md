# Dress a dungeon with furniture

`dress`: Furnishes any dungeon grid by room role: torches in the walls, tables and chairs in a hall, beds and weapon racks in barracks, bookshelves in a library, crates and barrels in storage, an altar in a shrine, coffins in a crypt, chests in the treasure room and a throne in the boss room, with rubble in the corridors.

**How it works:** rooms are the regions of open floor (cells whose eight neighbours are all walkable), grown by one ring. The room holding `S` (else the top-left one) is the entrance, the room farthest from it by path is the boss room and the next farthest the treasure room; the rest draw a filler role. Centre items go nearest the room middle, wall items against a wall, and a blocking item is placed only if every walkable cell stays connected and it does not stand in a doorway. `dress_check` re-verifies the result independently.

**Use it for:** Turning a bare `bsp`, `rogue`, `sieve`, `lockkey`, `cyclic` or `floorplan` layout (or any `#`/`.` grid file) into a room you can read at a glance; `--range N` with `--gen` counts roles, items and rule breaks over seeds 1..N.

```
python skills/procwright/scripts/pcg.py dress --gen lockkey --seed 1 --png dress.png --out dressed.txt
python skills/procwright/scripts/pcg.py dress --gen bsp --range 20
```

Glyphs are punctuation, so lock and key letters from `lockkey`, `cyclic` and `mission` survive: `!` torch, `$` chest, `=` table, `_` chair, `~` bed, `"` bookshelf, `&` altar, `*` throne, `%` crate, `;` barrel, `:` coffin, `/` weapon rack, `^` fire pit, `,` rubble (passable). `--density` scales furniture per room, `--clutter N` puts rubble on 1 in N corridor cells (0 for none).

![dress](images/dress.png)

The image is `dress` on `lockkey --seed 1`: floors tinted by role (green entrance, red boss, yellow treasure, violet library, grey crypt), orange torches in the walls.

Over 20 seeds each of bsp, rogue, cave, sieve, lockkey, cyclic, mission, prefab, floorplan and walk at 60x30: 0 rule breaks, 20 distinct maps.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery-Levels) or the [Recipes](Recipes-Levels).
