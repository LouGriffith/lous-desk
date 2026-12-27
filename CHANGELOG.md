# Changelog

## v1.94 (2026-12-27)
- Wall outlets confirmed: both Station 1 Anker strips plug into the outlet beside Station 1; the Station 2 strip plugs into the outlet by the printer and window (wiring-guide power diagram, strip table, Anker cards)
- Wiring guide: circuit note (Station 1's two strips share one breaker, with headroom) and a trimmed to-confirm item for the server-shelf surge protector

## v1.93 (2026-12-27)
- New: three Anker 12-outlet power strips (2100 J surge, USB-C + 2 USB-A, black) in the white wire baskets under the desk, two at Station 1 and one at Station 2, each with a tap card
- Wiring guide power section: power-strip table, capacity note, likely strip for each station's gear, and an updated to-confirm item (server-shelf surge model, wall circuits)

## v1.92 (2026-12-27)
- Wiring guide: HDHomeRun is in the attic too; the office network is now fully mapped (only the planned Station 2 switch is open), and the to-confirm list drops to four items

## v1.91 (2026-12-27)
- Wiring guide: Homey Pro mini, Chamberlain MyQ and Aqara Hub M3 are in the attic by the main Deco, so they're listed as outside the office wiring; only the HDHomeRun's room is still unknown

## v1.90 (2026-12-27)
- "Shelby" in the Deco app is the Synology DS218+ on the server shelf: confirmed in the wiring guide and on the DS218+ card

## v1.89 (2026-12-27)
- "CPCRTNL217192B" in the Deco app marked as very likely the UGREEN DXP2800 (by elimination) in the wiring guide and on the NAS card; Station 1 desk network otherwise fully confirmed

## v1.88 (2026-12-27)
- "Wheeljack" in the Deco app is the MacBook Pro 16 M1 Pro, wired through the Belkin dock: Belkin host and the MacBook's network now confirmed in the wiring guide and on the MacBook and Belkin cards

## v1.87 (2026-12-27)
- Wiring guide: planned second 5-port switch for Station 2 (HP printer, Dell WD22TB4, Aurora R7, all wired), shown as "planned" (new blue marking) with an uplink suggestion
- Wiring guide: wired-client table matched against the Deco app (HA Green, Starling, printer, Legion match; Wheeljack, CPCRTNL217192B, Aqara M3, Homey, HDHomeRun still to identify); to-confirm list updated
- Printer and Dell dock cards: network notes point at the planned switch
- Mac mini confirmed on Wi-Fi for now (Mac mini card too)

## v1.86 (2026-12-27)
- Wiring guide: main Deco confirmed as "Attic"; new mesh-node table from the Deco app (Attic main, Office / Living Room / Study on Ethernet backhaul, Theatre Room offline) with a troubleshooting note for the offline node
- Server-shelf Deco card: it's the "Office" satellite, 14 clients

## v1.85 (2026-12-27)
- LG 24" at Station 2 runs on the Dell dock's HDMI (Lou's plan), in the wiring guide and on the LG 24 and dock cards

## v1.84 (2026-12-27)
- Confirmed: both desktops drive their station's LG 38WK95C-W over DisplayPort (Legion at Station 1, Aurora at Station 2), in the wiring guide and on the monitor cards
- Station 2 Mac plan revised to fit: the Dell dock's USB-C (DP Alt) goes to the LG 38's USB-C input and its DisplayPort to the LG 24 (the Aurora holds the LG 38's only DP input)

## v1.83 (2026-12-27)
- New `wiring.html` wiring guide: network diagram and port map, display paths, docks and smart-home hubs, power checklist, with confirmed / likely / to-confirm markings and a to-confirm list
- New **Guides → Wiring guide** link at the bottom of the ☰ menu

## v1.82 (2026-12-27)
- Fixed tap selection: the towers' hidden port-label leader lines were still being hit (three.js raycasts hidden objects, and its default line tolerance is 1 m), so taps near the bookshelf picked the Legion or Aurora instead of the printer
- Picking now skips hidden objects, sprites and lines, and the line tolerance is 5 mm

## v1.81 (2026-12-27)
- Monitors pulled closer to their walls: Station 1 LG ultrawide 12 cm toward the back wall, Station 2 LG ultrawide 10 cm and the LG 24" 6 cm toward the window wall (arms shorten to match)
- Station 1 Home Hub moved back with its monitor, tucked just under the screen

## v1.80 (2026-12-27)
- Removed the Google Home Hub from Station 2 (and its card); the Station 1 hub with the dark frame stays

## v1.79 (2026-12-27)
- Station 1 ultrawide is also the LG 38WK95C-W: 880 x 367 mm panel, 2300R curve, silver front and chin, white back, with the same card as Station 2
- Station 1 Home Hub gets Lou's dark frame sticker over its white bezel
- LG38 settings moved up beside the default ultrawide size so both station rigs can use them

## v1.78 (2026-12-27)
- Second Google Home Hub under the Station 1 ultrawide, showing the same live clock (matches Lou's Station 1 photo)
- Home Hub shape fixed: the fabric pod now sits fully behind the screen (it poked through the front in v1.77), with rounded ends; both hubs come from one `homeHub()` builder

## v1.77 (2026-12-27)
- Station 2 hub reshaped to the Google Home Hub look: a rounded fabric speaker pod sits low behind the screen, and the rounded-corner white-bezeled screen leans back with its bottom edge almost on the desk, so it seems to float (was a screen perched on a box)
- Card renamed Google Home Hub (now Nest Hub): 7" rounded display, Ambient EQ sensor, full-range speaker, four colors

## v1.76 (2026-12-27)
- New Google Nest Hub (2nd Gen, Charcoal) under the Station 2 LG ultrawide: fabric speaker base, white-framed screen leaning back toward the chair
- Its screen shows a live clock and date in the viewer's local time (redrawn every 15 s)
- Nest Hub card: display, sensors, Matter / Thread, connectivity, size and weight

## v1.75 (2026-12-27)
- Station 2 ultrawide identified as the LG 38WK95C-W: 880 x 367 mm panel (was a 34" 860 x 370 placeholder), gentler 2300R curve (was 1900R), silver front with a bottom chin, white back
- `ultrawide()` takes optional size / curve / finish settings, so the two stations' screens can differ
- Card: resolution, curve, inputs, size and weight, finish

## v1.74 (2026-12-27)
- Dell WD22TB4 card: drives both Station 2 screens; Mac setup tip (one screen on DisplayPort/HDMI, the other on the rear Thunderbolt 4 or USB-C port, so macOS can extend instead of mirror)
- Curved ultrawide and LG 24" cards: source is the work MacBook Pro via the Dell dock

## v1.73 (2026-12-27)
- Work MacBook Pro on the Dell dock card corrected to 36 GB (was 32 GB)

## v1.72 (2026-12-27)
- Dell WD22TB4 card: connects Lou's work MacBook Pro 16" (M3, 32 GB); Mac display limits (dual 4K @ 60 Hz or single 5K, extended mode needs a workaround) and 90 W charging to non-Dell laptops

## v1.71 (2026-12-27)
- Dell WD22TB4 moved off the desk onto the cabinet: locked on the left Alex's knee-space side panel under the window wing, standing on end with its front ports toward the Station 2 chair (matches the Belkin at Station 1)

## v1.70 (2026-12-27)
- New Dell Thunderbolt Dock WD22TB4 for Station 2: black, 205 x 90 x 29 mm, lying flat on the window wing beside the PUTORSEN pole with front USB-C / USB-A toward the chair, power button and light on top (spot to be confirmed)
- Dock card: front and rear ports, four 4K displays, 130 W ExpressCharge to Dell laptops, size and weight

## v1.69 (2026-12-27)
- New Belkin Thunderbolt 3 Dock Pro (F4U097tt): brushed aluminum, 200 x 81 x 26 mm, locked on the right Alex's inner side panel under the desk, standing on end with its front ports (USB-A, USB-C, SD, audio) toward the chair
- Dock card: front and back ports, Ethernet to the TL-SG105, 170 W supply, size and weight; desk-switch card now names the dock

## v1.68 (2026-12-27)
- New desk switch: TP-Link TL-SG105 (5-port gigabit, 100 x 98 x 25 mm) at the back of the Station 1 desk behind the MacBook and the UGREEN NAS, with link lights on the 4 ports in use
- Desk-switch card: feeds the UGREEN NAS, the Legion and the USB-C dock, uplinks to the TL-SG108; one port free
- TL-SG108 card: ports in use (Deco uplink, DS218+, HA Green, Starling, desk switch), 3 free

## v1.67 (2026-12-27)
- Station 1 desk order fixed from Lou's marked screenshot: the MacBook moves into the NAS's old spot, and the UGREEN NAS moves right, next to the Legion (in front of the iPad-tray pole)

## v1.66 (2026-12-27)
- MacBook Pro moved about 12 cm toward the Legion, so it stands right beside the UGREEN NAS (order from the window side: MacBook, NAS, Legion)

## v1.65 (2026-12-27)
- New UGREEN NASync DXP2800 2-bay NAS on the Station 1 desk, between the MacBook and the Legion: 109 x 177 x 231 mm, silver bezel, bays 01 / 02, status lights, front USB-C and USB-A
- NAS card: Intel N100, 8 GB DDR5, 2 SATA bays + 2 M.2 NVMe, 32 GB eMMC, 2.5GbE, front 10 Gb/s USB, size

## v1.64 (2026-12-27)
- MacBook Pro turned parallel to the Legion tower (broad faces toward the window side and the Legion), lid toward the window side
- Stickers on the lid: generic circles, badges and patches in the photo's colors (no logos or real artwork)

## v1.63 (2026-12-27)
- MacBook Pro corrected to the 16" model (was 14"): 355.7 x 248.1 x 16.8 mm, 2.1 kg, standing taller in its stand
- MacBook card: M1 Pro 10-core CPU / 16-core GPU, 16 GB, 1 TB SSD, 16.2" display, Amazon Renewed purchase (Jul 11, 2023)

## v1.62 (2026-12-27)
- New 14" MacBook Pro (M1 Pro, Late 2021, Space Gray) at Station 1: closed, standing on its long edge in a black VICOODA vertical stand, on the desk under the iPad tray
- MacBook card: chip, display, ports, size and weight, stand, spot

## v1.61 (2026-12-27)
- Server network recorded on the cards: the satellite Deco's three ports go to the wall jack (backhaul), the printer and the TL-SG108; the switch's uplink is the Deco; the printer is wired to the Deco
- Starling card note updated: it sits behind the satellite (via the switch), which Starling advises against but usually works with wired backhaul

## v1.60 (2026-12-27)
- Deco card: this XE75 is a satellite node with Ethernet backhaul to the main Deco
- Starling card: network note that its path should reach the main Deco over the backhaul cable (Starling asks to be on the gateway router or a switch wired to it)

## v1.59 (2026-12-27)
- Starling Home Hub resized to its real 52 x 55.5 x 25 mm, 30 g (was a 90 x 60 x 35 mm photo guess), from the dimensions Lou found
- Reshaped to match product photos: frosted top, Ethernet port and vent slots toward the chair, Micro-USB on the side (no logo); card size updated

## v1.58 (2026-12-27)
- The white box at the back of the lower stand is the Starling Home Hub (Nest to Apple Home bridge), not a power brick: renamed, given a status light and a smart-home card (what it bridges, Ethernet, Micro-USB power)
- Its size stays the photo estimate (about 90 x 60 x 35 mm), since Starling doesn't publish dimensions

## v1.57 (2026-12-27)
- Home Assistant Green confirmed: added its three front lights (white power, green activity, yellow system health)
- Green card filled out from home-assistant.io/green: CPU clock, LPDDR4X memory, ports (Gigabit Ethernet, 2 x USB 2.0, diagnostic HDMI, recovery microSD), 12 V power and draw, lights, weight

## v1.56 (2026-12-27)
- Server switch identified as the TP-Link TL-SG108: now 8 ports (was 10) and 158 x 101 x 25 mm (was 290 x 120 x 30 mm), with link/act lights in the ports and a power light
- Home Assistant Green lowered to sit on the thinner switch
- Switch card: model, ports, lights, features, steel housing, power, size

## v1.55 (2026-12-27)
- Server Deco identified as the TP-Link Deco XE75 (AXE5400 Tri-Band Wi-Fi 6E): resized to 105 mm across x 169 mm tall (was 116 x 196 mm)
- Deco card: model, Wi-Fi 6E tri-band speeds, 3 Gigabit ports, 4 internal antennas, size

## v1.54 (2026-12-27)
- Port labels on both tower backs: a label and leader line for each port group (USB, Ethernet, audio, S/PDIF, GPU outputs, fan, lock slot, power inlet), shown once a tower has turned around via **Show back & ports**
- New **Port labels** switch in the ☰ menu (on by default, remembered per browser)
- View changes no longer hide port labels (only the overview tags), and labels don't enlarge the selection outline

## v1.53 (2026-12-27)
- Phones: the 👁 views button now sits directly above ☰ in the bottom-left corner; menu and views panels open above the pair
- Phones: hardware cards fill the bottom strip beside the two buttons (expanded or minimized), instead of stacking over them

## v1.52 (2026-12-27)
- Hardware cards moved to the bottom: bottom-right on desktop, full-width just above the ☰ / 👁 buttons on phones; tall cards scroll inside a capped height
- New minimize chevron beside ✕: collapses the card to its header (icon, title, power button); tap the chevron or the title to expand. The choice is remembered per browser

## v1.51 (2026-12-27)
- Rear panels on both towers, drawn from the makers' rear-port lists (Lenovo PSREF for the Legion Tower 5i Gen 8, Dell's Aurora R7 setup guide), including GPU outputs, rear fans and PSU inlets
- New **Show back & ports** button on both tower cards: the tower lifts, spins 180 degrees and the camera frames its back; a **Rear ports** list appears in the card. **Show front** or closing the card turns it back

## v1.50 (2026-12-27)
- Alienware Aurora R7 moved from the floor under the main wing to Station 2: on top of the left Alex past the end of the window wing, front facing the Station 2 chair
- Printer output tray folded in so it clears the tower
- Aurora card now reads Station 2 · Top of the left Alex

## v1.49 (2026-12-27)
- New Lenovo Legion Tower 5i Gen 8 (Storm Grey) on the exposed top of the right Alex, past the end of the main wing: 205 x 397 x 426 mm, hex-mesh front bezel with a light bar, carry handle, tinted glass side panel facing the desk with three fan rings (no logo text)
- Tap card (i7-14700F, 32 GB, RTX 4070 SUPER, 1 TB SSD, model 90UT001CUS) with power: lights the front bar and fans; included in All devices

## v1.48 (2026-12-27)
- New Station 1 tower: Alienware Aurora R7 (Epic Silver) at its listed 18.6" x 8.3" x 14.2", on the floor under the main wing beside the right Alex; angled silver side shells, black core, top vent, front light strip (no logos)
- Tap card (i7-8700, 16 GB, GTX 1080, 2 TB HDD + Optane) with a new tower icon and a power button that lights the front strip; included in All devices

## v1.47 (2026-12-27)
- LG 24" card now has the Height slider and Reset (range 0.95–1.6 m, default 1.34 m); the monitor moves and its upper PUTORSEN gas arm rebuilds from the fixed collar (new `buildLgRig()`)
- LG height is saved per browser with the ultrawide heights; the readout shows inches above the desk and vs. the default

## v1.46 (2026-12-27)
- Printer corrected to the **HP ENVY Photo 7800 All-in-One series** (was a placeholder "Epson"): glossy black body at ENVY Photo 7855 size (454 x 410 x 161 mm), ADF and tray on top, tilted front panel with a 2.65" touchscreen and power button, extended output tray with a photo; overhangs the 30 cm shelf like the photo
- Printer card updated (model, size, up to 15/10 ppm, touchscreen) and gets a power button; the touchscreen lights up when on
- Menu power switch renamed **All devices** and now includes the printer

## v1.45 (2026-12-27)
- New views in the 👁 panel: **Station 3 · Mac mini** (low, square-on to the Mac mini on the middle Alex, under the desk corner) and **Bookshelf** (bookcase + Epson printer from the chair side), each with an icon
- Floating station/server tags now show only in the Overview, so they don't block the close-up views

## v1.44 (2026-12-27)
- Added the wall behind the bookshelf (the floor plan's jog): z 2.04 from the window wall to x 0.44, with baseboard; window wall and its baseboard now end there instead of running to z 2.75
- Bookcase moved back so it sits against that wall
- Overview camera nudged (2.35, 2.05, 2.85 -> 2.75, 2.15, 2.25) so the bookcase doesn't block the window wing

## v1.43 (2026-12-27)
- New section 5d: dark espresso 3-shelf bookcase past the end of the window wing, facing the chair, with the Epson all-in-one printer in the top compartment and books on the lower shelves
- Tap cards for the printer and the bookcase (new printer and books icons)
- New `Bookshelf` show/hide switch in the ☰ menu

## v1.42 (2026-12-27)
- New 👁 eye button next to ☰ that opens a Views panel: Overview, Station 1 · Main, Station 2 · Creative, Server, each with an icon; the current view is highlighted and choosing one closes the panel
- Bottom camera bar removed; on phones both buttons sit bottom-left (☰ then 👁) with panels opening upward, on desktop they sit top-right
- Only one panel open at a time; tapping the scene closes both

## v1.41 (2026-12-27)
- On phones (≤640px wide) the ☰ button moves to the bottom-left, just above the camera bar, for thumb reach; it's larger (56px) and the menu panel opens upward from it
- Desktop keeps the ☰ button in the top-right; panel scrolls if the screen is short
- Title pill gets its full width back on phones

## v1.40 (2026-12-27)
- New hamburger menu (top right) replaces the bottom toggle row: Desk, Chair, Stations and Server rows, each with a line icon and an on/off switch
- New **All screens** power switch in the menu: on if any screen is on; tap to turn all off, or all on when everything is off; stays in sync with each card's power button
- Menu closes when you tap the scene; opening it closes any open card; title pill now leaves room for the menu button on phones
- Bottom bar is now just the camera presets

## v1.39 (2026-12-27)
- `Server` camera preset re-aimed to Lou's phone angle: low (just above the top stand), square-on to the stands' front edge, close enough that both stands, the gear and the surge strip fill the frame (phones pull back only up to 1.5x via a new per-preset `fitMax`)

## v1.38 (2026-12-27)
- The two iPads are now separate: each has its own group, card ("iPad Pro 12.9\" (left)" / "(right)") and power button
- Every screen starts off (both ultrawides, LG, both iPads, TV); saved power states moved to a new storage key so old "on" states don't carry over

## v1.37 (2026-12-27)
- Power button on every screen card: Station 1 + Station 2 ultrawides, LG 24", the two iPads, and the Samsung TV (new tap targets and cards for the LG, iPads and TV, with tablet and TV icons)
- Samsung TV power-on animation drawn live on a canvas texture: ~0.25s black, a blue glow blooming from the center, then a generic smart-TV home screen fades in; power-off dims and collapses the picture to the center line
- New screen content when on: Station 2 ultrawide (editing timeline), LG (reference panel); iPads go dark when off
- `POWER` state and `setPower()`; states saved per browser in localStorage (defaults: Station 1 + iPads on; Station 2, LG, TV off)

## v1.36 (2026-12-27)
- Tap a curved ultrawide to open a display card with a Height slider and Reset; the screen and its arm (and the Station 1 light bar and webcam) move live
- New `buildS1Rig()` / `buildS2Rig()` rebuild each rig into its own group (`buildInto` routes `ultrawide()`, `armSeg()`, `gasArm()` there)
- Slider limits keep each arm on its pole (Station 1 0.965–1.26 m, Station 2 0.965–1.15 m); label shows inches above the desk and vs. the original
- Heights saved per browser in localStorage (try/catch, defaults if unavailable)
- New `display` icon; tap picking now covers the station rigs as well as the server space

## v1.35 (2026-12-27)
- Lowered both curved ultrawides 2 in (0.051m): net raise is now 4 in over the original — Station 1 center 1.131m, Station 2 center 1.101m
- Station camera presets nudged down to match

## v1.34 (2026-12-27)
- Corrected the raise to 6 in (0.152m) instead of 1 ft: Station 1 ultrawide center 1.182m, Station 2 center 1.152m (originals 1.03 / 1.00)
- VIVO pole now 0.55m; PUTORSEN back to its listed 0.50m (19.69"), which still fits both arms
- Station camera presets adjusted to match

## v1.33 (2026-12-27)
- Raised both curved ultrawides by 1 ft (0.305m): Station 1 center 1.03 -> 1.335m, Station 2 center 1.00 -> 1.305m; arms, light bar and webcam follow
- Poles lengthened so the raised arms still clamp below the pole top: VIVO (Station 1) 0.40 -> 0.70m, PUTORSEN (Station 2) 0.50 -> 0.68m
- Station 1 and Station 2 camera presets raised 0.15m to keep the screens framed

## v1.32 (2026-12-27)
- Chair hidden by default; the toggle starts as `Show Chair`
- New `fitPos()`: on narrow/portrait screens presets pull the camera straight back from their target (factor 1.5 / aspect, clamped 1–3.2) so the whole station fits on a phone
- Resizing or rotating re-frames the last chosen preset (until you orbit by hand)

## v1.31 (2026-12-27)
- Reverted v1.30: room shell is back to the original two walls (closet/TV wall and window wall), square floor and door at x 2.4; window back to -0.15 to 1.75

## v1.30 (2026-12-26) — reverted in v1.31
- Family Room shell from the floor plan

## v1.29 (2026-12-26)
- Reverted v1.28: removed the right side of the room (right wall, sloped and flat ceiling, fan, arcade, stool, bins, cube shelves); back to the v1.27 scene

## v1.28 (2026-12-26) — reverted in v1.29
- Right side of the room: arcade, stool, cube shelves, bins, sloped ceiling, fan

## v1.27 (2026-12-26)
- Reverted v1.26: server stands are back to the v1.25 layout (flush against the side of the corner Alex, front edge on Lou's blue line)

## v1.26 (2026-12-26) — reverted in v1.27
- Server stands spanned from the corner Alex to the window wall

## v1.25 (2026-12-26)
- From the close-up photo: the stacked Allsop stands now sit flush against the side of the corner Alex. The right angle is at the Alex's front corner, one short side runs along the Alex, the other short side is the front edge (still on the line Lou marked), and the long side is at the back
- DS218+ moved flush against the Alex (front toward the chair); Deco at the front-left; switch along the front of the lower stand; power brick at the back of the lower stand; surge strip under it
- `onStand()` now measures from the Alex corner along the front edge; `Server` camera, tag and card "Spot" text updated

## v1.24 (2026-12-26)
- Hardware cards now show a type icon in a green tile next to the title
- New `HW_ICONS` set of inline line icons: storage (DS218+), Wi-Fi (Deco), network (switch), smart home (Home Assistant Green), power (brick), outlet (surge protector), compute (Mac mini), furniture (Allsop stands)
- Each `HARDWARE` entry gains an `icon` field

## v1.23 (2026-12-26)
- New section 5c: tap/click hardware in the server space to open a glass details card (kicker, name, model, role, spec table) with a green Box3Helper outline on the selection
- `HARDWARE` data object holds every card; entries attach to device groups via `userData.hw`
- Raycast picking separates taps from orbit drags (under 6px and 600ms), skips sprite labels, shows a pointer cursor on hover with a mouse
- Home Assistant Green split into its own group; each Allsop stand is now its own group (`standTop`, `standLow`)
- Card closes on empty-space tap, the × button, or hiding the server

## v1.22 (2026-12-26)
- Moved the stacked Allsop stands forward to the line Lou marked: the 20" front edge now continues the corner Alex's front face toward the window wall, right angle pointing back
- Switch (with Home Assistant Green), power brick and surge protector rotated parallel to that front edge; Deco and DS218+ re-placed on the top stand
- New `onStand()` / `ledIn()` helpers place gear relative to the stands' front edge; LEDs now live inside each device group
- `Server` camera preset and tag moved to the new spot

## v1.21 (2026-12-26)
- Removed all modeled power and network cables from the server space (to be added later); the `cable()` helper stays in place

## v1.20 (2026-12-26)
- Server shelf rebuilt as two stacked Allsop Metal Art Corner Monitor Stands (Amazon B000FNPNO0): 20" x 11.5" x 5" each, pewter perforated triangular platform, tube rim, three tube legs with rubber feet (new `allsopStand()` helper)
- Triangle oriented with the 20" side on the window wall and one short side along the corner Alex; platforms now at 0.127m and 0.254m (was 0.08 / 0.24)
- Deco, DS218+, switch, Home Assistant Green, power brick and surge protector re-placed inside the new footprint; cables re-routed
- `Server` camera preset moved to the window-wing side so the stands aren't hidden behind the Alex

## v1.19 (2026-12-24)
- Removed the brick exterior behind the window; the window now shows a plain soft daylight sky gradient

## v1.18 (2026-12-24)
- Surge protector moved out of the wire basket to the floor under the bottom tier of the server shelf, along the wall, with outlets and a power light
- Power cables re-routed: brick -> surge, surge -> wall outlet

## v1.17 (2026-12-24)
- From the top-down shelf photo: Synology DS218+ rotated 45° so its long side runs flush along the corner Alex, front toward the chair
- TP-Link Deco moved to the front-left corner of the top tier; Deco and NAS cables re-routed
- Added the two black hinged hooks on the side of the middle Alex above the shelf

## v1.16 (2026-12-24)
- From the corner photo: added a silver Mac mini on top of the middle Alex, between its desk legs (part of `serverGroup`)
- Restored the silver corner monitor pole at `(-0.02, z -0.74)` as a spare arm with an empty VESA cross plate pointing toward the window wing (part of `stationsGroup`)

## v1.15 (2026-12-24)
- New SERVER SPACE (section 5b, `serverGroup`) under the window wing, built from the under-desk photos
- 2-tier perforated metal shelf (trapezoid footprint, tubular legs, canvas hole-pattern texture) replaces the old charcoal utility rack
- Gear: TP-Link Deco, Synology DS218+ (108 x 165 x 233mm) with LEDs, TP-Link 10-port switch with port LEDs, Home Assistant Green, white power brick, surge strip in the wire basket
- Tube-geometry power and network cables running from the gear up to the basket
- New `Hide/Show Server` toggle (independent of the desk) and `Server` camera preset; "Server · Network" tag

## v1.14 (2026-12-24)
- Matched Station 1 mounts to the new photos
- Ultrawide's VIVO STAND-V002 pole moved from the corner to the back edge just right of the screen's center, with a round base and one short arm (the folded second arm was removed)
- iPad tray pole moved to the back-right corner `(1.55, z -0.74)`, raised to 0.58m with an empty top collar and a cable clip; the arm reaches left to the tray
- Tray widened to 0.50 x 0.36m, raised to y 1.20 and stood nearly upright (-0.14 rad tilt)
- iPads now side by side in portrait (silver bodies) resting on the bottom lip

## v1.13 (2026-12-23)
- Station 1's "portrait display" placeholder replaced with what it really is: two iPad Pro 12.9" on a VIVO STAND-V002C monitor + laptop desk mount combo (Amazon B00FOTABWY)
- New 0.40m black pole with clamp plate, jaw, end cap and collar at `(1.30, z -0.72)`; two-segment tray arm with elbow
- Vented laptop tray (canvas hole-pattern texture) with front lip and tilt head, angled toward the chair
- Two space-gray iPad Pro 12.9" (280.6 x 214.9 x 6.4mm) stacked in landscape with lit home-screen textures

## v1.12 (2026-12-23)
- Desk / Chair / Stations toggles moved from the top-right to bottom-center, stacked directly above the camera bar
- Camera bar is now `Overview`, `Station 1 · Main`, `Station 2 · Creative`; new `station1` / `station2` presets frame each station from the chair
- Removed the `Left Window Wing`, `Right Main Wing` and `Corner View` presets (fixes the old Right Main Wing view sitting behind the chair)

## v1.11 (2026-12-23)
- Station 1 ultrawide now hangs from a VIVO STAND-V002 dual monitor desk mount (Amazon B009S750LA)
- Replaced the silver corner pole and straight arm with a 0.40m (15.75") black steel pole, clamp plate, under-desk jaw, end cap and shared collar at `(-0.02, z -0.74)`
- Arm 1 (two segments + elbow + VESA plate) reaches the ultrawide; arm 2 modeled folded flat along the back wall
- Removed the unused `silver` material; portrait display and its pole unchanged

## v1.10 (2026-12-23)
- Station 2 now uses a single PUTORSEN heavy-duty vertical-stack dual monitor arm (Amazon B0F1TRLPPF) for both monitors
- Removed the two separate black poles; added one 0.50m (19.69") black pole with C-clamp plate, under-desk jaw and end cap at `(-0.73, z 0.50)`, between the two screens
- Two articulating gas-spring arms (collar, inner arm, elbow joint, forearm, VESA plate) via new `armSeg()` / `gasArm()` helpers: lower arm -> curved ultrawide, upper arm -> LG 24" flat
- Monitor positions unchanged

## v1.9 (2026-12-23)
- Window widened so its left frame overlaps just past the outer edge of the left Alex drawers: now z -0.15 to 1.75 (1.90m wide); right frame and 2.10m top unchanged

## v1.8 (2026-12-23)
- Window wing now one-fifth shorter than the original instead of one-third: `WING_END` 1.17 -> 1.41 (front edge 1.46m); Alex, brace, basket and Station 2 ultrawide follow
- Window resized from the Dec 23 photos: 1.85m -> 1.50m wide, top 2.25m -> 2.10m; now spans z -0.15 to 1.35 (right frame ~0.65m from the back-wall corner)

## v1.7 (2026-12-23)
- Left window wing shortened by one-third: front edge 1.83m -> 1.22m (end moved from z 1.78 to 1.17), driven by a new `WING_END` constant
- Left Alex, apron brace and window-wing wire basket now follow `WING_END`
- Station 2 ultrawide stays flush with the new desk end; label recentered

## v1.6 (2026-12-23)
- Station 2 curved ultrawide moved all the way left: its left edge now lines up with the end of the window wing
- It gets its own black pole behind it; the LG 24" flat keeps its pole near the corner
- Station 2 label recentered between the two monitors

## v1.5 (2026-12-23)
- Re-placed both stations' monitors from the Dec 23 room photos
- Ultrawide resized to a 34" 21:9 panel (0.86m x 0.37m, 1900R) on both stations
- Station 1: ultrawide moved left to start near the corner, hung from a silver corner pole; light bar + webcam back on top; portrait display added on its own arm
- Station 2: ultrawide now faces straight into the room, low over the desk, screen off (as photographed); LG 24" flat raised and moved toward the corner; both share one dual-arm pole
- Removed the unused editing-timeline screen texture

## v1.4 (2026-12-23)
- Stations trimmed to monitors only: removed keyboards, mice, mousepads, desk mats and the drawing tablet (and the unused input-kit helper and textures)
- Kept both curved ultrawides, the LG 24" flat monitor, their arms, and the station labels

## v1.3 (2026-12-23)
- Added `stationsGroup` (section 5) with two work stations:
  - Station 1 · Main: curved ultrawide on a clamp arm, keyboard, mouse + pad, desk mat
  - Station 2 · Creative: same curved ultrawide, LG 24" flat monitor on a dual arm (from new photos), keyboard, mouse + pad, desk mat, drawing tablet
- Floating labels for each station
- New `Hide/Show Stations` toggle; hiding the desk now hides the stations too
- Title pill shows "Lou's Room & Desk · v1.3"; UI section renumbered to 6

## v1.2 (2026-12-23)
- Removed the v1.1 desk gear and monitors (`gearGroup`) and the `Hide/Show Gear` toggle for now; the scene is back to the v1.0 empty shell
- Title pill and README restored to the empty-shell baseline; README now points to this changelog
- The v1.1 gear code is still in commit `bc56f20` if it's needed again

## v1.1 (2026-12-23)
- Added `gearGroup` (section 5): two identical curved ultrawides, monitor light bar, webcam, portrait display on an arm
- Added main-wing desktop gear: desk mat, keyboard, mouse + fractal mousepad, Stream Deck, clock display, mic, Optimus figure
- Added soft blue glow behind the main ultrawide
- Added `Hide/Show Gear` toggle; UI controls section renumbered to 6
- Title pill renamed to "Lou's Room & Desk" with version tag
- Note: gear toggles independently of `Hide Desk`

## v1.0
- Empty room & desk shell baseline (room, L-desk, Alex units, BQLZR legs, rack, baskets, shelves, TV, Secretlab chair, camera presets)
