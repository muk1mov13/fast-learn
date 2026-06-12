# Video Watch Gate Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Block the "Videoni yakunlash" button until 90% of the video is watched, showing a progress label while blocked.

**Architecture:** Add `_watchPercent` (double) to `_VideoStageState`; update it in the existing `_onProgress` listener (throttled to every 5%); gate the button's `onPressed` on `_watchPercent >= 0.9`; show a progress label below the button when gated. No model, provider, or routing changes.

**Tech Stack:** Flutter, Riverpod (StateNotifierProvider), video_player position listener, shared_preferences (mock in tests)

---

### Task 1: Write failing widget tests

**Files:**
- Create: `test/video_stage_test.dart`

- [ ] Create `test/video_stage_test.dart` with the following content:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:texnik_ijodkorlik/data/models/models.dart';
import 'package:texnik_ijodkorlik/features/topic/stages/video_stage.dart';

Topic _emptyVideoTopic() => const Topic(
      id: 1,
      order: 1,
      title: 'Test',
      baseUnlocked: true,
      video: VideoItem(title: '', duration: '', assetPath: ''),
      lesson: Lesson(title: '', bodyMarkdown: '', slideTitles: []),
      glossary: [],
      crossword: [],
      questions: [],
      practical: PracticalTask(task: '', requirement: ''),
      test: [],
    );

void main() {
  setUp(() => SharedPreferences.setMockInitialValues({}));

  group('VideoStage watch gate', () {
    testWidgets('tapping button without watching does not complete stage',
        (tester) async {
      await tester.pumpWidget(
        ProviderScope(
          child: MaterialApp(
            home: Scaffold(body: VideoStage(topic: _emptyVideoTopic())),
          ),
        ),
      );
      await tester.pump();

      // Button is present
      expect(find.text('Videoni yakunlash (+10 ball)'), findsOneWidget);

      // Tap it — should do nothing because 0% watched
      await tester.tap(find.text('Videoni yakunlash (+10 ball)'));
      await tester.pump();

      // Completed card must NOT appear
      expect(find.text('Bu bosqich yakunlangan'), findsNothing);
    });

    testWidgets('no progress text when assetPath is empty', (tester) async {
      await tester.pumpWidget(
        ProviderScope(
          child: MaterialApp(
            home: Scaffold(body: VideoStage(topic: _emptyVideoTopic())),
          ),
        ),
      );
      await tester.pump();

      // Per spec: no progress label when there is no video file
      expect(find.textContaining("% ko'rildi"), findsNothing);
    });
  });
}
```

- [ ] Run the tests and confirm they **fail**:

```
flutter test test/video_stage_test.dart -v
```

Expected output: first test FAILS because the current button has no guard — tapping it calls `completeStage` and shows "Bu bosqich yakunlangan". Second test may pass or fail depending on current UI.

---

### Task 2: Add `_watchPercent` state field

**Files:**
- Modify: `lib/features/topic/stages/video_stage.dart` (around line 24)

- [ ] In `_VideoStageState`, add `_watchPercent` immediately after `_completed`:

```dart
// Before:
  bool _initialized = false;
  bool _completed = false;

// After:
  bool _initialized = false;
  bool _completed = false;
  double _watchPercent = 0.0;
```

---

### Task 3: Update `_onProgress` to track watch percentage

**Files:**
- Modify: `lib/features/topic/stages/video_stage.dart` (lines 55–75)

- [ ] Replace the entire `_onProgress` method with:

```dart
  void _onProgress() {
    if (_completed) return;
    final vc = _vc;
    if (vc == null || !vc.value.isInitialized) return;
    final dur = vc.value.duration.inMilliseconds;
    final pos = vc.value.position.inMilliseconds;
    if (dur <= 0) return;

    final newPercent = pos / dur;

    if (newPercent >= 0.9) {
      _completed = true;
      ref
          .read(progressProvider.notifier)
          .completeStage(widget.topic.id, isVideo: true);
      if (mounted) {
        ScaffoldMessenger.of(context)
          ..hideCurrentSnackBar()
          ..showSnackBar(const SnackBar(
            content: Text('🎬 Video yakunlandi! +10 ball'),
            duration: Duration(milliseconds: 1600),
          ));
      }
      return;
    }

    if (newPercent - _watchPercent >= 0.05) {
      setState(() => _watchPercent = newPercent);
    }
  }
```

---

### Task 4: Gate button and add progress label in `build()`

**Files:**
- Modify: `lib/features/topic/stages/video_stage.dart` (lines 141–153)

- [ ] Replace the existing `else` branch (the `GradientButton`) with:

```dart
        else ...[
          GradientButton(
            label: 'Videoni yakunlash (+10 ball)',
            gradient: const LinearGradient(
                colors: [AppColors.stageMotivation, Color(0xFFFF9234)]),
            onPressed: _watchPercent >= 0.9
                ? () {
                    HapticFeedback.mediumImpact();
                    _completed = true;
                    ref
                        .read(progressProvider.notifier)
                        .completeStage(widget.topic.id, isVideo: true);
                  }
                : null,
          ),
          if (widget.topic.video.assetPath.isNotEmpty)
            Padding(
              padding: const EdgeInsets.only(top: 8),
              child: Text(
                "Video ${(_watchPercent * 100).round()}% ko'rildi",
                textAlign: TextAlign.center,
                style: TextStyle(fontSize: 12, color: context.mutedColor),
              ),
            ),
        ],
```

Note: `GradientButton` already renders with `opacity: 0.5` and ignores taps when `onPressed == null` — no extra `Opacity` wrapper needed.

---

### Task 5: Run tests and verify

- [ ] Run the watch gate tests:

```
flutter test test/video_stage_test.dart -v
```

Expected: **PASS** — both tests pass.

- [ ] Run the full test suite to check for regressions:

```
flutter test -v
```

Expected: All tests pass (the pre-existing `widget_test.dart` counter test is unrelated and should also pass).

---

### Task 6: Commit

- [ ] Stage and commit:

```
git add lib/features/topic/stages/video_stage.dart test/video_stage_test.dart
git commit -m "feat: gate video completion button behind 90% watch threshold"
```
