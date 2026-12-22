<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `planet.py` 0.106.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`make`](#make) | one planet |
| [`sheet`](#sheet) | contact sheet of archetypes |
| [`check`](#check) | physical checks on archetypes (regenerates at low res) |
| [`list`](#list) | the archetypes and their parameters |
| [`ground`](#ground) | base-site views at ground level (several sites) |
| [`profile`](#profile) | ColonyTerrainProfile JSON for a 2D colony backdrop at a site |
| [`cubemap`](#cubemap) | six cube faces (+ strip, + LOD tiles) of height, albedo, emission, normal |
| [`orbit`](#orbit) | low-orbit view with the curved limb |
| [`space`](#space) | the ship's view: planet, star, optional moon |

## make

One planet

<details><summary>Usage and options</summary>

```text
usage: planet.py make [-h] [--seed SEED] [--width WIDTH] [--out OUT] [--size SIZE] [--no-erosion]
                      [--no-surface]
                      {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

positional arguments:
  {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

options:
  -h, --help            show this help message and exit
  --seed SEED
  --width WIDTH
  --out OUT
  --size SIZE
  --no-erosion
  --no-surface
```

</details>

## sheet

Contact sheet of archetypes

<details><summary>Usage and options</summary>

```text
usage: planet.py sheet [-h] [--arch ARCH] [--seed SEED] [--width WIDTH] [--out OUT] [--size SIZE]
                       [--no-surface]

options:
  -h, --help     show this help message and exit
  --arch ARCH
  --seed SEED
  --width WIDTH
  --out OUT
  --size SIZE
  --no-surface
```

</details>

## check

Physical checks on archetypes (regenerates at low res)

<details><summary>Usage and options</summary>

```text
usage: planet.py check [-h] [--arch ARCH] [--seed SEED] [--width WIDTH]

options:
  -h, --help     show this help message and exit
  --arch ARCH
  --seed SEED
  --width WIDTH
```

</details>

## list

The archetypes and their parameters

<details><summary>Usage and options</summary>

```text
usage: planet.py list [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## ground

Base-site views at ground level (several sites)

<details><summary>Usage and options</summary>

```text
usage: planet.py ground [-h] [--seed SEED] [--width WIDTH] [--out OUT] [--views VIEWS] [--w W]
                        [--h H] [--site {auto,land,shore,ocean}] [--sun-el SUN_EL]
                        [--sun-az SUN_AZ] [--eye EYE] [--lat LAT] [--lon LON] [--az AZ] [--pano]
                        [--hfov HFOV]
                        {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

positional arguments:
  {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

options:
  -h, --help            show this help message and exit
  --seed SEED
  --width WIDTH
  --out OUT
  --views VIEWS
  --w W
  --h H
  --site {auto,land,shore,ocean}
  --sun-el SUN_EL
  --sun-az SUN_AZ
  --eye EYE             camera height in metres (3 = standing, 30 = tower)
  --lat LAT
  --lon LON
  --az AZ
  --pano                cylindrical panorama (e.g. --w 2880 --h 540 for a side-view backdrop)
  --hfov HFOV           horizontal field of view, degrees (70 flat, 150 pano)
```

</details>

## profile

ColonyTerrainProfile JSON for a 2D colony backdrop at a site

<details><summary>Usage and options</summary>

```text
usage: planet.py profile [-h] [--seed SEED] [--width WIDTH] [--lat LAT] [--lon LON] [--out OUT]
                         {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

positional arguments:
  {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

options:
  -h, --help            show this help message and exit
  --seed SEED
  --width WIDTH
  --lat LAT
  --lon LON
  --out OUT             write JSON here (default: stdout)
```

</details>

## cubemap

Six cube faces (+ strip, + LOD tiles) of height, albedo, emission, normal

<details><summary>Usage and options</summary>

```text
usage: planet.py cubemap [-h] [--seed SEED] [--width WIDTH] [--out OUT] [--face FACE] [--lod LOD]
                         {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

positional arguments:
  {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

options:
  -h, --help            show this help message and exit
  --seed SEED
  --width WIDTH
  --out OUT
  --face FACE           face edge in pixels (default width/4)
  --lod LOD             quadtree levels of tiles to write per face
```

</details>

## orbit

Low-orbit view with the curved limb

<details><summary>Usage and options</summary>

```text
usage: planet.py orbit [-h] [--seed SEED] [--width WIDTH] [--out OUT] [--alt ALT] [--lat LAT]
                       [--lon LON] [--heading HEADING] [--w W] [--h H]
                       {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

positional arguments:
  {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

options:
  -h, --help            show this help message and exit
  --seed SEED
  --width WIDTH
  --out OUT
  --alt ALT             altitude km
  --lat LAT
  --lon LON
  --heading HEADING
  --w W
  --h H
```

</details>

## space

The ship's view: planet, star, optional moon

<details><summary>Usage and options</summary>

```text
usage: planet.py space [-h] [--seed SEED] [--width WIDTH] [--out OUT] [--dist DIST]
                       [--phase PHASE] [--star {M,K,G,F,A}] [--star-deg STAR_DEG]
                       [--moon {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}]
                       [--w W] [--h H]
                       {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

positional arguments:
  {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}

options:
  -h, --help            show this help message and exit
  --seed SEED
  --width WIDTH
  --out OUT
  --dist DIST           camera distance in planet radii
  --phase PHASE         0 full, 90 half, 150 crescent
  --star {M,K,G,F,A}
  --star-deg STAR_DEG
  --moon {earthlike,superearth,moon,mars,venus,lava,deadworld,europa,ocean,hycean,snowball,eyeball,desert,carbon,mercury,callisto,ganymede,io,titan,enceladus,pluto,jupiter,saturn,neptune,uranus,hotjupiter}
  --w W
  --h H
```

</details>
