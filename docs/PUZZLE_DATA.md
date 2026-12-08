# Puzzle Data Contract

## Location and structure

Puzzle data lives in `index.html`:

- `PUZZLES` contains the first four sheets.
- `EXTRA_PUZZLES` contains the other 46 sheets and is appended with `PUZZLES.push(...EXTRA_PUZZLES)`.

Each puzzle object has this shape:

```js
{
  id: "unique-id",
  title: "THEME",
  words: [
    ["WORD", "A concise English clue describing the word's meaning."]
    // exactly ten entries
  ],
  grid: [
    "ABCDEFGHIJ"
    // exactly ten rows, each exactly ten uppercase letters
  ]
}
```

The game matches the exact target string while the player drags through adjacent cells in a straight horizontal, vertical, or diagonal line. All eight directions are supported. A selection must spell the target from its first letter to its last; reverse-order selections are not accepted.

## Authoring rules

- Use one unique puzzle ID and title per sheet.
- Include exactly ten distinct target words.
- Keep each clue semantically useful: define the object, action, quality, or concept in simple natural English suitable for a young learner.
- Avoid clues that merely disclose spelling mechanics (for example, first letter or number of letters).
- Keep all grid letters uppercase A–Z.
- Place every target as a contiguous straight line in one of the eight supported directions.
- Check the entire grid for unintended additional occurrences of every target, not only the intended placement.
- Keep the grid, word list, and any placement metadata synchronized if metadata is present.

## Validation checklist

Run a complete audit over all sheets after any grid or word-list change:

1. 50 sheets total; unique IDs and titles.
2. 10 distinct words per sheet.
3. Every grid is exactly 10×10.
4. Every target occurs in the grid in a selectable direction.
5. Each target has exactly one selectable occurrence.
6. Every clue describes its target accurately and at an appropriate reading level.
7. No mechanical placeholder clues remain.

A data change is not fully validated if any target has zero or multiple selectable occurrences.

## Current audit note

The current source contains 50 sheets, 500 clues, ten words per sheet, and 10×10 grids. The 500 clues do not contain the previously used mechanical first-letter/letter-count template. A grid-occurrence scan still finds additional occurrences for CAMPING: PACK and WOOD; BEACH: SAND; BUGS: BEE. These are unresolved content-quality issues.
