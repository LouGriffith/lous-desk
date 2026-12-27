# Lou's Room & Desk (v1.94)

A self-contained, single-file Three.js (`r128`) 3D model of my office room and L-shaped desk baseline (`lou_desk_empty_shell.html`).

## Current Baseline
- **Stack:** Single-file HTML, Three.js `r128` (`OrbitControls`), Tailwind CSS (CDN), `PCFSoftShadowMap`, `sRGBEncoding`, with WebGL/CDN error fallback.
- **Room:** Carpeted floor, clear chair mat, back wall (`z = -0.8`), left wall with a 1.90m x 1.55m window/blinds cutout (z -0.15 to 1.75, overlapping just past the left Alex; sill 0.55m, top 2.10m), baseboards, and espresso door.
- **Desk & Legs:**
  - L-shaped dark espresso desktop with 45° corner seam and left-wall apron brace
  - IKEA Alex 5-drawer height: `0.620m`
  - **BQLZR N11345** riser legs: `0.104m` (`0.004m` base plate + 4 screws, `0.080m` stainless cylinder `r = 0.025m`, `0.020m` ribbed black ABS cap)
  - Desktop underside: `0.724m`, thickness: `0.035m`, top: `0.759m`
  - Middle Alex: `(-0.22, 0, -0.22)`, `45°` rotation, 4 legs
  - Right Alex: `(1.72, 0, -0.45)`, inner-only legs `[-0.13, -0.20]` & `[-0.13, 0.20]`
  - Left window wing ends at `WING_END = 1.41` (front edge 1.46m, one-fifth shorter than the original 1.78 end)
  - Left Alex: `(-0.50, 0, 1.51)` (moves with `WING_END`), legs at `[0.12, 0.21]` & `[0.12, -0.21]`
- **Fixtures & Chair:**
  - Two empty white under-desk wire cable baskets
  - Four clear floating acrylic wall shelves flanking the TV
  - Wall-mounted Samsung TV at `(0.62, 1.74, -0.76)`
  - Secretlab TITAN Evo gaming chair at `(0.55, 0, 0.70)`

- **Two Stations (v1.9, `stationsGroup`, monitors only, placed from Dec 23 photos):**
  - **Station 1 · Main** (right main wing): 34" curved ultrawide (0.86m x 0.37m, 1900R) at `(0.47, 1.03, -0.48)` on a VIVO STAND-V002 dual monitor desk mount (Amazon B009S750LA): 0.55m black pole at the back edge just right of the screen's center `(S1_X + 0.2, z -0.73)`, short arm to the ultrawide; light bar + webcam; iPad tray at `(1.12, 1.20, -0.38)`: VIVO STAND-V002C monitor + laptop desk mount combo (Amazon B00FOTABWY), 0.58m black pole in the back-right corner `(1.55, z -0.74)` with an empty top collar, arm reaching left to a near-upright vented tray holding two iPad Pro 12.9" side by side in portrait
  - **Station 2 · Creative** (left window wing): same ultrawide facing into the room (screen off), left edge flush with the end of the window wing (center `(-0.50, 1.00, 0.97)`) and LG 24" flat at `(-0.58, 1.34, 0.02)` near the corner, both on one PUTORSEN heavy-duty vertical-stack dual monitor arm (Amazon B0F1TRLPPF): single 0.50m black pole clamped at `(-0.73, z 0.50)`, lower gas-spring arm to the ultrawide, upper arm to the LG flat
  - Floating station labels

## Server Space (v1.15, `serverGroup`)
Under the window wing, beside the corner Alex (front edges lined up):
- Two stacked Allsop Metal Art Corner Monitor Stands (Amazon B000FNPNO0): pewter steel, perforated triangular platform 20" x 11.5" x 5" (0.508 x 0.292 x 0.127m), tube rim and three tube legs; right angle at the corner Alex's front corner: one short side flush against the Alex, the other short side is the front edge (in line with the Alex front), long side behind; platforms at 0.127m and 0.254m
- Upper platform: TP-Link Deco XE75 (AXE5400 Wi-Fi 6E) satellite ("Office" in the Deco app) with Ethernet backhaul to the main Deco in the attic at the front-left; Synology DS218+ flush against the Alex, front toward the chair, status LEDs
- Two black hinged hooks on the Alex side facing the shelf
- Lower platform: TP-Link TL-SG108 8-port gigabit switch (158 x 101 x 25 mm), Home Assistant Green on top of it, Starling Home Hub (white, 52 x 55.5 x 25 mm, Nest-to-HomeKit bridge) at the back
- Mac mini (197 x 197 x 36mm) on top of the middle Alex, between its desk legs
- Surge protector on the carpet under the lower stand; it, the switch and the Starling hub all run parallel to the stands' front edge (no cables modeled yet)

