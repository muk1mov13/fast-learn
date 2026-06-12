# Crossword Stage — Design Spec
Date: 2026-06-07

## Overview
Replace the current `CrosswordStage` (simple list of clues with tap-to-reveal) with a visual crossword puzzle: a rendered grid, interactive input, and answer validation. No JSON schema changes — the existing `orientation`/`clue`/`answer` fields are sufficient; word positions are computed at runtime.

## Architecture

### 1. CrosswordSolver (`lib/features/topic/stages/crossword_solver.dart`)
Pure Dart class. Input: `List<CrosswordClue>`. Output: `List<PlacedWord>` + grid bounds.

**Algorithm:**
1. Sort clues by answer length descending.
2. Place the longest horizontal word at (0, 0).
3. For each remaining word, iterate all already-placed words and find shared letters (intersections).
4. For each valid intersection, check that placement doesn't conflict with existing cells.
5. Score each candidate by number of crossings (more = better). Place the highest scorer.
6. Repeat until all words placed or no valid placement found (fallback: stack below with gap).
7. Normalize coordinates so min row/col = 0. Assign clue numbers (top-to-bottom, left-to-right).

**Output types:**
```dart
class PlacedWord {
  final int number;       // clue number in grid
  final CrosswordClue clue;
  final int row, col;
  final bool isHorizontal;
}
```

### 2. CrosswordStage rewrite (`lib/features/topic/stages/reinforce_stages.dart`)
Replaces existing `CrosswordStage` class in the same file. State:
- `List<PlacedWord> _placed` — computed once in `initState`
- `int? _selectedIdx` — which word is highlighted
- `Set<int> _solved` — indices of correctly answered words
- `TextEditingController _input`

### 3. UI Layout (top → bottom scroll)
```
StageTag
Title + subtitle

[CrosswordGrid widget]          ← custom painter or GridView
                                   black cells for empty, white for letters
                                   numbered cells, selected=blue, solved=green

[InputArea]                     ← visible only when a word is selected
  clue number + direction label
  clue text
  letter boxes (one per letter, filled as user types)
  "Tekshirish" button

[CluesList]
  Tab: "→ Gorizontal" | "↓ Vertikal"
  Each row: number, clue text
  Solved rows: faded + ✓ + answer shown
  Tap row → select that word in grid
```

### 4. CrosswordGrid widget
Rendered with `GridView` (fixed cell size 28×28, gap 2). Cells:
- **Black** — no PlacedWord covers this (row, col)
- **Empty** — covered, no letter entered or not solved
- **Solved** — correct letter shown, green background
- **Selected** — word highlighted in blue

Tapping a non-black cell finds the word covering it (prefers the word in the last-used direction; cycles on second tap).

### 5. Interaction flow
1. User taps a numbered cell or a clue row → `_selectedIdx` set, grid highlights word.
2. Input area shows letter boxes + text field. Letter boxes update as user types.
3. "Tekshirish" pressed:
   - Match: `_solved.add(idx)`, green animation on cells, haptic success, input cleared.
   - No match: shake animation on letter boxes, input cleared.
4. All solved → show completion banner ("Krossvord yechildi! 🎉").

### 6. Answer normalization
`answer.toUpperCase()` for comparison; strip `'` apostrophes from both stored answer and user input before comparing (handles `TA'LIM` → `TALIM`).

## Out of scope
- Saving crossword progress to `SharedPreferences` (supplementary stage, not graded)
- Timer or scoring
- Keyboard navigation

## Files changed
| File | Change |
|------|--------|
| `lib/features/topic/stages/reinforce_stages.dart` | Rewrite `CrosswordStage` class |
| `lib/features/topic/stages/crossword_solver.dart` | New file |
