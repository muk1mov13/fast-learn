# Crossword Stage Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the current list-of-clues CrosswordStage with a visual, interactive crossword grid — auto-layout from existing JSON, cell/clue tap to select word, text input with validation, correct answers revealed in grid.

**Architecture:** A new `CrosswordSolver` class auto-places words in a grid (no JSON changes). `CrosswordStage` is rewritten in-place inside `reinforce_stages.dart` using the solver output and four focused sub-widgets: grid, input area, clues tabs.

**Tech Stack:** Flutter, Dart 3 records `(int, int)`, `SingleTickerProviderStateMixin` for shake animation, existing `AppCard`/`AppColors`/`AppRadius` design tokens.

---

## File Map

| Path | Action | Responsibility |
|------|--------|---------------|
| `lib/features/topic/stages/crossword_solver.dart` | **Create** | `PlacedWord` type + `CrosswordSolver.solve()` algorithm |
| `lib/features/topic/stages/reinforce_stages.dart` | **Modify** | Replace `CrosswordStage` class only; leave `PracticalStage`, `ResourceStage`, `_Empty` unchanged |
| `test/crossword_solver_test.dart` | **Create** | Unit tests for solver |

---

## Task 1 — PlacedWord type + failing tests

**Files:**
- Create: `lib/features/topic/stages/crossword_solver.dart`
- Create: `test/crossword_solver_test.dart`

- [ ] **Step 1: Create crossword_solver.dart with PlacedWord only**

```dart
// lib/features/topic/stages/crossword_solver.dart
import '../../../data/models/models.dart';

class PlacedWord {
  final int number;
  final CrosswordClue clue;
  final int row;
  final int col;
  final bool isHorizontal;

  const PlacedWord({
    required this.number,
    required this.clue,
    required this.row,
    required this.col,
    required this.isHorizontal,
  });

  /// Answer normalized: uppercase, apostrophes removed.
  String get answer =>
      clue.answer.toUpperCase().replaceAll("'", '').replaceAll('’', '');

  int get length => answer.length;

  /// Maps each (row, col) → letter for this word.
  Map<(int, int), String> get cells {
    final result = <(int, int), String>{};
    for (int i = 0; i < length; i++) {
      final r = isHorizontal ? row : row + i;
      final c = isHorizontal ? col + i : col;
      result[(r, c)] = answer[i];
    }
    return result;
  }
}

class CrosswordSolver {
  static List<PlacedWord> solve(List<CrosswordClue> clues) {
    // TODO: implement
    return [];
  }
}
```

- [ ] **Step 2: Create test file**

