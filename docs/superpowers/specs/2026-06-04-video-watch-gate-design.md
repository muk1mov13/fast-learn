# Video Watch Gate — Design Spec

**Date:** 2026-06-04  
**File:** `lib/features/topic/stages/video_stage.dart`

## Problem

The "Videoni yakunlash (+10 ball)" button completes the video stage unconditionally.
A learner can press it without opening the video and receive credit.

## Goal

Block stage completion until the learner has watched at least 90% of the video.
Show real-time progress so they know how much is left.

## Scope

Single file change: `video_stage.dart`. No model, provider, or routing changes.

---

## Design

### New state field

```dart
double _watchPercent = 0.0;
```

Added to `_VideoStageState`. Starts at 0.0 and stays there if:
- `assetPath` is empty (no video exists for this topic), or
- The video fails to load (e.g., 404 on web).

In both cases the button remains disabled — the stage cannot be completed
without a video that can actually be watched.

### `_onProgress()` changes

Two additions to the existing listener (auto-complete logic is unchanged):

1. Compute `newPercent = pos / dur` (only when `dur > 0`).
2. If `newPercent - _watchPercent >= 0.05`, call `setState(() => _watchPercent = newPercent)`.
   The 5 percentage-point threshold prevents excessive rebuilds on every player frame.

The existing auto-complete block (`if (newPercent >= 0.9)`) is unchanged and fires first
when the threshold is crossed, so `_completed` is set and the button is replaced by the
"completed" card before the next frame.

### Button behavior

| Condition | Rendered widget |
|---|---|
| `_completed == true` | Existing green "Bu bosqich yakunlangan" card (unchanged) |
| `_watchPercent >= 0.9` | Active `GradientButton` (existing appearance, unchanged) |
| `_watchPercent < 0.9` | Disabled `GradientButton` (opacity 0.4, `onPressed: null`) + progress text below |

**Progress text** (shown only when disabled):

```
Video X% ko'rildi
```

Styled with `context.mutedColor`, `fontSize: 12`, centered below the button.
The integer percent is `(_watchPercent * 100).round()`.

When `assetPath` is empty (placeholder player shown), no progress text is rendered —
the button is disabled and no misleading progress indicator appears.

---

## What does NOT change

- `_onProgress` auto-complete at 90% — identical logic, identical snackbar.
- `completeStage()` call inside the button's `onPressed` — same call, just now gated.
- `TopicProgress`, `ProgressNotifier`, providers — no changes.
- All other stages — not touched.

---

## Edge cases

| Case | Behavior |
|---|---|
| `assetPath` empty | `_watchPercent` stays 0.0 → button always disabled |
| Video fails to load (404) | `_vc` never initializes → `_watchPercent` stays 0.0 → button disabled |
| Topic previously completed (loaded from SharedPrefs) | `_completed = true` on `initState` → "completed" card shown, button never rendered |
| User scrubs past 90% via seek bar | `_onProgress` fires, auto-complete triggers, `_completed = true` |
