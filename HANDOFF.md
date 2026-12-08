# Current Handoff

**Snapshot date:** 2026-12-08  
**Repository:** `KH-sandbox/word-search`  
**Branch:** `main`  
**Live site:** https://kh-sandbox.github.io/word-search/

## Product state
Two modes: Da (10-year-old, 50 sheets) and Ib (7-year-old, 50 sheets). Each sheet has ten target words and a 10×10 grid. Target placements must be distributed across four 5×5 regions (2–3 path midpoints per region), with five diagonal, three horizontal and two vertical words; avoid edge concentration and tight clusters. Meaning-based English clues reveal/hide their answer on tap. Word selection uses eight straight-line directions and forward spelling order. Correct words trigger confetti; sheet completion triggers fanfare and looping fireworks. Sound can be toggled. Daily completion limit is three per mode per device-local day, counted from saved completion records. At the limit, startup, mode switching, grid answers and NEXT navigation are blocked; the last sheet ID and unfinished progress are preserved for the next local day. Da and Ib progress are stored independently in browser LocalStorage. Existing Ib progress key remains unchanged.

## Learner modes and storage
- Da: 50 sheets across science, nature, technology, geography, history, arts, language, community and everyday knowledge.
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

Da has nine repeated target terms across sheets, each used in distinct contexts; these are retained under the cross-theme reuse policy.

Ib has 50 sheets, 500 target entries and 500 clues. Da has 50 sheets, 500 target entries and 500 clues. Every sheet has ten words and a 10×10 grid. All 50 Da grids were regenerated with the runtime-compatible seeded algorithm; every target appears exactly once. Da has nine cross-sheet repeated target terms, each used in distinct subject contexts: BALANCE, COMPASS, CONDUCTOR, FRICTION, JOINT, MINERAL, PATTERN, PREDATOR and SYMMETRY. This audit checks structure and grid placement; it is not a claim of independent native-speaker review.

## Verification boundary
Static source/data inspection is possible. No physical iPad/iPhone test is claimed. No automated test suite is currently part of the repository.

## Continue work
Read `AGENTS.md`, inspect the current `main` branch, consult the document for the affected area, rerun relevant QA and update this handoff when project state or unresolved issues change.
