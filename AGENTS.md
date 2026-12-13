# AGENTS.md — editing The Ledger & the Lobby

Notes for AI coding tools (and humans) modifying this game.

## Structure

- Everything is in **`index.html`**: markup, CSS, and JavaScript in one self-contained file. No build step, no dependencies (Google Fonts only, with system-font fallback).
- Keep it that way: edits should preserve the single-file, open-and-play property and work on phone and desktop.
- The UI is a fixed 2D game screen — a city map home screen with call-out screens (Stock Exchange, Congress, Treasury, News Tower, Country, Portfolio, Help), a HUD with time controls, a ticker tape, a hint bar, and a bottom dock. Do not turn it back into a scrolling page.

## Where things live

Search `index.html` for these definitions:

- `STOCK_DEFS` — the six industry ETFs (TECH, FIN, HLTH, CONS, INDU, CLEN): names, starting prices, volatility, factor sensitivities, base spreads.
- `BILL_DEFS` — bills: starting support, pass/fail effects per ETF and on macro forces.
- `EVENTS` — news events and their force/price effects.
- `BOND_TERMS` — Treasury bond maturities and yield rules.
- `US_TILES` — the red/blue tile-map data for the country dossier (50 states + DC).

## Core mechanics — preserve unless asked

- **Time**: prices move daily; bills take ~3 weeks (committee → debate → amendments → vote). Pause / step / three speeds.
- **Nonlinear macro model**: forces (rate, inflation, growth, sentiment, energy) have neutral zones; beyond thresholds, pressure grows with the square of the excess and accumulates as a lagged daily stock. Rate neutral 3–5% (6% = 1 unit, 7% = 4, 8% = 9 capped; symmetric boost below 3%). Fed decides every 30 days; hike odds grow with the square of inflation above 3%. Keep effects bounded with mean reversion so the economy cannot death-spiral.
- **Trading costs**: buy at ask, sell at bid; base spreads TECH/FIN 0.08%, HLTH 0.10%, CONS 0.12%, INDU 0.15%, CLEN 0.45%, widening up to 3.5× in fear or large moves; commission 0.10%, min $0.50; portfolio valued at bid; ticket shows spread cost, commission, and break-even.
- **Congress**: 20 seats, 11 to pass, 10–10 fails, ~12 red / 8 blue. Seat flipping costs squares in total (1 seat = 1, 2 = 4, 3 = 9, 4 = 16, 5 = 25 influence). Start: $10,000 + 5 influence; influence from $250/point rising ~10%/point; winning a backed vote +2 influence.
- **Country dossier**: real US figures, each labelled with year and source. If you update a stat, update its label too. Party profiles stay neutral and tied to bill types.

## Balance guidance

- Flipping 2 seats should be affordable early, 3 a mid-game goal, 5 very expensive.
- Trading costs should discourage daily churn without punishing normal rebalancing.
- ETFs have lower idiosyncratic noise than single stocks; sector factor sensitivity should stay readable so players can learn the macro model.

## Testing

Open `index.html` in a browser (or serve the folder with any static server). Check at phone width (~390px) and desktop: no page scrolling, no overlapping HUD, every building/dock screen opens and closes, a trade ticket's cost breakdown matches the cash deducted, and Congress shows 20 seats with 11-to-pass labelling.
