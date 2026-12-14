# The Ledger & the Lobby

**An investment game about money, macroeconomics, and political power.**

You start with **$10,000 and 5 points of political influence** in the United States. Trade industry ETFs long or short, park profits in US Treasury bonds, buy influence in Congress, propose your own laws, take stakes in private companies, and shape long-term national storylines — then profit from the very markets your politics move.

Buy the sector first. Then buy the law.

## How to play

Open `index.html` in any modern browser — phone or desktop. There is no build step and nothing to install. The game runs from a single file.

From the city map, tap a building (or use the dock) to open its screen:

- **Market** — trade six US industry ETFs; small ticker buttons switch which ETF you are viewing
- **Portfolio** — allocation, holdings, short positions, private-equity stakes, P&L, bonds, and trading costs in one place
- **Deals** — the private-equity Deal Room
- **Congress** — follow the current bill, flip seats, or propose your own policy
- **Treasury** — buy bonds and political influence
- **News** — macro forces, causal chains, and the news wire
- **Journal** — long-term developing events: the Presidential Election and the Green Transition
- **Country** — a dossier on the United States: demographics, the red/blue map, resources, industries, and party profiles

Time controls are always in the HUD: pause, step one day, or run at three speeds. ETF prices move every day; bills crawl through Congress over about three weeks; journals develop over months.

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
- Prices are **green when they rise and red when they fall**

Tap any ETF for its detail page: daily price and change, open/high/low/close, a candlestick chart with MA5/10/20/60 moving averages, MACD, KD, the 60-day high and low, bullish and bearish reversal signals, and news related to that sector.

### Short selling

You can also **short** any ETF — sell at the bid now, cover at the ask later, and profit if the price falls. Shorting is not free:

- The daily borrow fee is the **risk-free rate (the Federal Reserve policy rate) plus a risk premium that depends on your asset size**: +6.00% a year below $15k net worth, falling to +4.50% at $15k, +3.00% at $30k, +2.00% at $50k, and +1.25% at $100k. Bigger players borrow more cheaply.
- **50% initial margin** limits your short exposure to about twice your net worth.
- **30% maintenance margin**: if your equity falls below 30% of your short exposure, all shorts are forcibly covered — a margin call. Watch the ticket's margin breakdown before you short, especially into a rising sector.

## The economy

Five macro forces move prices: **interest rate, inflation, growth, sentiment, and energy prices**. They interact **nonlinearly** — each has a neutral zone where it pushes nothing, and beyond its threshold the pressure grows with the square of the excess, accumulating day by day:

- The policy rate is neutral between **3–5%**. At 6% it exerts 1 unit of cooling pressure, at 7% it exerts 4, at 8% it exerts 9. Below 3%, the same squared boost runs in reverse: cheap money, bubble risk.
- High rates gradually cool growth and inflation and dampen sentiment; the Federal Reserve sets rates every 30 days, and its hike odds grow with the square of inflation above 3%.
- Growth below zero is a cliff — recession hits sentiment disproportionately. Overheating growth feeds inflation.
- Large energy moves push inflation up and growth down, helping some sectors and hurting others.

The News Tower shows the causal arrows, zoned gauges, pressure meters, and live hike/cut odds, so you can position *before* a threshold is crossed. The news wire also carries world and climate shocks — foreign government policies, central-bank moves abroad, trade controls, heatwaves, hurricanes, droughts, and climate deals — that move sectors and forces at home.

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

Influence is bought with cash at an escalating price (starting at $250 per point). Winning a vote you backed pays through the move in the ETFs you hold, not in influence. Before you spend, the game shows what the law does to each ETF if it passes or fails — and how exposed your portfolio is.

### Propose your own policy

You do not have to wait for bills to arrive. The Congress **proposal desk** offers policies you can table yourself — including sector-hurting laws that pair nicely with a short position. Selecting one first gives you a free glimpse of its support structure: estimated red and blue support, a whip-count range, which blocs lean which way, and your own net long/short exposure. Tabling it costs influence, reveals the exact count, and sends it to a vote over the following weeks.

## Bonds

Park cash in 30 / 90 / 180-day US Treasury bonds. Yields follow the policy rate, so buying right after a rate rise locks in a better return while equities suffer.

## Private equity

Once you have grown your wealth, the **Deal Room** opens: six fictional private companies, one per sector. Private equity takes real money — opening stakes cost roughly $24k–$33k, so it is locked at the start of the game — and investing does **not** mean control. Your first purchase is only a small minority stake of a few percent.

- **Below 5%** ownership you see only a teaser: sector, rough valuation, headline growth and risk, and top-ups are negotiated through a broker.
- **At 5% or more** the books open: exact valuation and financials, the cap table, and the named owners. From there you negotiate stake-by-stake with individual owners, offering price premiums and spending influence to persuade them to sell. Owners counteroffer, refuse, and need time before you can approach them again. Majority control takes substantial money and influence.
- Each company decides three kinds of policy, Congress-style, by stake-weighted owner votes you can join and influence once you hold 5% or more:
  - **Dividend policy** — regular none/low/high, or a special one-off dividend
  - **Leverage policy** — low/moderate/high debt, costed at the policy rate plus a company premium
  - **M&A** — acquire a smaller target, funded by cash or debt, with synergy upside and overpaying risk
- Stakes are illiquid: valuations are marked monthly with sector, macro, and legal conditions; dividends arrive quarterly; selling back means a discount and a lock-up. Your stakes flow into your portfolio and net worth.

## Journals: long-term storylines

The **Journal** tracks slow-moving national storylines, in the style of grand-strategy journal entries. Each journal has stages, a progress meter, ongoing modifiers, and decisions specific to that storyline that cost money or influence, with cooldowns and diminishing returns. You can tilt these stories, but not simply buy them.

### Presidential Election

A roughly 16-month cycle through primaries, conventions, debates, the final stretch, election day, and inauguration. Red/blue polling and the Electoral College projection move with growth, inflation, sentiment, laws, the green transition, and your actions. Each side's platform has sector tailwinds and headwinds, so you can position your portfolio before the result.

Your decisions include donating to a campaign, endorsing a candidate, funding swing-state advertising, hosting a fundraiser, and commissioning opposition research — cheaper, but with scandal backfire risk. Costs escalate as election day nears. The winner shifts Congress's lean and bill agenda and applies term-long sector modifiers; backing the winner earns influence, backing the loser leaves the cost sunk. Then a new cycle begins.

### The Green Transition

Environmental protection as a tug-of-war. Supporting it builds momentum and interest in clean energy — a CLEN tailwind at a small cost to growth. Opposing it boosts growth and industrials faster, at the price of a CLEN headwind and more frequent climate shocks. Climate news, clean-energy performance, laws, elections, and your paid decisions on either side move the meter through its stages, and reaching either end starts a new cycle with higher stakes.

Journal modifiers feed into ETF odds, growth, Congress bill selection, proposal support, and private-equity valuations — so the long game and the daily market are the same game.

## A note on the setting

The country dossier uses real, sourced figures (Census Bureau, BEA, BLS, EIA, FEC, CBO, IMF), each labelled with its year. The 20-seat Congress, the ETFs, the private companies, candidates, and all prices and events are a playable simplification.

*This is a game, not investment advice. All securities are fictional.*

## Tech

A single self-contained `index.html` — HTML, CSS, and JavaScript with no dependencies and no build step (web fonts load if online, with graceful fallback offline). It is designed for iPhone, Android, and desktop web. See `AGENTS.md` for notes on editing the game and `GRAPHICS.md` for changing its look.