## Screen Power (v1.37)
Tap any screen — Station 1 ultrawide, Station 2 ultrawide, LG 24", the left or right iPad (each has its own card), or the Samsung TV — and use the **power button** in its card. Everything starts off. Station 2's ultrawide shows a generic editing timeline when on; the LG shows a light reference panel. The TV powers on with a smart-TV style wake-up (dark panel, soft blue glow blooming from the center, then the home screen fades up — no brand logo) and powers off by dimming and collapsing to the center. Power states are remembered per browser.

## Monitor Height Slider (v1.36)
Tap either curved ultrawide or the LG 24" to open its card with a **Height** slider (LG: 0.95–1.6 m, its upper gas arm follows from the fixed collar). Dragging it rebuilds that screen's rig (screen, arm, collar; plus light bar and webcam on Station 1) at the new height. The label shows inches above the desk and the change versus the original height; **Reset** returns to the default. Ranges keep the arm on its pole: Station 1 0.965–1.26 m, Station 2 0.965–1.15 m (below the LG arm). Heights are remembered per browser (localStorage, falls back to defaults).

## Google Home Hubs (v1.76, reshaped v1.77, Station 1 added v1.78, section 5m)
One hub, under the Station 1 ultrawide (dark frame sticker over its white bezel), built by `homeHub()` with a live clock texture. The Station 2 hub was removed in v1.80. Both ultrawides are the LG 38WK95C-W (since v1.79).
Google Home Hub (now Nest Hub; Charcoal, about 178 x 118 x 67 mm) on the window wing under the LG 38WK95C-W: rounded fabric speaker pod low behind a white-bezeled, rounded-corner screen whose bottom edge nearly touches the desk, so the display seems to float. Its screen is a live clock (the viewer's local time and date, redrawn every 15 s). Tap for its card.

## Station 2 Dock (v1.70, section 5l)
Dell Thunderbolt Dock WD22TB4 (black, 205 x 90 x 29 mm) locked on the left Alex's knee-space side panel under the desk (like the Belkin at Station 1), standing on end with its front ports toward the Station 2 chair. It serves Lou's work MacBook Pro 16" (M3, 36 GB) and drives both Station 2 screens (LG 38WK95C-W ultrawide + LG 24"). Tap for its card (front and rear ports, Mac display limits, 90 W to the Mac).

## Station 1 NAS (v1.65, section 5i)
UGREEN NASync DXP2800 (2-bay, dark grey aluminum, 109 x 177 x 231 mm) on the desk between the MacBook and the Legion, front toward the chair: silver bezel, bays 01 / 02, power button, status lights, front USB-C and USB-A. Tap for its card (N100, 8 GB DDR5, 2 bays + 2 M.2, 2.5GbE). Part of the Stations layer.

## Station 1 Laptop (v1.62, section 5h)
16" MacBook Pro (M1 Pro 10-core CPU / 16-core GPU, 16 GB, 1 TB, Late 2021, Space Gray; 355.7 x 248.1 x 16.8 mm) closed in clamshell mode, standing on its long edge in a black VICOODA vertical stand on the desk under the iPad tray, broad faces parallel to the Legion's side, stickers on the lid (generic shapes, no logos). Tap for its card. Part of the Stations layer.

## Server Network (v1.61)
The server-shelf Deco XE75 is a satellite with Ethernet backhaul. Its three ports: the wall jack (backhaul to the main Deco), the HP printer, and the TL-SG108 switch. The switch feeds the DS218+, Home Assistant Green, Starling Home Hub and the desk switch. The desk switch (TP-Link TL-SG105, 5-port, v1.68, section 5j) sits at the back of the Station 1 desk and feeds the UGREEN NAS, the Legion and the Belkin Thunderbolt 3 Dock Pro (one port free). The dock (F4U097tt, 200 x 81 x 26 mm, v1.69, section 5k) is locked on the right Alex's inner side panel under the desk, front ports toward the chair. Recorded on the Deco, switch, printer and Starling cards (no cables modeled yet).

## Port Labels (v1.54)
After **Show back & ports**, each port group on the tower's back gets a floating label with a green leader line (drawn on top so they never hide behind the case). Labels sit in two columns beside the tower and turn with it. **Port labels** in the ☰ menu turns them on or off (on by default, remembered per browser). They're left out of the selection outline.

## Power Strips (v1.93, section 5n)
Three Anker 12-outlet power strips (2100 J surge, 20 W USB-C + 2 USB-A, 5 ft cord) lie flat, outlets up, in the white wire baskets under the desk: two at Station 1, one at Station 2. Each has a tap card. Part of the Stations layer.

## Wiring Guide (v1.83, `wiring.html`)
A companion page, opened from **☰ → Guides → Wiring guide**: Mermaid diagrams and tables for the network (Deco satellite → TL-SG108 → TL-SG105, with a port map), displays (which computer drives which screen, through which port), docks and smart-home hubs, and power. Every link is marked confirmed, likely, or to confirm, and a closing checklist lists what's still unknown. Update it alongside the `HARDWARE` cards when wiring changes.

