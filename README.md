# 🛡️ Tiny Guardian

A tiny, dependency-free browser game. Orbit a shield around a glowing core and
deflect incoming red shards before they break through. Survive as long as you
can — the game speeds up wave after wave.

## How to play

- Move your mouse (or drag on touch devices) around the core to rotate your
  green guardian shield.
- Red shards fly in from every direction — block them with the shield arc to
  score points.
- Missed shards cost a life. Lose all 3 lives and the core is breached.
- Every ~10 seconds the wave increases and shards spawn faster.

## Run it

No build step, no dependencies — just open the file in a browser:

```bash
git clone https://github.com/vikasrapaka-code/tiny-guardian-game.git
cd tiny-guardian-game
open index.html   # or double-click it, or serve it locally
```

Or serve it locally and play at `http://localhost:8000`:

```bash
python3 -m http.server 8000
```

You can also enable **GitHub Pages** for this repo (Settings → Pages → Deploy
from branch `main` / root) to get a shareable play link.

## Tech stack

- Vanilla HTML5 Canvas + JavaScript (no frameworks, no build tools)
- Single self-contained `index.html`

## Project structure

```
tiny-guardian-game/
├── index.html   # Game markup, styles, and logic (all in one file)
└── README.md
```

## Possible extensions

- Add sound effects and a background track
- Add power-ups (wider shield, slow-motion, extra life)
- Add a persistent high-score leaderboard (localStorage)
- Add boss waves with faster/larger shards
