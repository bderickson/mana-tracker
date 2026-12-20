# 🔮 Mana Tracker

A tiny web app for keeping track of mana during a tabletop game. Set your max, type in what a spell costs, hit **Cast**, and watch the gauge drain.

**Live:** [mana-tracker.vercel.app](https://mana-tracker.vercel.app)

<img src="assets/screenshot.png" alt="Mana Tracker showing a full 10 / 10 mana gauge" width="300">

## What is it?

It's the scrap of paper you'd normally scribble mana totals on, except it doesn't run out of eraser. One page, one number, one big thermometer that tells you at a glance how much juice you've got left.

- **Max Mana** sets the top of the gauge. Lower it below your current mana and current mana drops to match.
- **Cast** subtracts a spell's cost. If you can't afford it, you get "Not enough mana!" and nothing changes.
- **Reset** fills you back up to max (a long rest, if you like).
- **Enter** in the cost box casts too, so you never have to touch the mouse.

## How does it work?

It's a single `index.html` file: HTML, CSS and about 80 lines of plain JavaScript. There's no framework, no build step, no dependencies and no network calls.

| Piece | What it does |
|-------|--------------|
| `maxMana` / `currentMana` | The whole app state: two numbers in memory |
| `updateDisplay()` | Writes the numbers and sets the fill's height to `current / max` as a percentage |
| CSS `transition` | Animates the fill, so draining mana actually looks like draining |
| `Number.isInteger()` | Rejects decimals and things like `1e3` instead of silently rounding them |

Why so bare? It's a page you open at the table on whatever device is nearby. A single static file loads instantly, works offline once cached, and has nothing to keep updated.

> [!NOTE]
> State lives in memory only, so refreshing the page resets you to full. That's a feature until it isn't. Saving to `localStorage` would be an easy next step.

## Usage

### Run it locally

Nothing to install. Clone it and open the file:

```bash
git clone https://github.com/bderickson/mana-tracker.git
cd mana-tracker
open index.html   # macOS; use xdg-open on Linux or just double-click it
```

### Deploy it

Every push to `main` deploys to Vercel automatically. Since it's a static file, any static host works the same way.

## License

[MIT](LICENSE)