## Card Placement (v1.52)
Hardware cards open at the bottom of the screen (bottom-right on desktop; on phones it fills the bottom strip to the right of the stacked 👁 / ☰ buttons (👁 sits above ☰ since v1.53)) and scroll if they're tall. The chevron next to ✕ minimizes a card to its header (icon, title, power); tap the chevron or the title to expand. The minimized/expanded choice is remembered per browser.

## Tower Rear Ports (v1.51, section 5g)
Both tower cards have a **Show back & ports** button. The tower lifts, turns 180 degrees to show its rear panel, and the camera frames it; the card adds a **Rear ports** list. **Show front** (or closing the card) turns it back. Rear panels are canvas textures drawn in mm from the makers' rear-panel lists (positions approximate):
- Legion Tower 5i Gen 8: lighting switch, 4 x USB 2.0, USB-C 3.2 Gen 2, 2 x USB 3.2 Gen 1, 2.5GbE, 3 audio jacks, rear fan, RTX 4070 SUPER (3 x DP 1.4a, HDMI 2.1a), lock slot, PSU inlet
- Aurora R7: HDD light, optical S/PDIF, 6 x USB 2.0, covered DP, USB-C 3.1 Gen 2, USB-A 3.1 Gen 2, 6 audio jacks, 3 x USB 3.1 Gen 1, Gigabit RJ-45, coaxial S/PDIF, rear fan, GTX 1080 (DVI-D, HDMI, 3 x DP), PSU inlet

## Station 2 Tower (v1.50, section 5e)
Alienware Aurora R7 (Epic Silver; i7-8700, 16 GB, GTX 1080, 2 TB HDD + Optane; 18.6" x 8.3" x 14.2") standing on the exposed top of the left Alex past the end of the window wing, front toward the Station 2 chair. Tap for its card; power lights the blue front strip; included in **All devices**.

## Station 1 Tower (v1.49, section 5f)
Lenovo Legion Tower 5i Gen 8 (Storm Grey, 90UT001CUS; i7-14700F, 32 GB, RTX 4070 SUPER, 1 TB SSD; 205 x 397 x 426 mm) standing on the exposed top of the right Alex past the end of the main wing, front toward the chair, glass side facing the desk with three fan rings behind it. Power lights the front bar and fans; included in **All devices**.

## Bookshelf + Printer (v1.43, section 5d, `bookGroup`)
- Dark espresso 3-shelf bookcase (~30" x 42" x 12") just past the end of the window wing, back against the wall behind it (`JOG_Z` 2.04, x -0.8 to 0.44), front facing the chair; the window wall now ends at that wall
- HP ENVY Photo 7800 series all-in-one (454 x 410 x 161 mm, ADF on top, 2.65" touchscreen, overhangs the 30 cm shelf a little) in the top compartment, with a power button on its card; rows of books on the two lower shelves and a mug
- Both have tap cards (printer and books icons); `Bookshelf` switch in the ☰ menu

## Hardware Info Cards (v1.23)
Tap or click any server-space device (DS218+, Deco, switch, Home Assistant Green, Starling Home Hub, surge protector, Mac mini, either Allsop stand) to open a details card with a hardware-type icon (storage, Wi-Fi, network, smart home, power, outlet, compute, furniture); it gets a green outline. Tap empty space or the × to close. Taps ignore hidden objects, sprites and lines (v1.82), so a tower's hidden port labels can't steal taps meant for nearby gear. A drag still orbits. Card text lives in the `HARDWARE` object (section 5c) — fill in the TBD fields there.

## Controls
- **☰ menu + 👁 views:** two buttons — top right on desktop (👁 left of ☰); on phones (≤640px wide) larger 56px buttons sit bottom-left (☰ then 👁) and their panels open upward. The 👁 panel lists the camera views (Overview, Station 1, Station 2, Station 3 · Mac mini, Server, Bookshelf) with icons; picking one flies the camera and closes the panel. Only one panel is open at a time. opens a panel of switches with icons: Desk, Chair, Stations, Server (show/hide), plus **All devices** power (screens + printer). It shows on if anything is on; tapping it turns everything off, or everything on if all are off (the TV plays its power-on animation).
- The chair starts hidden (`Show Chair` brings it back).
- On narrow or portrait screens the camera presets pull straight back from their target (`fitPos()`, up to 3.2x) so the whole station fits; rotating the phone re-frames the last preset.
- **Bottom toggles** (stacked above the camera bar): `Hide/Show Desk` (toggles desktop wings, seam, apron, and wire baskets while keeping Alex units & legs visible; also hides the stations), `Hide/Show Chair`, `Hide/Show Stations`, and `Hide/Show Server` (independent of the desk).
- **Camera presets (👁 panel):** `Overview`, `Station 1 · Main` (chair view of the right wing), `Station 2 · Creative` (chair view of the window wing), `Server` (crouched view under the window wing).

## Running Locally
Open `lou_desk_empty_shell.html` directly in any modern browser (internet required for Three.js and Tailwind CDNs).

See `CHANGELOG.md` for version history.
