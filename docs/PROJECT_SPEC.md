# Project Specification

## Purpose and audience
A private-use English vocabulary game for a young learner. It combines short meaning-based English clues with a letter-search activity. Interface and clue language should be accessible to an early elementary-school learner.

## Puzzle collection
- Each learner mode has 50 themed sheets: Da for a 10-year-old and Ib for a 7-year-old.
- 50 themed sheets; 10 target words per sheet.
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
10. CLOTHES
11. TOYS
12. SPORTS
13. MUSIC
14. JOBS
15. PLACES
16. ROOMS
17. FURNITURE
18. KITCHEN
19. FRUIT
20. VEGETABLES
21. BAKERY
22. DRINKS
23. BREAKFAST
24. CAMPING
25. BEACH
26. OCEAN
27. FOREST
28. FLOWERS
29. WEATHER
30. SPACE
31. EARTH
32. SEASONS
33. TIME
34. SCHOOL THINGS
35. CLASSROOM
36. GAMES
37. ACTIONS
38. FEELINGS
39. FAMILY
40. FRIENDS
41. BIRDS
42. BUGS
43. FARM
44. WILD ANIMALS
45. DINOSAURS
46. INSTRUMENTS
47. TOOLS
48. BUILDING
49. TRAVEL
50. CLEANING

## Gameplay
Display current sheet, sheet progress, today's and lifetime completion counts. Mark found words in the grid and clue list. Correct words trigger confetti. Completing a sheet triggers fanfare and looping fireworks until NEXT. Provide sound on/off control; NEXT appears after all ten words are found.

## Progression and persistence
Maximum three completed sheets per device-local calendar day, separately for each learner mode. When a mode reaches its limit, block further play in that mode until the next local day; preserve any unfinished sheet progress and resume it the next day. Select randomly from sheets not yet completed; completed sheets are not selected again. Save in-progress words and completion records in separate browser LocalStorage records for Da and Ib. Progress is local to one browser/device; no account or synchronization.

## Reset utilities
The reset page offers progress-plus-cache reset and cache-only reset. See [ARCHITECTURE.md](ARCHITECTURE.md) and [OPERATIONS.md](OPERATIONS.md).