```dart
// test/crossword_solver_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:texnik_ijodkorlik/features/topic/stages/crossword_solver.dart';
import 'package:texnik_ijodkorlik/data/models/models.dart';

const _simple = [
  CrosswordClue(orientation: 'Gorizontal', clue: 'Test 1', answer: 'APPLE'),
  CrosswordClue(orientation: 'Vertikal',   clue: 'Test 2', answer: 'APRICOT'),
  CrosswordClue(orientation: 'Gorizontal', clue: 'Test 3', answer: 'CACTUS'),
];

const _apostrophe = [
  CrosswordClue(orientation: 'Gorizontal', clue: 'Test', answer: "TA'LIM"),
];

void main() {
  group('PlacedWord', () {
    test('normalizes apostrophe in answer', () {
      const clue = CrosswordClue(orientation: 'Gorizontal', clue: 'x', answer: "TA'LIM");
      final w = PlacedWord(number: 1, clue: clue, row: 0, col: 0, isHorizontal: true);
      expect(w.answer, 'TALIM');
      expect(w.length, 5);
    });

    test('cells maps correctly for horizontal word', () {
      const clue = CrosswordClue(orientation: 'Gorizontal', clue: 'x', answer: 'ABC');
      final w = PlacedWord(number: 1, clue: clue, row: 2, col: 3, isHorizontal: true);
      expect(w.cells, {(2, 3): 'A', (2, 4): 'B', (2, 5): 'C'});
    });

    test('cells maps correctly for vertical word', () {
      const clue = CrosswordClue(orientation: 'Vertikal', clue: 'x', answer: 'ABC');
      final w = PlacedWord(number: 1, clue: clue, row: 1, col: 4, isHorizontal: false);
      expect(w.cells, {(1, 4): 'A', (2, 4): 'B', (3, 4): 'C'});
    });
  });

  group('CrosswordSolver', () {
    test('returns empty for empty input', () {
      expect(CrosswordSolver.solve([]), isEmpty);
    });

    test('places all words', () {
      final placed = CrosswordSolver.solve(_simple);
      expect(placed.length, _simple.length);
    });

    test('no letter conflicts in resulting grid', () {
      final placed = CrosswordSolver.solve(_simple);
      final grid = <(int, int), String>{};
      for (final word in placed) {
        word.cells.forEach((pos, letter) {
          if (grid.containsKey(pos)) {
            expect(grid[pos], letter,
                reason: 'Letter conflict at row=${pos.$1} col=${pos.$2}');
          }
          grid[pos] = letter;
        });
      }
    });

    test('all words have positive clue number', () {
      final placed = CrosswordSolver.solve(_simple);
      for (final w in placed) {
        expect(w.number, greaterThan(0));
      }
    });

    test('all clue numbers are unique', () {
      final placed = CrosswordSolver.solve(_simple);
      final nums = placed.map((w) => w.number).toSet();
      expect(nums.length, placed.length);
    });

    test('handles apostrophe in answer', () {
      final placed = CrosswordSolver.solve(_apostrophe);
      expect(placed.first.answer, 'TALIM');
    });

    test('places topic-1 clues without conflicts', () {
      final topic1 = [
        const CrosswordClue(orientation: 'Gorizontal', clue: 'c1', answer: 'RIVOJLANISH'),
        const CrosswordClue(orientation: 'Vertikal',   clue: 'c2', answer: 'INNOVATSIYA'),
        const CrosswordClue(orientation: 'Vertikal',   clue: 'c3', answer: 'TEXNOLOGIYA'),
        const CrosswordClue(orientation: 'Vertikal',   clue: 'c4', answer: 'IQTISODIYOT'),
        const CrosswordClue(orientation: 'Vertikal',   clue: 'c5', answer: 'IJODKORLIK'),
        const CrosswordClue(orientation: 'Gorizontal', clue: 'c6', answer: 'KONSEPSIYA'),
        const CrosswordClue(orientation: 'Gorizontal', clue: 'c7', answer: 'STRATEGIYA'),
        const CrosswordClue(orientation: 'Vertikal',   clue: 'c8', answer: 'HAMKORLIK'),
        const CrosswordClue(orientation: 'Gorizontal', clue: 'c9', answer: 'TAFAKKUR'),
        const CrosswordClue(orientation: 'Gorizontal', clue: 'c10', answer: 'AMALIYOT'),
        const CrosswordClue(orientation: 'Gorizontal', clue: 'c11', answer: 'QURILMA'),
        const CrosswordClue(orientation: 'Vertikal',   clue: 'c12', answer: 'JAMIYAT'),
        const CrosswordClue(orientation: 'Gorizontal', clue: 'c13', answer: "TA'LIM"),
      ];
      final placed = CrosswordSolver.solve(topic1);
      final grid = <(int, int), String>{};
      for (final word in placed) {
        word.cells.forEach((pos, letter) {
          if (grid.containsKey(pos)) {
            expect(grid[pos], letter,
                reason: 'Conflict at $pos');
          }
          grid[pos] = letter;
        });
      }
      expect(placed.length, topic1.length);
    });
  });
}
```

- [ ] **Step 3: Run tests — verify they fail on placement tests**

```
cd texnik_ijodkorlik
flutter test test/crossword_solver_test.dart
```

Expected: `PlacedWord` tests pass, `CrosswordSolver` placement tests fail (`placed.length == 0`).

---

## Task 2 — CrosswordSolver algorithm

**Files:**
- Modify: `lib/features/topic/stages/crossword_solver.dart`

- [ ] **Step 1: Replace the stub `solve()` with full algorithm**

Replace the entire file content with:

