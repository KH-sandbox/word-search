# Word Search Adventure

A touch-first English word-search game for a young learner, designed primarily for iPad.

**Game:** https://kh-sandbox.github.io/word-search/  
**Repository:** https://github.com/KH-sandbox/word-search

## Features
- 50 themed sheets, 10 target words and a 10×10 grid per sheet.
- Meaning-based English clues; tap to reveal or hide the answer.
- Drag from first letter to last in a straight line; eight directions are supported.
- Confetti for correct answers; fanfare and looping fireworks on completion.
- Sound-effects toggle; maximum five completed sheets per device-local calendar day.
- Progress saved in the current browser.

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

## Progress storage
Progress is local to the browser/device; there is no account or synchronization.
- Progress key: `wordSearchAdventure.v1`
- Sound preference: `wordSearch.soundEnabled.v1`

## Reset tools
- [Reset progress and app cache](https://kh-sandbox.github.io/word-search/reset-progress.html)
- [Clear app cache only](https://kh-sandbox.github.io/word-search/clear-cache.html)

## Publishing
GitHub Actions deploys the repository root to GitHub Pages on pushes to `main`. A commit is published only after the matching workflow's Deploy step succeeds. See [OPERATIONS.md](docs/OPERATIONS.md).
