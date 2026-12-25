# Frog pals

A small retro 2D RPG about frogs, written in short, easy words for early readers (around age 6).

Pick a hero, walk in the tall grass, solve adding questions to make frog pals, win 3 stars and meet the Frog King. There are 12 frogs to find.

## Play

Open `index.html` in a browser. There is nothing to build or install.

| | Touch | Keyboard |
|---|---|---|
| Walk / choose | Arrow pad | Arrow keys or WASD |
| OK / talk | OK | Enter, Space or Z |
| Frogs / back | Frogs | X, B or Escape |

## How it works

- Everything is in `index.html`: styles, pixel art (drawn in code), sound and game logic.
- The only outside request is to Google Fonts (Andika and Pixelify Sans). Without it, the game uses a fallback font.
- Each hero has a separate saved game in the browser's `localStorage`, on that device only.

## Things to change

All of these are in the script in `index.html`:

- `MAP`: the world, one letter per square
- `NPC`: the people, what they say and their frogs
- `F`: the frogs, their types and colors
- `LOW` and `HIGH`: which wild frogs live in each area
- `sum()`: how hard the adding questions are

## Deploy

Copy `index.html` to any web server, for example:

```
scp index.html root@YOUR_IP:/var/www/html/frogs/
```
