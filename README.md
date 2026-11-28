# Jones Midnight Rangers

An arcade beat-em-up for three boys, played on iPads with no internet needed.

The Midnight King is spreading an endless night across the world. Seven lieutenants
carry the dark to seven corners of the earth. This is level 1 — the volcano, where
**Emberjaw** is burning away the last of the daylight.

## Playing it

Open the GitHub Pages address in **Safari** on the iPad, then Share → **Add to Home Screen**.
Open it once from the home screen while online; after that it works with the wifi off.

Pick a ranger colour and a difficulty on the title screen. All five rangers play
identically — the colour is just the colour.

## Controls

| control | what it does |
|---|---|
| left thumb pad | move in any direction |
| `hit` | three-hit combo — the third hit knocks enemies down |
| `jump` then `hit` | diving kick, strong and carries you across the screen |
| `jump`, hold **down**, then `hit` | ground pound — the only quick way through breakable rock |
| double-tap left or right | dash through a line of enemies |
| `spc` | screen-clearing blast, once the meter fills |

Getting knocked down gives you a moment of invincibility while you stand up,
so a crowd can't juggle you to death.

## The level

Five rooms. Three are locked arena fights, one is a run across lava, and the last
is Emberjaw, who has two phases — when he drops to half health the floor starts rising.

Enemies: **cinder grunts** swarm you, **magma hurlers** throw fire from a distance,
and **obsidian brutes** are armoured from the front and have to be knocked down or
hit from behind.

Three lives, unlimited continues, and you always restart at the room you died in.

## What is here

| file | what it does |
|---|---|
| `index.html` | the whole game — sprites, physics, enemies, sound |
| `sw.js` | keeps a copy on the iPad so it runs offline |
| `manifest.webmanifest` | makes it open full screen, in landscape, like an app |
| `icon-*.png` | the home screen icon |

Every sprite is drawn in code from pixel data, and the sound is synthesised at
runtime, so there are no image or audio files to load. That is what lets the
whole game live in one file and run with no network.

## Tuning the difficulty

The Easy and Normal numbers sit together in one function near the top of
`index.html`, called `T()`. Health, damage, enemy speed and attack cooldowns are
all there, so retuning after watching the boys play is a one-block edit.

## Updating the game

Replace `index.html`, then bump the version in `sw.js`:

```js
var CACHE = "midnight-rangers-v2";   // was v1
```

Without that bump the iPads keep playing the copy they already have.

## Still to come

Six more lieutenants — forest, city, desert, space, moon, and a gingerbread
level — plus a flying stage for space and a one-button skateboard stage.
