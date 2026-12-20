Items and sprites: pixel sprites, item icons and ray guns. One part of the [Recipes](Recipes); the others are in the sidebar.

## Pixel-art enemies, NPCs and ships

```
python skills/procwright/scripts/sprite.py sheet --seed 1 --count 16 --kind mix --png sprite.png
```

See [Pixel sprites](Generator-sprite).

## Inventory icons: potions, swords, shields, gems

```
python skills/procwright/scripts/icon.py sheet --seed 1 --count 16 --kind mix --png icon.png
```

See [Item icons](Generator-icon).

## Loot ray guns built from parts, with rarity and stats

```
python skills/procwright/scripts/raygun.py sheet --seed 1 --count 8 --png raygun.png
```

See [Ray guns from parts](Generator-raygun).
