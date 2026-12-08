# Agent Instructions

## Purpose

Maintain Word Search Adventure, a private-use English word-search game for a child. The live application is https://kh-sandbox.github.io/word-search/ and the source repository is https://github.com/KH-sandbox/word-search.

## Read before changing code

1. Read this file and the relevant sections of [README.md](README.md).
2. For puzzle edits, read [docs/PUZZLE_DATA.md](docs/PUZZLE_DATA.md).
3. Inspect the current implementation and current GitHub state. Do not rely on a previous chat summary as the source of truth.

## Product invariants

- Keep the app static and client-side unless the user explicitly changes that requirement.
- Preserve the 50-sheet structure, 10 target words per sheet, and 10×10 fixed grids.
- Clues must explain the meaning of the target in simple, natural English suitable for a young learner. Do not use empty mechanical clues such as letter-count or first-letter descriptions as substitutes for definitions.
- Word selection must remain a straight line in one of eight directions, from the first letter to the last. Do not silently enable reverse-order matching.
- Preserve progress compatibility. The current LocalStorage progress key is `wordSearchAdventure.v1`; the sound preference key is `wordSearch.soundEnabled.v1`. Do not rename or change stored data shapes without a migration plan.
- The daily completion limit is five sheets, calculated using the device's local calendar date.
- Preserve touch usability and the iPad portrait layout when changing layout or pointer handling.
- Do not delete or reset user progress, puzzle data, or existing assets unless explicitly authorized.

## Puzzle data contract

The arrays `PUZZLES` and `EXTRA_PUZZLES` in `index.html` together define the 50 sheets. Each puzzle has a unique `id`, a `title`, ten `[WORD, clue]` pairs, and a 10-row by 10-column uppercase grid.

Before accepting a puzzle-data change, validate:
- Exactly 50 sheets overall, with unique IDs and titles.
- Exactly 10 distinct target words per sheet.
- Exactly 10 rows of 10 letters per grid.
- Every target can be selected exactly as written in at least one straight-line direction among the eight supported directions.
- No target has unintended additional occurrences that could make matching ambiguous.
- Clues are semantically accurate, concise, and understandable to a young English learner.
- No target word is duplicated within a sheet.

The current source has known grid-occurrence QA issues: the grid scan finds additional occurrences for PACK and WOOD in CAMPING, SAND in BEACH, and BEE in BUGS. Do not describe the puzzle data as fully validated until these are resolved and the full audit passes.

## Change and review procedure

1. Identify the exact files and behavior affected. Keep changes scoped to the request.
2. Preserve unrelated working behavior and existing progress.
3. Review the final diff, not just the intended edits. Check for accidental data changes, duplicated logic, stale comments, temporary debugging code, and documentation that describes obsolete behavior.
4. Run appropriate static checks. For puzzle changes, run the complete data validation described above. For JavaScript changes, check syntax and inspect the changed interaction paths.
5. Update documentation only when the implemented behavior or operating procedure changes. Documentation must describe the current system, not the history of discussions or rejected alternatives.
6. Before committing, verify that documentation is concise, internally consistent, and free of discussion residue, speculative statements, and unsupported claims.
7. Commit the reviewed changes to `main` unless the user requests another branch.
8. After a code or deployable-site change, wait for the matching GitHub Actions run. Verify that the run completed successfully and that the **Deploy** step succeeded before saying the change is published.
9. Report the commit, checks performed, deployment result, and any remaining limitations. Do not claim physical-device testing unless it was actually performed.

## Deployment

The workflow `.github/workflows/pages.yml` publishes the repository root to GitHub Pages on pushes to `main`. A successful commit alone is not proof of publication. Verify the Actions run for the exact commit.

## Scope discipline

- Do not introduce a framework, build system, backend, dependency, or new service for a change that can be handled by the existing static app.
- Do not add historical decision logs or lists of rejected approaches to the project documentation.
- Do not infer that a feature works on a physical iPad/iPhone from source inspection alone.
- Do not claim automated tests exist unless they have actually been added and run.
