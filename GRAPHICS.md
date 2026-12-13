# GRAPHICS.md — changing the look

All graphics are generated in code inside `index.html` — the city map, illustrated buildings, ticker tape, gauges, seat arcs, allocation donut, charts, and the red/blue tile map. There are no image files to replace.

## What to edit

- **Colours and theme**: the CSS custom properties near the top of the `<style>` block drive the palette (backgrounds, surfaces, accent/gold, red/blue party colours, green/red price movement). Change them there first; most of the UI follows.
- **Buildings and city scene**: inline SVG/CSS artwork in the city-map markup. Each building (Stock Exchange, Congress, Treasury, News Tower, Country flag building) is a separate element — restyle or redraw them individually.
- **Fonts**: Cinzel (display), Archivo (UI), IBM Plex Mono (numbers) via Google Fonts, with system fallbacks. Swap the font link and the `font-family` declarations to change typography.
- **Charts and gauges**: drawn with SVG/canvas from game state (price history, net-worth history, allocation donut, force gauges with green/amber/red zones, pressure meters). Their colours come from the same CSS variables.
- **Tile map**: state tiles are positioned from the `US_TILES` data in the script; tile colours follow the red/blue party variables.

## Tips

- Keep the HUD, hint bar, and dock readable at phone width (~390px) — test any visual change there first.
- Price-up/price-down colours are also used in the ticker and P&L figures; if you change them, check both places.
- The game must remain a single self-contained `index.html` with no build step. Avoid adding image assets; prefer inline SVG so the file stays portable.