```dart
// lib/features/topic/stages/crossword_solver.dart
import 'dart:math';
import '../../../data/models/models.dart';

class PlacedWord {
  final int number;
  final CrosswordClue clue;
  final int row;
  final int col;
  final bool isHorizontal;

  const PlacedWord({
    required this.number,
    required this.clue,
    required this.row,
    required this.col,
    required this.isHorizontal,
  });

  String get answer =>
      clue.answer.toUpperCase().replaceAll("'", '').replaceAll('’', '');

  int get length => answer.length;

  Map<(int, int), String> get cells {
    final result = <(int, int), String>{};
    for (int i = 0; i < length; i++) {
      final r = isHorizontal ? row : row + i;
      final c = isHorizontal ? col + i : col;
      result[(r, c)] = answer[i];
    }
    return result;
  }
}

class CrosswordSolver {
  static List<PlacedWord> solve(List<CrosswordClue> clues) {
    if (clues.isEmpty) return [];

    // Sort longest first so anchor word is as long as possible.
    final sorted = clues.toList()
      ..sort((a, b) {
        final al = _norm(a.answer).length;
        final bl = _norm(b.answer).length;
        return bl.compareTo(al);
      });

    final placed = <PlacedWord>[];
    final grid = <(int, int), String>{};

    // Place first word at (0,0).
    _commit(
      PlacedWord(
        number: 0,
        clue: sorted[0],
        row: 0,
        col: 0,
        isHorizontal: _isH(sorted[0].orientation),
      ),
      placed,
      grid,
    );

    for (int i = 1; i < sorted.length; i++) {
      final clue = sorted[i];
      final answer = _norm(clue.answer);
      final wantH = _isH(clue.orientation);

      PlacedWord? best;
      int bestScore = -1;

      for (final pw in placed) {
        final pwAns = pw.answer;
        for (int pi = 0; pi < pwAns.length; pi++) {
          for (int ai = 0; ai < answer.length; ai++) {
            if (pwAns[pi] != answer[ai]) continue;

            int row, col;
            if (pw.isHorizontal && !wantH) {
              row = pw.row - ai;
              col = pw.col + pi;
            } else if (!pw.isHorizontal && wantH) {
              row = pw.row + pi;
              col = pw.col - ai;
            } else {
              continue; // same direction — can't intersect
            }

            final candidate = PlacedWord(
              number: 0,
              clue: clue,
              row: row,
              col: col,
              isHorizontal: wantH,
            );

            if (!_valid(candidate, grid, placed)) continue;
            final score = _score(candidate, grid);
            if (score > bestScore) {
              bestScore = score;
              best = candidate;
            }
          }
        }
      }

      if (best != null) {
        _commit(best, placed, grid);
      } else {
        // Fallback: place 2 rows below the lowest word.
        final maxRow = placed
            .map((w) => w.isHorizontal ? w.row : w.row + w.length - 1)
            .reduce(max);
        _commit(
          PlacedWord(
            number: 0,
            clue: clue,
            row: maxRow + 2,
            col: 0,
            isHorizontal: wantH,
          ),
          placed,
          grid,
        );
      }
    }

    return _number(placed);
  }

  // ── helpers ──────────────────────────────────────────────────────────────

  static String _norm(String s) =>
      s.toUpperCase().replaceAll("'", '').replaceAll('’', '');

  static bool _isH(String orientation) {
    final l = orientation.toLowerCase();
    return l.contains('gor') || l == 'horizontal' || l.contains('across');
  }

  static void _commit(
    PlacedWord w,
    List<PlacedWord> placed,
    Map<(int, int), String> grid,
  ) {
    placed.add(w);
    grid.addAll(w.cells);
  }

  static bool _valid(
    PlacedWord c,
    Map<(int, int), String> grid,
    List<PlacedWord> placed,
  ) {
    final cells = c.cells;

    for (final e in cells.entries) {
      final pos = e.key;
      final letter = e.value;

      if (grid.containsKey(pos)) {
        // Letter must match.
        if (grid[pos] != letter) return false;
        // Intersection must be with a perpendicular word.
        if (placed.any((w) => w.isHorizontal == c.isHorizontal && w.cells.containsKey(pos))) {
          return false;
        }
      }
    }

    // No cell immediately before / after the word.
    if (c.isHorizontal) {
      if (grid.containsKey((c.row, c.col - 1))) return false;
      if (grid.containsKey((c.row, c.col + c.length))) return false;
    } else {
      if (grid.containsKey((c.row - 1, c.col))) return false;
      if (grid.containsKey((c.row + c.length, c.col))) return false;
    }

    // Non-intersection cells must not touch a parallel neighbour.
    for (final pos in cells.keys) {
      if (grid.containsKey(pos)) continue; // intersection — allowed
      if (c.isHorizontal) {
        if (grid.containsKey((pos.$1 - 1, pos.$2))) return false;
        if (grid.containsKey((pos.$1 + 1, pos.$2))) return false;
      } else {
        if (grid.containsKey((pos.$1, pos.$2 - 1))) return false;
        if (grid.containsKey((pos.$1, pos.$2 + 1))) return false;
      }
    }

    // Must have at least one intersection.
    if (!cells.keys.any((k) => grid.containsKey(k))) return false;

    return true;
  }

  static int _score(PlacedWord c, Map<(int, int), String> grid) =>
      c.cells.keys.where((k) => grid.containsKey(k)).length;

  static List<PlacedWord> _number(List<PlacedWord> raw) {
    final minRow = raw.map((w) => w.row).reduce(min);
    final minCol = raw.map((w) => w.col).reduce(min);

    final norm = raw
        .map((w) => PlacedWord(
              number: 0,
              clue: w.clue,
              row: w.row - minRow,
              col: w.col - minCol,
              isHorizontal: w.isHorizontal,
            ))
        .toList();

    // Collect unique start positions sorted top→bottom, left→right.
    final starts = norm.map((w) => (w.row, w.col)).toSet().toList()
      ..sort((a, b) => a.$1 != b.$1 ? a.$1.compareTo(b.$1) : a.$2.compareTo(b.$2));

    final numMap = {for (int i = 0; i < starts.length; i++) starts[i]: i + 1};

    return norm
        .map((w) => PlacedWord(
              number: numMap[(w.row, w.col)]!,
              clue: w.clue,
              row: w.row,
              col: w.col,
              isHorizontal: w.isHorizontal,
            ))
        .toList();
  }
}
```

