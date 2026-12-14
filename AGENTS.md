# AGENTS.md — editing The Ledger & the Lobby

Notes for AI coding tools (and humans) modifying this game.

## Structure

- Everything is in **`index.html`**: markup, CSS, and JavaScript in one self-contained file. No build step, no dependencies (Google Fonts only, with system-font fallback).
- Keep it that way: edits should preserve the single-file, open-and-play property and work on iPhone, Android, and desktop web. Size the game with visualViewport plus dvh/svh/vh fallbacks, respect safe-area insets on every edge, keep touch targets at least 44px, and stay fluid down to a 320px-wide screen.
- The UI is a fixed 2D game screen — a city map home screen with call-out screens (Market, Portfolio, Deals/Deal Room, Congress, Treasury, News, Journal, Country, Help), a HUD with time controls, a ticker tape, a hint bar, and a bottom dock. Secondary screens may scroll internally as one sheet on small phones. Do not turn it back into a scrolling page.
- All UI text is in English. Price colours are green for rises and red for falls, including candles, MACD bars, P&L, and bullish/bearish signals.

## Where things live

Search `index.html` for these definitions and systems:

- `STOCK_DEFS` — the six industry ETFs (TECH, FIN, HLTH, CONS, INDU, CLEN): names, starting prices, volatility, factor sensitivities, base spreads.
- `BILL_DEFS` — bills: starting support, pass/fail effects per ETF and on macro forces.
- `EVENTS` — news events (including world/climate shocks) and their force/price effects.
- `BOND_TERMS` — Treasury bond maturities and yield rules.
- `US_TILES` — the red/blue tile-map data for the country dossier (50 states + DC).
- Short selling — borrow fee, margin checks, and forced cover (search `forcedCoverCheck`, `shortMarginOk`, borrow premium tiers).
- Proposal desk — player-tabled policies, support glimpse, whip counts (search proposal/glimpse).
- ETF detail page — seeded OHLC history, candlesticks, MA5/10/20/60, MACD, KD, 60-day range, reversal signals (search MACD/KD/candle).
- Private equity — Deal Room companies, cap tables, owner negotiation, dividend/leverage/M&A votes (search private equity / Deal Room).
- Journals — Presidential Election cycle and Green Transition meter, stages, decisions, modifiers (search journal/election/green).
- Net-worth history — `nwHistory` and the Portfolio chart.

## Core mechanics — preserve unless asked

