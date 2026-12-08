# Word Search Adventure

A touch-first English word-search game for a child, designed primarily for iPad.

**Live game:** https://kh-sandbox.github.io/word-search/  
**Repository:** https://github.com/KH-sandbox/word-search

## Gameplay

- 50 fixed puzzle sheets; each sheet has 10 target words and a 10×10 letter grid.
- Each target has a short English definition as its clue.
- Tap a clue to reveal its answer; tap it again to hide the answer.
- Find a word by dragging from its first letter to its last in a straight horizontal, vertical, or diagonal line. All eight directions are supported. Reverse-order selections do not count.
- Found words are marked on the grid. Each correct answer triggers a short confetti effect.
- Completing a sheet triggers a fanfare and looping fireworks. Press **NEXT** to continue.
- Sound effects can be switched on or off.
- At most five sheets can be completed per device-local calendar day. Uncompleted sheets are selected randomly; completed sheets are not selected again.
- Today’s and lifetime completion counts are displayed.

## Progress and device storage

Progress is stored in the browser's LocalStorage on the current device. There is no account or server-side synchronization.

- Progress key: `wordSearchAdventure.v1`
- Sound preference key: `wordSearch.soundEnabled.v1`
- Progress contains the completed-sheet records, in-progress found words, and current sheet ID.
- Daily limits and completion dates use the device's local calendar date.

Clearing website data or using another browser/device does not transfer progress.

## Reset and cache tools

- [Reset progress and app cache](https://kh-sandbox.github.io/word-search/reset-progress.html): clears saved answers/completions, Cache Storage, and Service Worker registrations, then returns to the game.
- [Clear app cache only](https://kh-sandbox.github.io/word-search/clear-cache.html): removes Cache Storage and Service Worker registrations while preserving progress; the user chooses when to reopen the game.

The Service Worker in `sw.js` caches the app shell for offline/repeat access. Its current cache name is `word-search-adventure-v2`.

## Development

This is a static client-side app. The game, puzzle data, styles, and interaction logic are in `index.html`. There is no build step or package installation.

For local testing, serve the repository root with a static HTTP server. This allows Service Worker behavior to be tested; opening the file directly does not provide the same environment.

### Puzzle data

The 50 puzzle definitions are held in two arrays in `index.html`:

- `PUZZLES`: the first four sheets.
- `EXTRA_PUZZLES`: the remaining 46 sheets, appended to `PUZZLES`.

Each puzzle has a unique `id`, a `title`, ten `[WORD, clue]` pairs, and a fixed 10×10 `grid`. Keep the grid and word list consistent. See [docs/PUZZLE_DATA.md](docs/PUZZLE_DATA.md) before editing puzzle content.

### Deploy

GitHub Actions deploys the repository root to GitHub Pages on every push to `main`, and can also be run manually:

- Workflow: `.github/workflows/pages.yml`
- [Deployment runs](https://github.com/KH-sandbox/word-search/actions)

A change is not considered published until the corresponding Actions run has completed successfully and its **Deploy** step has succeeded.

## Project instructions

Read [AGENTS.md](AGENTS.md) before making changes. It defines the project invariants, validation expectations, and handoff/deployment procedure.