- [ ] **Step 2: Run tests — all should pass**

```
flutter test test/crossword_solver_test.dart
```

Expected: All tests PASS.

- [ ] **Step 3: Commit**

```
git add lib/features/topic/stages/crossword_solver.dart test/crossword_solver_test.dart
git commit -m "feat: add CrosswordSolver auto-layout algorithm"
```

---

## Task 3 — CrosswordStage skeleton (grid, no interaction)

**Files:**
- Modify: `lib/features/topic/stages/reinforce_stages.dart` — replace `CrosswordStage` class only (lines 10–77). Leave `PracticalStage`, `ResourceStage`, `_ResourceCard`, `_Empty` unchanged.

- [ ] **Step 1: Replace CrosswordStage class with grid-only skeleton**

Find the block from `/// ---------- KROSSVORD ----------` through the closing `}` of `_CrosswordStageState` and replace it with:

```dart
/// ---------- KROSSVORD ----------
class CrosswordStage extends StatefulWidget {
  final Topic topic;
  const CrosswordStage({super.key, required this.topic});

  @override
  State<CrosswordStage> createState() => _CrosswordStageState();
}

class _CrosswordStageState extends State<CrosswordStage>
    with SingleTickerProviderStateMixin {
  late final List<PlacedWord> _placed;
  late final Map<(int, int), List<int>> _cellWords; // cell → word indices
  late final int _rows;
  late final int _cols;

  final _solved = <int>{};
  int? _selectedIdx;
  final _inputCtrl = TextEditingController();
  int _tabIdx = 0; // 0 = horizontal, 1 = vertical

  late final AnimationController _shakeCtrl = AnimationController(
    vsync: this,
    duration: const Duration(milliseconds: 380),
  );
  late final Animation<double> _shakeAnim = TweenSequence([
    TweenSequenceItem(tween: Tween(begin: 0.0, end: -7.0), weight: 1),
    TweenSequenceItem(tween: Tween(begin: -7.0, end: 7.0), weight: 2),
    TweenSequenceItem(tween: Tween(begin: 7.0, end: -7.0), weight: 2),
    TweenSequenceItem(tween: Tween(begin: -7.0, end: 7.0), weight: 2),
    TweenSequenceItem(tween: Tween(begin: 7.0, end: 0.0), weight: 1),
  ]).animate(CurvedAnimation(parent: _shakeCtrl, curve: Curves.easeInOut));

  @override
  void initState() {
    super.initState();
    _placed = CrosswordSolver.solve(widget.topic.crossword);
    _buildCellMap();
    _shakeCtrl.addStatusListener((s) {
      if (s == AnimationStatus.completed) _shakeCtrl.reset();
    });
  }

  void _buildCellMap() {
    _cellWords = {};
    int maxRow = 0, maxCol = 0;
    for (int i = 0; i < _placed.length; i++) {
      for (final cell in _placed[i].cells.keys) {
        _cellWords.putIfAbsent(cell, () => []).add(i);
        if (cell.$1 > maxRow) maxRow = cell.$1;
        if (cell.$2 > maxCol) maxCol = cell.$2;
      }
    }
    _rows = maxRow + 1;
    _cols = maxCol + 1;
  }

  @override
  void dispose() {
    _inputCtrl.dispose();
    _shakeCtrl.dispose();
    super.dispose();
  }

  void _selectWord(int idx) => setState(() {
        _selectedIdx = idx;
        _inputCtrl.clear();
      });

  void _onCellTap(int row, int col) {
    final words = _cellWords[(row, col)];
    if (words == null || words.isEmpty) return;
    if (words.length == 1) {
      _selectWord(words[0]);
    } else {
      final cur = words.indexOf(_selectedIdx ?? -1);
      _selectWord(words[(cur + 1) % words.length]);
    }
  }

  void _checkAnswer() {
    final idx = _selectedIdx;
    if (idx == null) return;
    final typed = _inputCtrl.text.toUpperCase().replaceAll("'", '').replaceAll('’', '');
    if (typed == _placed[idx].answer) {
      HapticFeedback.heavyImpact();
      setState(() {
        _solved.add(idx);
        _selectedIdx = null;
        _inputCtrl.clear();
      });
    } else {
      HapticFeedback.vibrate();
      _shakeCtrl.forward();
      setState(() => _inputCtrl.clear());
    }
  }

  @override
  Widget build(BuildContext context) {
    if (_placed.isEmpty) {
      return const _Empty(text: 'Bu mavzu uchun krossvord mavjud emas.');
    }
    final allSolved = _solved.length == _placed.length;

    return ListView(
      padding: const EdgeInsets.all(18),
      children: [
        const StageTag(text: 'Krossvord', color: AppColors.stageReinforce),
        const SizedBox(height: 14),
        Text('Krossvord', style: Theme.of(context).textTheme.headlineSmall),
        const SizedBox(height: 4),
        Text(
          'Katakchaga yoki savolga bosib javob kiriting.',
          style: Theme.of(context).textTheme.bodySmall,
        ),
        const SizedBox(height: 16),
        if (allSolved) _CompletionBanner(count: _placed.length),
        _GridWidget(
          placed: _placed,
          cellWords: _cellWords,
          rows: _rows,
          cols: _cols,
          selectedIdx: _selectedIdx,
          solved: _solved,
          onCellTap: _onCellTap,
        ),
        const SizedBox(height: 12),
        if (_selectedIdx != null && !_solved.contains(_selectedIdx))
          _InputArea(
            word: _placed[_selectedIdx!],
            ctrl: _inputCtrl,
            shakeAnim: _shakeAnim,
            onCheck: _checkAnswer,
          ),
        const SizedBox(height: 12),
        _CluesSection(
          placed: _placed,
          solved: _solved,
          selectedIdx: _selectedIdx,
          tabIdx: _tabIdx,
          onTabChange: (i) => setState(() => _tabIdx = i),
          onTap: _selectWord,
        ),
      ],
    );
  }
}
```

