# GRAPHICS.md — changing the look

All graphics are generated in code inside `index.html` — the city map, illustrated buildings, ticker tape, gauges, seat arcs, allocation donut, charts, journal meters, and the red/blue tile map. There are no image files to replace.

## What to edit

- **Colours and theme**: the CSS custom properties near the top of the `<style>` block drive the palette (backgrounds, surfaces, accent/gold, red/blue party colours, green/red price movement). Change them there first; most of the UI follows. Price movement is green-up/red-down everywhere — ticker, P&L, candles, MACD bars, and bullish/bearish signals.
- **Buildings and city scene**: inline SVG/CSS artwork in the city-map markup. Each building (Stock Exchange/Market, Congress, Treasury, News Tower, Deal Room, Journal, Country flag building) is a separate element — restyle or redraw them individually. The city map also carries a live journal strip and dock badges for countdowns/alerts.
- **Fonts**: Cinzel (display), Archivo (UI), IBM Plex Mono (numbers) via Google Fonts, with system fallbacks. Swap the font link and the `font-family` declarations to change typography.
- **Charts and gauges**: drawn with SVG/canvas from game state (price history, net-worth history, allocation donut, force gauges with green/amber/red zones, pressure meters). The ETF detail page adds candlesticks with MA5/10/20/60 lines, MACD (DIF/DEA/histogram), KD (K/D/J), and a 60-day range bar. The Market/detail ticker switcher is a compact row of six buttons (selected highlighted in gold, wrapping 3-per-row on phones).
- **Journal visuals**: election polling/electoral-projection bars in red/blue, stage progress, and the Green Transition ±100 tug-of-war meter with its eight stages. Their colours come from the same CSS variables (party red/blue, clean-energy green).
- **Private-equity visuals**: company cards, cap-table/ownership bars, owner lists, and dividend/leverage/M&A proposal panels in the Deal Room, including the below-5% teaser versus 5%+ unlocked states.
- **Tile map**: state tiles are positioned from the `US_TILES` data in the script; tile colours follow the red/blue party variables.

## Tips

- Keep the HUD, hint bar, and dock readable at phone width (~390px) — test any visual change there first, in portrait and landscape, with safe-area padding on every edge and touch targets of at least 44px.
- Call-out screens may scroll internally as one sheet on small phones; the main game screen should not scroll.
- All UI text is English; keep labels short enough for phone-width buttons and badges.
- The game must remain a single self-contained `index.html` with no build step. Avoid adding image assets; prefer inline SVG so the file stays portable.
