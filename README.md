# Lou's Room & Desk (v1.1)

A self-contained, single-file Three.js (`r128`) 3D model of my office room and L-shaped desk baseline (`lou_desk_empty_shell.html`).

## Current Baseline
- **Stack:** Single-file HTML, Three.js `r128` (`OrbitControls`), Tailwind CSS (CDN), `PCFSoftShadowMap`, `sRGBEncoding`, with WebGL/CDN error fallback.
- **Room:** Carpeted floor, clear chair mat, back wall (`z = -0.8`), left wall with window/blinds cutout, baseboards, and espresso door.
- **Desk & Legs:**
  - L-shaped dark espresso desktop with 45° corner seam and left-wall apron brace
  - IKEA Alex 5-drawer height: `0.620m`
  - **BQLZR N11345** riser legs: `0.104m` (`0.004m` base plate + 4 screws, `0.080m` stainless cylinder `r = 0.025m`, `0.020m` ribbed black ABS cap)
  - Desktop underside: `0.724m`, thickness: `0.035m`, top: `0.759m`
  - Middle Alex: `(-0.22, 0, -0.22)`, `45°` rotation, 4 legs
  - Right Alex: `(1.72, 0, -0.45)`, inner-only legs `[-0.13, -0.20]` & `[-0.13, 0.20]`
  - Left Alex: `(-0.50, 0, 1.88)`, legs at `[0.12, 0.21]` & `[0.12, -0.21]`
- **Fixtures & Chair:**
  - 2-tier matte dark charcoal utility rack at `(-0.64, 0, 0.12)`
  - Two empty white under-desk wire cable baskets
  - Four clear floating acrylic wall shelves flanking the TV
  - Wall-mounted Samsung TV at `(0.62, 1.74, -0.76)`
  - Secretlab TITAN Evo gaming chair at `(0.55, 0, 0.70)`

- **Desk Gear & Monitors (v1.1, `gearGroup`):**
  - Two identical curved ultrawides (R 1.6m arc, 1.15m x 0.36m): main at `(0.60, 1.08, -0.42)` on a clamp arm with light bar and webcam; left window wing at `(-0.36, 1.17, 0.32)`, screen off
  - Portrait display (two tablet panels) on an arm at `(1.38, 1.12, -0.42)`
  - Main-wing desktop: desk mat, keyboard, mouse on fractal mousepad, Stream Deck, smart-display clock, mic, Optimus Prime figure
  - Soft blue glow on the wall behind the main ultrawide

## Controls
- **Top-right toggles:** `Hide/Show Desk` (toggles desktop wings, seam, apron, and wire baskets while keeping Alex units & legs visible), `Hide/Show Chair`, and `Hide/Show Gear` (monitors and desktop gear).
- **Camera presets:** `Overview`, `Left Window Wing`, `Right Main Wing`, `Corner View`.

## Running Locally
Open `lou_desk_empty_shell.html` directly in any modern browser (internet required for Three.js and Tailwind CDNs).

See `CHANGELOG.md` for version history.