Also add the import at the top of the file (after existing imports):

```dart
import 'crossword_solver.dart';
```

- [ ] **Step 2: Add _GridWidget class after `_CrosswordStageState`'s closing `}`**

```dart
class _GridWidget extends StatelessWidget {
  final List<PlacedWord> placed;
  final Map<(int, int), List<int>> cellWords;
  final int rows;
  final int cols;
  final int? selectedIdx;
  final Set<int> solved;
  final void Function(int, int) onCellTap;

  const _GridWidget({
    required this.placed,
    required this.cellWords,
    required this.rows,
    required this.cols,
    required this.selectedIdx,
    required this.solved,
    required this.onCellTap,
  });

  @override
  Widget build(BuildContext context) {
    final selectedCells = selectedIdx != null
        ? placed[selectedIdx!].cells.keys.toSet()
        : const <(int, int)>{};

    // Cells that belong to the selected word (for full-word highlight).
    final selectedWordCells = selectedIdx != null
        ? placed[selectedIdx!].cells.keys.toSet()
        : const <(int, int)>{};

    // Map (row,col) → clue number for cells that start a word.
    final startNums = <(int, int), int>{};
    for (final w in placed) {
      startNums.putIfAbsent((w.row, w.col), () => w.number);
    }

    const cz = 28.0; // cell size
    const gp = 2.0;  // gap

    return Container(
      decoration: BoxDecoration(
        color: context.surfaceColor,
        borderRadius: BorderRadius.circular(AppRadius.md),
        boxShadow: AppShadow.soft(context.isDark),
      ),
      padding: const EdgeInsets.all(12),
      child: SingleChildScrollView(
        scrollDirection: Axis.horizontal,
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: List.generate(rows, (r) {
            return Row(
              children: List.generate(cols, (c) {
                final wordIdxs = cellWords[(r, c)];
                final isBlack = wordIdxs == null || wordIdxs.isEmpty;

                if (isBlack) {
                  return SizedBox(width: cz + gp, height: cz + gp);
                }

                final isSolved = wordIdxs!.any((i) => solved.contains(i));
                final isHighlighted = selectedWordCells.contains((r, c));
                final num = startNums[(r, c)];

                String? displayLetter;
                if (isSolved) {
                  final si = wordIdxs.firstWhere((i) => solved.contains(i));
                  displayLetter = placed[si].cells[(r, c)];
                }

                Color bg;
                Color borderColor;
                double borderWidth;
                if (isSolved) {
                  bg = AppColors.ok.withValues(alpha: 0.12);
                  borderColor = AppColors.ok;
                  borderWidth = 1.5;
                } else if (isHighlighted) {
                  bg = AppColors.primary.withValues(alpha: 0.10);
                  borderColor = AppColors.primary;
                  borderWidth = 1.5;
                } else {
                  bg = context.surfaceColor;
                  borderColor = context.lineColor;
                  borderWidth = 1.0;
                }

                return GestureDetector(
                  onTap: () => onCellTap(r, c),
                  child: Container(
                    width: cz + gp,
                    height: cz + gp,
                    padding: const EdgeInsets.all(gp / 2),
                    child: Container(
                      decoration: BoxDecoration(
                        color: bg,
                        border: Border.all(color: borderColor, width: borderWidth),
                        borderRadius: BorderRadius.circular(3),
                      ),
                      child: Stack(
                        clipBehavior: Clip.none,
                        children: [
                          if (num != null)
                            Positioned(
                              top: 1, left: 2,
                              child: Text(
                                '$num',
                                style: TextStyle(
                                  fontSize: 6.5,
                                  fontWeight: FontWeight.w800,
                                  color: isSolved ? AppColors.ok : AppColors.primary,
                                  height: 1,
                                ),
                              ),
                            ),
                          if (displayLetter != null)
                            Center(
                              child: Text(
                                displayLetter,
                                style: TextStyle(
                                  fontSize: 11,
                                  fontWeight: FontWeight.w800,
                                  color: AppColors.ok,
                                ),
                              ),
                            ),
                        ],
                      ),
                    ),
                  ),
                );
              }),
            );
          }),
        ),
      ),
    );
  }
}
```

