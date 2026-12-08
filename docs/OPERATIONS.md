# Development, QA and Publishing

## Local preview
Serve the repository root with a static HTTP server:
```bash
python3 -m http.server 8000
```
Open http://localhost:8000/. A local server is required to test Service Worker behavior. There is no package installation or compilation step.

## Change workflow
1. Read [AGENTS.md](../AGENTS.md) and the document for the affected area.
2. Inspect current implementation and data.
3. Make the smallest complete change.
4. Update documents when behavior, content rules, data format or operations change.
5. Review the complete diff.

## Puzzle-content workflow
1. Select ten targets using [WORD_SELECTION_GUIDELINES.md](WORD_SELECTION_GUIDELINES.md).
2. Write semantic clues using [CLUE_WRITING_GUIDELINES.md](CLUE_WRITING_GUIDELINES.md).
3. Construct the 10×10 grid and placement metadata.
4. Run the full audit in [PUZZLE_DATA.md](PUZZLE_DATA.md).
5. Review theme coverage, length variation, difficulty, repeats and clue ambiguity.
6. Do not publish a sheet with unresolved placement or content defects.

## Code QA
For JavaScript changes, check syntax and inspect changed event/state paths. Test relevant answer-selection, clue-toggle, NEXT, reset and reload flows. Check touch and keyboard accessibility. Review responsive CSS, especially iPad portrait layout, when changing layout or input.

For persistence or Service Worker changes, verify progress compatibility and test progress reset and cache-only reset independently. Update the Service Worker cache version when required.

Distinguish static inspection from tests actually executed. Do not claim physical iPad/iPhone testing unless performed.

## Pre-commit review
Inspect the full diff, including documentation. Confirm scope, no unrelated puzzle-data changes, and no stale, duplicated, speculative or discussion-history documentation. Record known unresolved defects in [HANDOFF.md](../HANDOFF.md).

## Learner data and reset\n- Da and Ib progress are stored separately; switching modes must not alter the inactive profile.\n- Reset-all removes both progress keys and the saved mode preference. Cache-only reset preserves learner data.\n- The Service Worker app shell includes `da-puzzles.js`; bump its cache version when changing cached app resources.\n\n## Publishing
GitHub Actions deploys the repository root to GitHub Pages on pushes to `main`.
- Workflow: `.github/workflows/pages.yml`
- Live site: https://kh-sandbox.github.io/word-search/
- Actions: https://github.com/KH-sandbox/word-search/actions

A commit is not published until the Actions run for that exact commit completes and the Deploy step succeeds. Verify the run and job steps before reporting completion.

## Reset tools
`reset-progress.html` clears saved progress and app caches. `clear-cache.html` clears app caches but preserves saved progress.
