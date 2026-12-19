## The promise

The same command, seed and `pcg.py` version give byte-identical output. `pcg.py` gets there by keeping every decision on integers, hashing with blake2b instead of Python's per-process `hash()`, and never touching the global `random` module. The skill teaches the same rules for your own generators: one stream per subsystem, coordinate hashing for chunked worlds, and a version number on every generator.

What has been run: Windows 11 with Python 3.14.6. Linux, macOS and older Pythons are not tested yet.

## determinism

Runs any `pcg.py` command twice and compares the SHA-256 of the two outputs.

```sh
python pcg.py determinism bsp --seed 4
```

```text
{"deterministic": true, "sha256": ["e7d26200826e3d36d8e17be5b11d1812b2dcac257ada34e725eb76187c53e609", "e7d26200826e3d36d8e17be5b11d1812b2dcac257ada34e725eb76187c53e609"]}
```

Two runs in one process on one machine prove repeatability, not portability. To prove portability, run the same command on another OS or Python and compare the hash.

## chunks

A chunked world must give the same field whatever order its chunks are made in. `chunks` builds a noise field in shuffled chunk order and compares it cell by cell with the field built whole.

```sh
python pcg.py chunks --seed 9 --kind simplex
```

```text
{"kind": "simplex", "chunks": 16, "chunk_size": 16, "mismatched_cells": 0, "order_independent": true}
```

## Sub-seeds

`seed` turns a master seed and labels into a sub-seed, so adding a new subsystem never shifts the streams of the old ones. See [Commands](Commands#seed).

## When output moves

A release that changes any seeded output bumps the minor version and says which outputs moved; see [Versions](Versions).