- [ ] **Step 3: Add _CompletionBanner class**

```dart
class _CompletionBanner extends StatelessWidget {
  final int count;
  const _CompletionBanner({required this.count});

  @override
  Widget build(BuildContext context) {
    return Container(
      margin: const EdgeInsets.only(bottom: 14),
      padding: const EdgeInsets.symmetric(horizontal: 18, vertical: 14),
      decoration: BoxDecoration(
        color: AppColors.ok.withValues(alpha: 0.10),
        border: Border.all(color: AppColors.ok.withValues(alpha: 0.35)),
        borderRadius: BorderRadius.circular(AppRadius.md),
      ),
      child: Row(
        children: [
          const Icon(Icons.check_circle_rounded, color: AppColors.ok, size: 22),
          const SizedBox(width: 10),
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                const Text(
                  'Krossvord yechildi!',
                  style: TextStyle(
                    color: AppColors.ok,
                    fontWeight: FontWeight.w800,
                    fontSize: 14,
                  ),
                ),
                Text(
                  'Barcha $count ta so\'z to\'g\'ri topildi.',
                  style: TextStyle(
                    color: AppColors.ok.withValues(alpha: 0.8),
                    fontSize: 12,
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

- [ ] **Step 4: Add placeholder _InputArea and _CluesSection stubs (so file compiles)**

```dart
class _InputArea extends StatelessWidget {
  final PlacedWord word;
  final TextEditingController ctrl;
  final Animation<double> shakeAnim;
  final VoidCallback onCheck;
  const _InputArea({
    required this.word,
    required this.ctrl,
    required this.shakeAnim,
    required this.onCheck,
  });
  @override
  Widget build(BuildContext context) => const SizedBox.shrink();
}

class _CluesSection extends StatelessWidget {
  final List<PlacedWord> placed;
  final Set<int> solved;
  final int? selectedIdx;
  final int tabIdx;
  final void Function(int) onTabChange;
  final void Function(int) onTap;
  const _CluesSection({
    required this.placed, required this.solved,
    required this.selectedIdx, required this.tabIdx,
    required this.onTabChange, required this.onTap,
  });
  @override
  Widget build(BuildContext context) => const SizedBox.shrink();
}
```

- [ ] **Step 5: Run analyze — zero errors**

```
flutter analyze lib/features/topic/stages/reinforce_stages.dart lib/features/topic/stages/crossword_solver.dart
```

Expected: `No issues found!`

---

## Task 4 — Input area (answer entry + validation)

**Files:**
- Modify: `lib/features/topic/stages/reinforce_stages.dart` — replace `_InputArea` stub

- [ ] **Step 1: Replace `_InputArea` stub with full implementation**

```dart
class _InputArea extends StatelessWidget {
  final PlacedWord word;
  final TextEditingController ctrl;
  final Animation<double> shakeAnim;
  final VoidCallback onCheck;

