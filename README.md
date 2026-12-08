# Word Search Adventure

A touch-first English word-search game for a young learner, designed primarily for iPad.

**Game:** https://kh-sandbox.github.io/word-search/  
**Repository:** https://github.com/KH-sandbox/word-search

## Features
- Two learner modes: Da (10-year-old, 50 sheets) and Ib (7-year-old, the existing 50 sheets). Each sheet has 10 target words and a 10×10 grid.
- Meaning-based English clues; tap to reveal or hide the answer.
- Drag from first letter to last in a straight line; eight directions are supported.
- Confetti for correct answers; fanfare and looping fireworks on completion.
- Sound-effects toggle; maximum three completed sheets per learner mode per device-local calendar day.
- Da and Ib progress is saved separately in the current browser.

## Documentation
- [Agent instructions](AGENTS.md)
- [Project specification](docs/PROJECT_SPEC.md)
- [Word selection guidelines](docs/WORD_SELECTION_GUIDELINES.md)
- [Clue writing guidelines](docs/CLUE_WRITING_GUIDELINES.md)
- [Puzzle data and validation](docs/PUZZLE_DATA.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Development, QA and publishing](docs/OPERATIONS.md)
- [Current handoff](HANDOFF.md)

## Local development
Static HTML, CSS and vanilla JavaScript; no build step or package installation. Serve the repository root with a static HTTP server to test Service Worker behavior.

## Learner modes
- **Da:** 10-year-old mode with 50 sheets.
- **Ib:** 7-year-old mode with the existing 50 sheets.
- Switch with the Da / Ib control. The selected mode is remembered.
- Progress, completion history and daily limit are independent for each mode.

## Progress storage
Progress is local to the browser/device; there is no account or synchronization.
- Ib progress key: `wordSearchAdventure.v1` (existing records retained).\n- Da progress key: `wordSearchAdventure.da.v1`.\n- Selected mode key: `wordSearch.activeMode.v1`
- Sound preference: `wordSearch.soundEnabled.v1`

## Reset tools
- [Reset progress and app cache](https://kh-sandbox.github.io/word-search/reset-progress.html)
- [Clear app cache only](https://kh-sandbox.github.io/word-search/clear-cache.html)

## Publishing
GitHub Actions deploys the repository root to GitHub Pages on pushes to `main`. A commit is published only after the matching workflow's Deploy step succeeds. See [OPERATIONS.md](docs/OPERATIONS.md).
