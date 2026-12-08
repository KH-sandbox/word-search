# Agent Instructions

## Start here
Read this file and [README.md](README.md), then consult the relevant documents: [project](docs/PROJECT_SPEC.md), [word selection](docs/WORD_SELECTION_GUIDELINES.md), [clue writing](docs/CLUE_WRITING_GUIDELINES.md), [data validation](docs/PUZZLE_DATA.md), [architecture](docs/ARCHITECTURE.md), and [operations](docs/OPERATIONS.md). Inspect the current repository and implementation before editing.

## Source of truth
- `index.html`: app, styles, puzzle data and client-side logic.
- `sw.js`, `manifest.webmanifest`, `icon.svg`, `reset-progress.html`, `clear-cache.html`: supporting app files.
- Puzzle arrays: `PUZZLES` and `EXTRA_PUZZLES` in `index.html`.
- If code and documentation disagree, inspect the implementation and update the relevant document.

## Content requirements
- Follow [WORD_SELECTION_GUIDELINES.md](docs/WORD_SELECTION_GUIDELINES.md) for targets.
- Follow [CLUE_WRITING_GUIDELINES.md](docs/CLUE_WRITING_GUIDELINES.md) for clues.
- Follow [PUZZLE_DATA.md](docs/PUZZLE_DATA.md) for structure, validation and per-sheet whole-grid placement distribution.
- Every clue must explain meaning. First-letter, letter-count, spelling-pattern and generic category-only clues are not acceptable. Distribute each sheet's ten target words across all four grid regions and use the required 5 diagonal / 3 horizontal / 2 vertical placement mix; do not accept a technically valid but visibly clustered board.

## Product invariants
- Preserve the separate collections: Da has 50 sheets for a 10-year-old; Ib has 50 sheets for a 7-year-old. Each sheet has ten distinct targets and a 10×10 grid.
- Word selection is a straight line in one of eight directions, from first letter to last; reverse-order matching is unsupported.
- Preserve independent progress: Ib uses `wordSearchAdventure.v1`; Da uses `wordSearchAdventure.da.v1`; selected mode uses `wordSearch.activeMode.v1`. Never overwrite, merge or reset either profile when switching modes. Keep `wordSearch.soundEnabled.v1` unchanged.
- Daily limit: three completed sheets per learner mode, based on device-local calendar date. Enforce the cap on startup, mode switch, grid interaction and next-sheet navigation; preserve unfinished progress when blocked.
- Preserve touch usability and iPad portrait layout.
- Do not delete or reset saved progress or existing data unless explicitly authorized.

## Change and release procedure
1. Define the requested change and affected files.
2. Make the smallest complete change; preserve unrelated behavior.
3. Run relevant checks in [OPERATIONS.md](docs/OPERATIONS.md). Puzzle changes require structural, placement, duplication, balance and clue-quality review.
4. Inspect the full diff for accidental changes, stale comments, duplicated logic and temporary debugging code.
5. Update affected documents only; keep each focused and avoid duplicating entire specifications.
6. Before committing, verify documentation is concise, accurate, consistent and free of discussion residue, rejected alternatives and speculation.
7. Commit to `main` unless another branch is requested.
8. For deployable changes, verify the Actions run for the final commit completed successfully and its Deploy step succeeded before reporting publication.
9. Report the commit, actual checks, deployment status and unresolved issues. Never claim physical-device testing unless performed.

Do not introduce frameworks, backends, dependencies or services unless required. Do not claim automated tests exist unless implemented and run.