  const _InputArea({
    required this.word,
    required this.ctrl,
    required this.shakeAnim,
    required this.onCheck,
  });

  @override
  Widget build(BuildContext context) {
    final dir = word.isHorizontal ? '→ Gorizontal' : '↓ Vertikal';
    return AppCard(
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text.rich(TextSpan(children: [
            TextSpan(
              text: '${word.number}  $dir  ',
              style: const TextStyle(
                color: AppColors.primary,
                fontWeight: FontWeight.w800,
                fontSize: 12,
              ),
            ),
            TextSpan(
              text: '(${word.length} harf)',
              style: TextStyle(color: context.mutedColor, fontSize: 12),
            ),
          ])),
          const SizedBox(height: 4),
          Text(word.clue.clue,
              style: Theme.of(context).textTheme.bodyMedium),
          const SizedBox(height: 10),
          AnimatedBuilder(
            animation: shakeAnim,
            builder: (context, child) =>
                Transform.translate(offset: Offset(shakeAnim.value, 0), child: child),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                // Letter boxes
                SingleChildScrollView(
                  scrollDirection: Axis.horizontal,
                  child: ValueListenableBuilder(
                    valueListenable: ctrl,
                    builder: (_, value, __) {
                      final typed = value.text.characters.toList();
                      return Row(
                        children: List.generate(word.length, (i) {
                          final has = i < typed.length;
                          return Container(
                            margin: const EdgeInsets.only(right: 4),
                            width: 28,
                            height: 32,
                            decoration: BoxDecoration(
                              color: has
                                  ? AppColors.primary.withValues(alpha: 0.08)
                                  : context.surfaceColor,
                              border: Border.all(
                                color: has ? AppColors.primary : context.lineColor,
                                width: has ? 1.5 : 1.0,
                              ),
                              borderRadius: BorderRadius.circular(5),
                            ),
                            alignment: Alignment.center,
                            child: Text(
                              has ? typed[i].toUpperCase() : '_',
                              style: TextStyle(
                                fontSize: 13,
                                fontWeight: FontWeight.w800,
                                color: has ? AppColors.primary : context.lineColor,
                              ),
                            ),
                          );
                        }),
                      );
                    },
                  ),
                ),
                const SizedBox(height: 10),
                TextField(
                  controller: ctrl,
                  maxLength: word.length,
                  textCapitalization: TextCapitalization.characters,
                  autofocus: false,
                  decoration: InputDecoration(
                    hintText: 'Javobni kiriting...',
                    counterText: '',
                    border: OutlineInputBorder(
                      borderRadius: BorderRadius.circular(AppRadius.sm),
                      borderSide: BorderSide(color: context.lineColor),
                    ),
                    contentPadding: const EdgeInsets.symmetric(
                        horizontal: 12, vertical: 10),
                  ),
                ),
                const SizedBox(height: 8),
                SizedBox(
                  width: double.infinity,
                  child: ElevatedButton(
                    onPressed: onCheck,
                    style: ElevatedButton.styleFrom(
                      backgroundColor: AppColors.primary,
                      foregroundColor: Colors.white,
                      padding: const EdgeInsets.symmetric(vertical: 12),
                      shape: RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(AppRadius.sm),
                      ),
                      elevation: 0,
                    ),
                    child: const Text(
                      'Tekshirish',
                      style: TextStyle(
                          fontWeight: FontWeight.w700, fontSize: 14),
                    ),
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

- [ ] **Step 2: Run analyze**

```
flutter analyze lib/features/topic/stages/reinforce_stages.dart
```

Expected: `No issues found!`

---

## Task 5 — Clues list (tabs + clue items)

**Files:**
- Modify: `lib/features/topic/stages/reinforce_stages.dart` — replace `_CluesSection` stub

- [ ] **Step 1: Replace `_CluesSection` stub**

```dart
class _CluesSection extends StatelessWidget {
  final List<PlacedWord> placed;
  final Set<int> solved;
  final int? selectedIdx;
  final int tabIdx;
  final void Function(int) onTabChange;
  final void Function(int) onTap;

  const _CluesSection({
    required this.placed,
    required this.solved,
    required this.selectedIdx,
    required this.tabIdx,
    required this.onTabChange,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    final hWords = placed.asMap().entries.where((e) => e.value.isHorizontal).toList()
      ..sort((a, b) => a.value.number.compareTo(b.value.number));
    final vWords = placed.asMap().entries.where((e) => !e.value.isHorizontal).toList()
      ..sort((a, b) => a.value.number.compareTo(b.value.number));
    final current = tabIdx == 0 ? hWords : vWords;

    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        // Tab row
        Row(children: [
          _TabChip(
            label: '→ Gorizontal (${hWords.length})',
            active: tabIdx == 0,
            onTap: () => onTabChange(0),
          ),
          const SizedBox(width: 8),
          _TabChip(
            label: '↓ Vertikal (${vWords.length})',
            active: tabIdx == 1,
            onTap: () => onTabChange(1),
          ),
        ]),
        const SizedBox(height: 8),
        ...current.map((entry) {
          final i = entry.key;
          final w = entry.value;
          final isDone = solved.contains(i);
          final isSel = selectedIdx == i;

          return Padding(
            padding: const EdgeInsets.only(bottom: 6),
            child: AppCard(
              onTap: isDone ? null : () => onTap(i),
              child: Opacity(
                opacity: isDone ? 0.5 : 1.0,
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text.rich(TextSpan(children: [
                      TextSpan(
                        text: '${w.number}. ',
                        style: TextStyle(
                          color: isSel ? AppColors.primary : context.mutedColor,
                          fontWeight: FontWeight.w800,
                          fontSize: 13,
                        ),
                      ),
                      TextSpan(
                        text: '(${w.length} harf)  ',
                        style: TextStyle(
                          color: context.mutedColor,
                          fontSize: 11,
                        ),
                      ),
                      TextSpan(
                        text: w.clue.clue,
                        style: Theme.of(context).textTheme.bodyMedium,
                      ),
                    ])),
                    if (isDone) ...[
                      const SizedBox(height: 4),
                      Text(
                        '→ ${w.answer}',
                        style: const TextStyle(
                          color: AppColors.ok,
                          fontWeight: FontWeight.w800,
                          fontSize: 13,
                          letterSpacing: 2,
                        ),
                      ),
                    ],
                  ],
                ),
              ),
            ),
          );
        }),
      ],
    );
  }
}

class _TabChip extends StatelessWidget {
  final String label;
  final bool active;
  final VoidCallback onTap;
  const _TabChip({required this.label, required this.active, required this.onTap});

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      child: AnimatedContainer(
        duration: const Duration(milliseconds: 180),
        padding: const EdgeInsets.symmetric(horizontal: 14, vertical: 7),
        decoration: BoxDecoration(
          color: active ? AppColors.primary : context.surfaceColor,
          borderRadius: BorderRadius.circular(AppRadius.pill),
          border: Border.all(
            color: active ? AppColors.primary : context.lineColor,
          ),
        ),
        child: Text(
          label,
          style: TextStyle(
            color: active ? Colors.white : context.mutedColor,
            fontWeight: FontWeight.w700,
            fontSize: 12,
          ),
        ),
      ),
    );
  }
}
```

- [ ] **Step 2: Run full analyze**

```
flutter analyze lib/features/topic/stages/reinforce_stages.dart lib/features/topic/stages/crossword_solver.dart
```

Expected: `No issues found!`

- [ ] **Step 3: Run all tests**

```
flutter test
```

Expected: All tests pass.

- [ ] **Step 4: Commit**

```
git add lib/features/topic/stages/reinforce_stages.dart lib/features/topic/stages/crossword_solver.dart test/crossword_solver_test.dart
git commit -m "feat: visual crossword stage with auto-layout, input, and clue list"
```

---

## Task 6 — Smoke test in browser

- [ ] **Step 1: Start flutter run if not already running**

```
flutter run -d chrome
```

- [ ] **Step 2: Navigate to Krossvord tab of Topic 1**

Open the topic, tap the "Krossvord" tab. Verify:
- Grid renders with black/white cells and clue numbers
- Tapping a cell highlights the word (blue)
- Input area appears with letter boxes
- Typing a wrong answer → letter boxes shake, input clears
- Typing the correct answer → cells turn green, clue gets ✓
- Completing all words → green completion banner appears
- "→ Gorizontal" / "↓ Vertikal" tabs filter the clue list

- [ ] **Step 3: Verify flutter analyze is clean**

```
flutter analyze
```

Expected: `No issues found!` (chewie overflow warning is from an external package, not our code).