- **Time**: prices move daily; bills take ~3 weeks (committee → debate → amendments → vote); journals develop over months. Pause / step / three speeds.
- **Nonlinear macro model**: forces (rate, inflation, growth, sentiment, energy) have neutral zones; beyond thresholds, pressure grows with the square of the excess and accumulates as a lagged daily stock. Rate neutral 3–5% (6% = 1 unit, 7% = 4, 8% = 9 capped; symmetric boost below 3%). Fed decides every 30 days; hike odds grow with the square of inflation above 3%. Keep effects bounded with mean reversion so the economy cannot death-spiral.
- **Trading costs**: buy at ask, sell at bid; base spreads TECH/FIN 0.08%, HLTH 0.10%, CONS 0.12%, INDU 0.15%, CLEN 0.45%, widening up to 3.5× in fear or large moves; commission 0.10%, min $0.50; portfolio valued at bid; ticket shows spread cost, commission, and break-even. Market and ETF detail screens have a compact six-ticker switcher (selected highlighted, remembered on return, wrapping 3-per-row on phones).
- **Short selling**: short at bid, cover at ask. Daily borrow fee = policy/risk-free rate + asset-size premium (+6.00% under $15k net worth, +4.50% from $15k, +3.00% from $30k, +2.00% from $50k, +1.25% from $100k). 50% initial margin, 30% maintenance; below maintenance all shorts are forcibly covered at ask plus commission, with a news record and toast. Long and short positions in the same ETF are mutually exclusive.
- **Congress**: 20 seats, 11 to pass, 10–10 fails, ~12 red / 8 blue. Seat flipping costs squares in total (1 seat = 1, 2 = 4, 3 = 9, 4 = 16, 5 = 25 influence). Start: $10,000 + 5 influence; influence from $250/point rising ~10%/point; winning a backed vote grants no influence — the payoff is the ETF move. The proposal desk lets the player glimpse a policy's support structure for free, then table it for 2–5 influence (exact count revealed, vote in 2–3 weeks, 30-day cooldown); the glimpse must not re-roll on repeated viewing.
- **ETF detail**: 130 seeded daily OHLC candles so MA60/MACD/KD and the 60-day range are meaningful on day one, then one new candle per in-game day. Signals include MACD golden/death cross, KD overbought/oversold reversal, breaks of MA20 and of the 60-day high/low.
- **Private equity**: six fictional companies (one per sector), opening stakes 2.9–4.4% costing roughly $24k–$33k — locked from the $10,000 start, minority only. Below 5% only a teaser plus broker top-ups; at 5%+ exact financials, cap table, and named owners unlock, and stakes are negotiated owner-by-owner with price premiums and influence, counteroffers, rejections, and cooldowns. Company decisions are only dividend policy (regular none/low/high or special), leverage policy (low/moderate/high, costed at policy rate plus company premium), and M&A (generated targets, cash- or debt-funded), decided by stake-weighted votes with support preview; one active proposal per company. Stakes are illiquid: monthly marks, quarterly dividends, discounted sell-backs with lock-ups; they count in portfolio/net worth.
- **Journals**: Victoria 3-style long-term entries with stages, progress, ongoing modifiers, history log, and entry-specific decisions costing money/influence with cooldowns and diminishing returns. Presidential Election: ~16-month cycle (primaries → conventions → debates → final stretch → election day → inauguration → new cycle); polling/electoral projection driven by growth, inflation, sentiment, laws, green transition, and player decisions (donate, endorse, swing-state ads, fundraiser, opposition research with backfire risk; costs escalate near election day); winner shifts Congress lean/agenda and term-long sector modifiers, backing the winner rewards influence. Green Transition: ±100 tug-of-war through eight stages; supporting builds CLEN momentum at a small growth drag, opposing boosts growth and INDU/CONS faster with a CLEN headwind and more frequent climate shocks; reaching either end cycles with escalating stakes. Journal modifiers feed ETF odds, growth, bill selection, proposal support, and PE marks. Stage changes fire news/toasts/badges.
- **Country dossier**: real US figures, each labelled with year and source. If you update a stat, update its label too. Party profiles stay neutral and tied to bill types.

## Balance guidance

- Flipping 2 seats should be affordable early, 3 a mid-game goal, 5 very expensive.
- Trading costs should discourage daily churn without punishing normal rebalancing.
- Short borrow premiums should make small players think twice and reward growing asset size; margin calls should be a real risk of max-margin shorts, not a routine event.
- Private equity is late-game: the first stake should require real wealth growth, and control should take substantial money and influence. Owner negotiation odds/premiums are the main tuning knob.
- Journal decisions should tilt outcomes, not buy them: keep cooldowns, diminishing returns, and escalating costs, especially near election day.
- ETFs have lower idiosyncratic noise than single stocks; sector factor sensitivity should stay readable so players can learn the macro model.

## Testing

Open `index.html` in a browser (or serve the folder with any static server). Check at phone width (~390px, portrait and landscape) and desktop: no page scrolling, no mobile overflow, no overlapping HUD, every building/dock screen opens and closes, the ticker switcher updates Market and detail screens, a trade/short ticket's cost breakdown matches the cash deducted, Congress shows 20 seats with 11-to-pass labelling, a proposal glimpse is stable, private-equity opening stakes are unaffordable at $10,000 and crossing 5% unlocks the books, and journals advance stages and resolve (simulate long horizons headlessly where possible — election cycle, both green-transition branches, margin-call forced cover, and several hundred days with no NaN/undefined values).
