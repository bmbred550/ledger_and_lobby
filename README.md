# The Ledger & the Lobby

**An investment game about money, macroeconomics, and political power.**

You start with **$10,000 and 5 points of political influence** in the United States. Trade industry ETFs, park profits in US Treasury bonds, and spend your winnings buying influence in Congress — then use that influence to pass (or block) laws that move the very markets you are invested in.

Buy the sector first. Then buy the law.

## How to play

Open `index.html` in any modern browser — phone or desktop. There is no build step and nothing to install. The game runs from a single file.

From the city map, tap a building to open its screen:

- **Stock Exchange** — trade six US industry ETFs
- **Congress** — follow the current bill and flip seats
- **Treasury** — buy bonds and political influence
- **News Tower** — macro forces, causal chains, and the news wire
- **Country** — a dossier on the United States: demographics, the red/blue map, resources, industries, and party profiles
- **Portfolio** — allocation, holdings, P&L, bonds, and trading costs in one place

Time controls are always in the HUD: pause, step one day, or run at three speeds. ETF prices move every day; bills crawl through Congress over about three weeks.

## The market

Six industry ETFs instead of single companies:

| Ticker | ETF | Typical spread |
| --- | --- | --- |
| TECH | US Technology | 0.08% |
| FIN | US Financials | 0.08% |
| HLTH | US Healthcare | 0.10% |
| CONS | US Consumer | 0.12% |
| INDU | US Industrials | 0.15% |
| CLEN | US Clean Energy | 0.45% |

Trading has friction, like real markets:

- You **buy at the ask** and **sell at the bid**
- Commission is **0.10%** per trade (minimum $0.50); bonds and influence are commission-free
- Spreads **widen up to 3.5×** when sentiment is fearful or the day's move is large
- The trade ticket shows spread cost, commission, total, and your break-even move before you confirm
- Your portfolio is valued at bid — what you would actually get if you sold

## The economy

Five macro forces move prices: **interest rate, inflation, growth, sentiment, and energy prices**. They interact **nonlinearly** — each has a neutral zone where it pushes nothing, and beyond its threshold the pressure grows with the square of the excess, accumulating day by day:

- The policy rate is neutral between **3–5%**. At 6% it exerts 1 unit of cooling pressure, at 7% it exerts 4, at 8% it exerts 9. Below 3%, the same squared boost runs in reverse: cheap money, bubble risk.
- High rates gradually cool growth and inflation and dampen sentiment; the Federal Reserve sets rates every 30 days, and its hike odds grow with the square of inflation above 3%.
- Growth below zero is a cliff — recession hits sentiment disproportionately. Overheating growth feeds inflation.
- Large energy moves push inflation up and growth down, helping some sectors and hurting others.

The News Tower shows the causal arrows, zoned gauges, pressure meters, and live hike/cut odds, so you can position *before* a threshold is crossed.

## Congress and influence

Congress has **20 seats** (roughly 12 red-leaning, 8 blue-leaning, compressed from the real 2024 result). **11 seats pass a bill**; 10–10 fails. One bill at a time moves through committee → debate → amendments → vote over about three weeks.

For each bill you choose to **support** or **block**, then flip seats with political influence. Flipping costs squares:

| Seats flipped | Total influence |
| --- | --- |
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |
| 5 | 25 |

Influence is bought with cash at an escalating price (starting at $250 per point), and winning a vote you backed earns +2 influence. Before you spend, the game shows what the law does to each ETF if it passes or fails — and how exposed your portfolio is.

## Bonds

Park cash in 30 / 90 / 180-day US Treasury bonds. Yields follow the policy rate, so buying right after a rate rise locks in a better return while equities suffer.

## A note on the setting

The country dossier uses real, sourced figures (Census Bureau, BEA, BLS, EIA, FEC, CBO, IMF), each labelled with its year. The 20-seat Congress, the ETFs, and all prices and events are a playable simplification.

*This is a game, not investment advice. All securities are fictional.*

## Tech

A single self-contained `index.html` — HTML, CSS, and JavaScript with no dependencies and no build step (web fonts load if online, with graceful fallback offline). See `AGENTS.md` for notes on editing the game and `GRAPHICS.md` for changing its look.
