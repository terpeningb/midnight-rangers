# Jones Midnight Rangers

An arcade beat-em-up for three boys, played on iPads with no internet needed.

The Midnight King is spreading an endless night across the world, and seven
lieutenants carry the dark to seven corners of the earth. Two of them are built
so far. Five rangers stand against the night.

## Playing it

Open the GitHub Pages address in **Safari** on the iPad, then Share → **Add to Home Screen**.
Open it once from the home screen while online; after that it works with the wifi off.

Every level is unlocked from the start — pick any one from the level screen. All
five rangers play identically, so the colour is just the colour.

## Levels

| # | level | lieutenant | what's different |
|---|---|---|---|
| 1 | the volcano | **Emberjaw** | lava pools, steam geysers, falling rock; at half health the lava creeps in from the back of the arena |
| 2 | gingerbread | **Gingersnap** | ice you slide on, snowdrifts that slow you, falling icicles; at half health the whole arena freezes over |

Eight more slots are waiting on the picker.

## Stars

Three per level, and they sort themselves by age — the youngest will collect the
first on every level, the oldest will go hunting for the third.

| star | how to get it |
|---|---|
| ★ | clear the level, on either difficulty |
| ★ | clear it on Normal |
| ★ | clear it without losing a single life |

Each level also counts how many times it has been beaten. Stars and counts live
on the iPad itself, so the three boys keep completely separate scoreboards and
nobody can wipe a brother's progress.

## Controls

| control | what it does |
|---|---|
| left thumb pad | move in any direction |
| `hit` | three-hit combo — the third hit knocks enemies down |
| `jump` then `hit` | diving kick, strong and carries you across the screen |
| `jump`, hold **down**, then `hit` | ground pound — the only quick way through a breakable barrier |
| double-tap left or right | dash through a line of enemies |
| `spc` | screen-clearing blast, once the meter fills |

Getting knocked down gives you a moment of invincibility while you stand up,
so a crowd can't juggle you to death.

## The enemies

Every level has the same three shapes in new clothes, so what the boys learn in
one level carries into the next:

- **swarm** — rushes you, dies in a couple of hits (cinder grunts; gingerbread men)
- **ranged** — hangs back and telegraphs a thrown shot by raising it overhead (magma hurlers; snowmen)
- **heavy** — armoured from the front, has to be knocked down or hit from behind; the bright panel on its chest is the armour (obsidian brutes; nutcrackers)

Each level ends with a lieutenant who has two phases and three attacks: a ground
shockwave to jump, an arcing throw to step away from, and a charge to avoid.

## What is here

| file | what it does |
|---|---|
| `index.html` | the whole game — every level, sprite, enemy and sound |
| `sw.js` | keeps a copy on the iPad so it runs offline |
| `manifest.webmanifest` | makes it open full screen, in landscape, like an app |
| `icon-*.png` | the home screen icon |

Every sprite is drawn in code from pixel data and the sound is synthesised at
runtime, so there are no image or audio files to load. That is what lets the
whole game live in one file and run with no network.

## Adding a level

Levels are data. Add an entry to `LEVELS` with its rooms, a theme, which sprite
set each of the three enemy roles uses, and a boss from `BOSSES`. The picker,
the stars and the save file all pick it up automatically. A new boss needs a
sprite and an entry in `BOSSES`; the three attack primitives are shared.

## Tuning the difficulty

The Easy and Normal numbers sit together in one function near the top of
`index.html`, called `T()`. Health, damage, enemy speed and attack cooldowns are
all there, so retuning after watching the boys play is a one-block edit.

## Updating the game

Replace `index.html`, then bump the version in `sw.js`:

```js
var CACHE = "midnight-rangers-v3";   // was v2
```

Without that bump the iPads keep playing the copy they already have.
