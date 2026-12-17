# spot-difference-jiaxin

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/panzinuo9394-art/spot-difference-jiaxin/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/panzinuo9394-art/spot-difference-jiaxin/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

**嘉欣搵不同 · Spot the Difference** — a five-level spot-the-difference game
（茶餐廳早餐、海邊下午、夜市燈籠、公園野餐、嘉欣房間） in one self-contained
HTML file. Compare the two emoji scenes and click or tap every difference:
combo scoring, hints, timer, sound effects and confetti. Works with mouse,
touch and keyboard (1–5 level, H hint, R restart, N next, M sound), fully
offline, no dependencies and no external requests.

## Run it

```sh
# Play: open the game in any browser
open game/index.html        # or just double-click it

# Build the entry output (game + screenshots + dossier.json into out/)
node main.ts                # Node 22.18 or later
```

## Layout

- `main.ts` — entrypoint; copies `game/` and `screenshots/` to the output
  folder and writes `dossier.json`
- `game/index.html` — the whole game (inline CSS/JS/SVG)
- `screenshots/` — pictures of the game
- `LICENSE` — MIT

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
