# Puzzle Data Format and Validation

## Source location
Ib puzzle data is in `index.html`: the first four sheets plus 46 `EXTRA_PUZZLES` are assembled as `IB_PUZZLES`. Da word/clue sets and deterministic seeded grid generation are in `da-puzzles.js`; the generated grid is reproducible and checked for exactly one occurrence of each target.

Each puzzle has a unique ID, title, ten word/clue pairs, a 10×10 uppercase grid and placement metadata.

## Data shape
```js
{
  id: "unique-id",
  title: "THEME",
  words: [["WORD", "A meaning-based English clue."]],
  grid: ["ABCDEFGHIJ"],
  placements: [["0,0", "0,1", "0,2", "0,3"]]
}
```
The example shows the shape only. Each words array has exactly ten distinct targets. Each grid has ten strings of ten uppercase letters. Placement metadata stores intended coordinates for each word in word-list order.

## Matching
The player selects a straight contiguous line in one of eight directions. Letters must spell the target from first to last; reverse-order selections are not accepted.

## Validation
After any word, clue, grid or placement change, audit all sheets.

**Structure**
- Ib and Da each have 50 puzzles; IDs are unique within each collection.
- Exactly ten distinct targets per puzzle.
- Exactly ten grid rows, each ten uppercase letters.
- Exactly ten placement entries aligned with the word list.

**Placement**
- Each target matches letters at its intended coordinates.
- Each path is contiguous, straight and in one of eight directions.
- Each target is selectable in forward order.
- Scan the entire grid for every target; unintended additional occurrences can make selection ambiguous.
- Check accidental substrings and overlaps, not only repeated placement metadata.

**Content**
- Apply [WORD_SELECTION_GUIDELINES.md](WORD_SELECTION_GUIDELINES.md) and [CLUE_WRITING_GUIDELINES.md](CLUE_WRITING_GUIDELINES.md).
- Review collection-wide repeats, theme overlap and balance.
- Confirm every clue is accurate, age-appropriate, semantic and unambiguous.

Do not call the data fully validated while any structural, placement, duplication, balance or clue-quality issue remains. Record unresolved defects in [HANDOFF.md](../HANDOFF.md).

## Current audit baseline
Ib and Da each have 50 sheets, 500 target entries and 500 clues. All sheets have ten words and 10×10 grids. Da's seeded generator was exercised for all 50 sheets; every target appears exactly once. Da includes nine cross-sheet repeated terms used in distinct contexts: BALANCE, COMPASS, CONDUCTOR, FRICTION, JOINT, MINERAL, PATTERN, PREDATOR and SYMMETRY. No first-letter/letter-count mechanical clue templates remain.

A grid scan found unintended additional occurrences: CAMPING (PACK and WOOD), BEACH (SAND), BUGS (BEE). The collection also has repeated targets across sheets; review them under the reuse policy. Cross-theme reuse is not automatically invalid.
