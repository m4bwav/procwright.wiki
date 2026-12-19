# Golf holes and courses

`golf`: the par (rolled 3, 4 or 5 at 2:5:2, or `--par`) picks a yardage band. A Catmull-Rom centre line runs from the tee through no dogleg (par 3), up to one (par 4) or one or two (par 5) to the green, and its measured length must give the same par again (up to 250 yards par 3, up to 470 par 4, longer par 5). Around the line go fairway of varying width (after a carry from the tee), rough, deep rough and trees from value noise; bunkers sit at the drive landing zone and beside the green, a pond may cross or flank the hole. Each hole is re-rolled until a shot graph reaches the green in regulation (par minus two shots): a shot carries 250 yards from tee or fairway, 200 from rough, 160 from deep rough, 120 from sand, and never lands in water or trees.

`golf_stats` re-checks a hole from its grid alone: one cup, a connected green, the regulation reach, and par against yardage. `--holes 18` deals a par-72 course (four par 3s, ten par 4s, four par 5s, never two par 3s in a row); `--range N` summarises par mix, yardage, doglegs, bunkers and water over seeds.

Text legend: `t` tee, `=` fairway, `,` rough, `:` deep rough, `^` trees, `S` sand, `~` water, `g` green, `o` cup; the green is at the top.

**Use it for:** endless golf and mini-golf games, a fresh course per run, sports-game level packs.

```
python skills/procwright/scripts/pcg.py golf --seed 3
python skills/procwright/scripts/pcg.py golf --seed 1 --holes 18 --stats
```

![golf](images/golf.png)

The image is seeds 1-4 (par 5, 3, 4, 5): tee red, fairway light green, rough and deep rough darker, trees darkest, sand, water blue, green and cup.

Same seed, same version, same output on every OS. See [Determinism](Determinism) and [Evaluation](Evaluation).

Back to the [Gallery](Gallery) or the [Recipes](Recipes).
