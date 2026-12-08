# Current Handoff

**Snapshot date:** 2026-12-08  
**Repository:** `KH-sandbox/word-search`  
**Branch:** `main`  
**Live site:** https://kh-sandbox.github.io/word-search/

## Product state
Two modes: Da (10-year-old, 10 sheets) and Ib (7-year-old, existing 50 sheets). Each sheet has ten target words and a 10×10 grid. Meaning-based English clues reveal/hide their answer on tap. Word selection uses eight straight-line directions and forward spelling order. Correct words trigger confetti; sheet completion triggers fanfare and looping fireworks. Sound can be toggled. Daily completion limit is five per mode. Da and Ib progress are stored independently in browser LocalStorage. Existing Ib progress key remains unchanged.

## Learner modes and storage
- Da: 10 sheets; themes are SCIENCE, EARTH SCIENCE, SPACE, OCEAN LIFE, GEOGRAPHY, INVENTIONS, ANCIENT WORLD, ART & DESIGN, MUSIC, and SPORTS & MOVEMENT.
- Ib: original 50 sheets and existing saved data.
- `wordSearchAdventure.v1` remains the Ib progress key. Da uses `wordSearchAdventure.da.v1`; the selected mode uses `wordSearch.activeMode.v1`.
- Da grids are reproducibly generated from fixed word sets and seeds. The generator retries until each target occurs exactly once in its 10×10 grid.
- Reset-all clears both progress profiles and the selected-mode preference. Cache-only reset preserves both.

## Documentation map
- `README.md`: overview and entry points.
- `AGENTS.md`: agent instructions.
- `docs/PROJECT_SPEC.md`: product behavior and theme list.
- `docs/WORD_SELECTION_GUIDELINES.md`: vocabulary selection and balance.
- `docs/CLUE_WRITING_GUIDELINES.md`: semantic clue rules.
- `docs/PUZZLE_DATA.md`: schema and validation.
- `docs/ARCHITECTURE.md`: source files and runtime behavior.
- `docs/OPERATIONS.md`: local preview, QA, commit and deployment.

## Known content QA issues
A full grid scan found unintended additional occurrences: CAMPING (PACK and WOOD), BEACH (SAND), BUGS (BEE).

The collection has repeated target words across sheets. Review under the reuse policy; cross-theme reuse is not automatically invalid.

The data audit confirms 50 sheets, 500 target entries, 500 clues, ten words per sheet and 10×10 grids. Mechanical first-letter/letter-count clue templates are absent. This is not a claim that all clues have completed manual semantic review.

## Verification boundary
Static source/data inspection is possible. No physical iPad/iPhone test is claimed. No automated test suite is currently part of the repository.

## Continue work
Read `AGENTS.md`, inspect the current `main` branch, consult the document for the affected area, rerun relevant QA and update this handoff when project state or unresolved issues change.
