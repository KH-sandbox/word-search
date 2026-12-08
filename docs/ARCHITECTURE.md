# Architecture

## Overview
Static client-side web app using HTML, CSS and vanilla JavaScript. No server-side game logic or build pipeline.

## Source files
| Path | Responsibility |
|---|---|
| `index.html` | UI, styles, Ib puzzle definitions, input, progression, persistence, sound and effects |\n| `da-puzzles.js` | Da vocabulary and deterministic 10×10 grid generation |
| `sw.js` | Service Worker app-shell cache and offline fallback |
| `manifest.webmanifest` | Installable web-app metadata |
| `icon.svg` | App icon |
| `reset-progress.html` | Progress and cache reset interface |
| `clear-cache.html` | Cache-only reset interface |
| `.github/workflows/pages.yml` | GitHub Pages deployment |

## Puzzle data flow
`IB_PUZZLES` contains the existing 50 sheets (`PUZZLES` plus `EXTRA_PUZZLES`). `da-puzzles.js` defines 50 Da word/clue sets and builds reproducible 10×10 grids with a seeded generator; each target is checked for a single occurrence. `PUZZLES` points to the active learner's collection. Each puzzle contains words, clues, a fixed grid and intended placement coordinates. The renderer creates the current clue list and grid. A successful forward-order selection is saved; ten found words complete the sheet.

See [PUZZLE_DATA.md](PUZZLE_DATA.md) for the data contract.

## Input and rendering
- Pointer Events handle mouse, pen and touch.
- `lineBetween()` accepts horizontal, vertical and diagonal straight lines.
- `checkSelection()` compares selected letters with targets in forward order.
- Clue buttons toggle answers and expose expanded state for assistive technology.
- Confetti celebrates individual answers; canvas fireworks loop after sheet completion until NEXT.

## Persistence
Ib progress key: `wordSearchAdventure.v1` (existing data retained). Da progress key: `wordSearchAdventure.da.v1`. Selected mode key: `wordSearch.activeMode.v1`. Sound preference key: `wordSearch.soundEnabled.v1`. Progress is stored in browser LocalStorage and is device/browser-local. Completion dates use the device's local calendar date. The limit is three completed sheets per learner mode per local day, counted from all saved completion records for that mode. At the limit, startup, mode switching, grid answers and NEXT navigation are blocked; the last sheet ID and unfinished progress remain saved for the next day. Switching modes loads only that learner's record. Do not change keys or saved data structure without a migration plan.

## Offline and hosting
The manifest enables standalone display. The Service Worker caches the app shell and serves cached resources when available; its cache name is versioned in `sw.js`. GitHub Actions deploys the repository root to GitHub Pages on pushes to `main`.
