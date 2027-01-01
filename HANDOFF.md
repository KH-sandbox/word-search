# Current Handoff

**Snapshot date:** 2027-01-01  
**Repository:** `KH-sandbox/word-search`  
**Branch:** `main`  
**Live site:** https://kh-sandbox.github.io/word-search/

## Product state
Two modes: Da (10-year-old, 51 sheets) and Ib (7-year-old, 51 sheets). Each sheet has ten target words and a 10×10 grid. Target placements must be distributed across four 5×5 regions (2–3 path midpoints per region), with five diagonal, three horizontal and two vertical words; avoid edge concentration and tight clusters. Meaning-based English clues reveal/hide their answer on tap. Word selection uses eight straight-line directions and forward spelling order. Correct words trigger confetti; sheet completion triggers fanfare and looping fireworks. Sound can be toggled. Daily completion limit is three per mode per device-local day, counted from saved completion records. At the limit, startup, mode switching, grid answers and NEXT navigation are blocked; the last sheet ID and unfinished progress are preserved for the next local day. Da and Ib progress are stored independently in browser LocalStorage. Existing Ib progress key remains unchanged.

## Learner modes and storage
- Da: 51 sheets across science, nature, technology, geography, history, arts, language, community, everyday knowledge and Minecraft.
- Ib: 51 sheets, including the new Minecraft sheet at No. 10; existing saved data is preserved.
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

Ib and Da each have 51 sheets, 510 target entries and 510 clues. Every sheet has ten words and a 10×10 grid. The new Minecraft sheet is No. 10 in both modes, inserted after BODY for Ib and MUSIC for Da. Existing Da sheet IDs are preserved, so saved progress remains attached to the same pre-existing sheets. Both new grids passed exact placement, orientation, region-balance and whole-grid occurrence checks. The 50 existing Da grids retain their runtime-compatible seeded generation; every target appears exactly once. Da has nine cross-sheet repeated target terms, each used in distinct subject contexts: BALANCE, COMPASS, CONDUCTOR, FRICTION, JOINT, MINERAL, PATTERN, PREDATOR and SYMMETRY. This audit checks structure and grid placement; it is not a claim of independent native-speaker review.

## Verification boundary
Static source/data inspection is possible. No physical iPad/iPhone test is claimed. No automated test suite is currently part of the repository.

## Continue work
Read `AGENTS.md`, inspect the current `main` branch, consult the document for the affected area, rerun relevant QA and update this handoff when project state or unresolved issues change.
