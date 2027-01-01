# Puzzle Data Format and Validation

## Source location
Ib puzzle data is in `index.html`: the first four sheets plus 47 `EXTRA_PUZZLES` are assembled as `IB_PUZZLES`. Da word/clue sets and deterministic seeded grid generation are in `da-puzzles.js`; the generated grid is reproducible and checked for exactly one occurrence of each target.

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

## Whole-grid placement distribution

Place the ten target words across the entire 10×10 board rather than allowing them to cluster in one area or along a small number of edges. Apply these placement-balance rules to every sheet:

- Divide the board into four 5×5 regions: upper-left, upper-right, lower-left and lower-right.
- Classify each word by the midpoint of its placement path. Distribute those midpoints so that each region contains 2–3 words (a 3/3/2/2 split).
- Use five diagonal placements, three horizontal placements and two vertical placements per sheet.
- Avoid concentrating words near the top edge, right edge or any other single edge. The four-region distribution must remain balanced even when word lengths differ.
- Keep placements spatially separated where possible. Avoid forming tight clusters; do not place several words in the same small area merely because their paths do not overlap.
- Review the visual distribution after generation. If the board still looks clustered, reposition words and regenerate filler letters; passing structural checks alone is not sufficient.

These are per-sheet layout requirements, not collection-wide averages. If a word list cannot satisfy them cleanly, revise the placements or rebuild the grid rather than silently relaxing the distribution.

## Matching
The player selects a straight contiguous line in one of eight directions. Letters must spell the target from first to last; reverse-order selections are not accepted.

## Validation
After any word, clue, grid or placement change, audit all sheets.

**Structure**
- Ib and Da each have 51 puzzles; IDs are unique within each collection.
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
Ib and Da each have 51 sheets, 510 target entries and 510 clues. All sheets have ten words and 10×10 grids. The new Minecraft sheet in each collection has been checked for ten distinct targets, intended-coordinate matches, the 5 diagonal / 3 horizontal / 2 vertical mix, balanced midpoint regions and exactly one whole-grid occurrence per target. The 50 existing Da sheets retain their original deterministic seeded generation; their IDs are preserved. Da includes nine cross-sheet repeated terms used in distinct contexts: BALANCE, COMPASS, CONDUCTOR, FRICTION, JOINT, MINERAL, PATTERN, PREDATOR and SYMMETRY. No first-letter/letter-count mechanical clue templates remain.

A grid scan found unintended additional occurrences: CAMPING (PACK and WOOD), BEACH (SAND), BUGS (BEE). The collection also has repeated targets across sheets; review them under the reuse policy. Cross-theme reuse is not automatically invalid.
