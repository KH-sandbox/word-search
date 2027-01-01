# Project Specification

## Purpose and audience
A private-use English vocabulary game for a young learner. It combines short meaning-based English clues with a letter-search activity. Interface and clue language should be accessible to an early elementary-school learner.

## Puzzle collection
- Each learner mode has 51 themed sheets: Da for a 10-year-old and Ib for a 7-year-old.
- 51 themed sheets; 10 target words per sheet.
- One fixed 10×10 uppercase grid per sheet.
- One English meaning clue per target.
- Drag a straight line from first letter to last. Horizontal, vertical and diagonal lines are supported. Selected letters must spell the target in forward order.
- Tapping a clue toggles its answer.

Content rules are defined in [WORD_SELECTION_GUIDELINES.md](WORD_SELECTION_GUIDELINES.md) and [CLUE_WRITING_GUIDELINES.md](CLUE_WRITING_GUIDELINES.md).

## Theme sequence
1. ANIMALS
2. FOOD
3. HOME & SCHOOL
4. NATURE & WEATHER
5. TRANSPORT
6. COLORS
7. SHAPES
8. NUMBERS
9. BODY
10. MINECRAFT
11. CLOTHES
12. TOYS
13. SPORTS
14. MUSIC
15. JOBS
16. PLACES
17. ROOMS
18. FURNITURE
19. KITCHEN
20. FRUIT
21. VEGETABLES
22. BAKERY
23. DRINKS
24. BREAKFAST
25. CAMPING
26. BEACH
27. OCEAN
28. FOREST
29. FLOWERS
30. WEATHER
31. SPACE
32. EARTH
33. SEASONS
34. TIME
35. SCHOOL THINGS
36. CLASSROOM
37. GAMES
38. ACTIONS
39. FEELINGS
40. FAMILY
41. FRIENDS
42. BIRDS
43. BUGS
44. FARM
45. WILD ANIMALS
46. DINOSAURS
47. INSTRUMENTS
48. TOOLS
49. BUILDING
50. TRAVEL
51. CLEANING
## Gameplay
Display current sheet, sheet progress, today's and lifetime completion counts. Mark found words in the grid and clue list. Correct words trigger confetti. Completing a sheet triggers fanfare and looping fireworks until NEXT. Provide sound on/off control; NEXT appears after all ten words are found.

## Progression and persistence
Maximum three completed sheets per device-local calendar day, separately for each learner mode. Count all completion records saved for the active mode with today's local date. Once the saved count reaches three, block the current game view and all further word selections or next-sheet navigation until the next local day; do not discard the last sheet ID or unfinished progress. On the next day, resume the last unfinished sheet; if the last sheet was completed, select another uncompleted sheet. Save in-progress words, last sheet ID and completion records in separate browser LocalStorage records for Da and Ib. Progress is currently local to one browser/device; account-based synchronization is not implemented.

## Reset utilities
The reset page offers progress-plus-cache reset and cache-only reset. See [ARCHITECTURE.md](ARCHITECTURE.md) and [OPERATIONS.md](OPERATIONS.md).
