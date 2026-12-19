# City streets by road growth

`streets`: Grows a city street network the Parish-Mueller way: highways and side streets extend from a queue, and local constraints snap a new segment to a nearby node, cut it at a crossing, extend it onto a road it nearly reaches, or drop it when it would meet a road at under 30 degrees. The result is a planar graph; blocks come from its faces by a half-edge walk. `--field grid|radial|mix` steers streets along a tensor field, `--lots` cuts building lots along every block edge with a `floorplan` in each, door facing the street. Checks cover crossings, components and Euler's formula.

**Use it for:** Town and city layouts, block and lot maps for a city builder or an urban level.

```
python skills/procwright/scripts/pcg.py streets --seed 1 --out streets.png
```

![streets](images/streets.png)

The image is `streets --seed 1 --out`: blocks tinted, highways yellow.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
