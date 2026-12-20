Items and sprites: pixel sprites, item icons and ray guns. One part of the [Gallery](Gallery); the others are in the sidebar.

## [Pixel sprites](Generator-sprite)

Seeded pixel characters, monsters and ships from mirrored half templates, each outlined and checked.

![sprite](images/sprite.png)

```sh
python skills/procwright/scripts/sprite.py sheet --seed 1 --count 16 --kind mix --png sprite.png
```

## [Item icons](Generator-icon)

Seeded 16x16 potions, swords, shields and gems from parametric mirrored shapes, coloured by material and rarity, each checked for its parts.

![icon](images/icon.png)

```sh
python skills/procwright/scripts/icon.py sheet --seed 1 --count 16 --kind mix --png icon.png
```

## [Ray guns from parts](Generator-raygun)

Sci-fi guns assembled from typed parts with rolled stats; the strip is the rarity, the bars the stats.

![raygun](images/raygun.png)

```sh
python skills/procwright/scripts/raygun.py sheet --seed 1 --count 8 --png raygun.png
```
