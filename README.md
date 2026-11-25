# ASCII Kingdoms

A single-file, browser-based kingdom builder and conquest game drawn entirely in ASCII.
Build a castle, grow an economy, raise armies, trade, sail, and conquer three AI realms.

**Play:** open `index.html` in any modern browser (or enable GitHub Pages on this repo).

## Features
- Procedural 242x146 world, three zoom levels with large ASCII building and army art
- Economy, tech, diplomacy, tactical or auto-resolved battles, four victory types
- Neutral places (villages, ruins, mercenary camps, bandit lairs), roads, trade routes
- Ports and ships, army stances, a living animated map, sound effects
- Five-mission campaign, statistics screen, touch controls, save/load in the browser
- Simple mode for a gentler start; Full mode for everything

## Controls
Drag or WASD to scroll, click to select, click ground to move. Space pauses, Z zooms,
I shows stats, H/F/G/X set army stance. On touch screens: tap, long-press to order, pinch to zoom.

## Building from source
`src/` holds the game modules. Run `bash src/build.sh` to regenerate `index.html`.
(`src/gen/*.py` regenerate the art data in `art2.js` and `scenes.js`.)
