# Video Integration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 8 ta MP4 faylni `VideoStage` da real ijro qilish — `video_player` + `chewie` paketlari orqali, 90% ko'rilganda avtomatik yakunlash va fullscreen qo'llab-quvvatlash bilan.

**Architecture:** JSON-driven — har bir `topic_N.json` ga `assetPath` maydoni qo'shiladi. `VideoItem` modeli yangi maydonni o'qiydi. `VideoStage` `ConsumerStatefulWidget` ga aylanadi va `VideoPlayerController.asset` + `ChewieController` ishlatadi; listener 90% da `completeStage` chaqiradi; qo'lda "Yakunlash" tugmasi ham saqlanadi.

**Tech Stack:** Flutter 3.x, `video_player ^2.9.2`, `chewie ^1.8.5`, `flutter_riverpod ^2.5.1`

---

### Task 1: Paketlar va video assets qo'shish

**Files:**
- Modify: `texnik_ijodkorlik/pubspec.yaml`

- [ ] **Step 1: video_player va chewie ni pubspec.yaml ga qo'shish**

`texnik_ijodkorlik/pubspec.yaml` faylini oching. `dependencies:` bo'limiga qo'shing:

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.5.1
  go_router: ^14.2.0
  google_fonts: ^6.2.1
  shared_preferences: ^2.3.2
  flutter_animate: ^4.5.0
  video_player: ^2.9.2
  chewie: ^1.8.5
```

`flutter:` bo'limiga `assets/videos/` qo'shing:

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/content/
    - assets/videos/
```

- [ ] **Step 2: Paketlarni o'rnatish**

```bash
cd texnik_ijodkorlik
flutter pub get
```

Kutilgan natija: `Got dependencies!` (xatosiz)

- [ ] **Step 3: Commit**

```bash
git add texnik_ijodkorlik/pubspec.yaml texnik_ijodkorlik/pubspec.lock
git commit -m "chore: add video_player and chewie, declare assets/videos/"
```

---

### Task 2: 8 ta topic JSON ga assetPath qo'shish

**Files:**
- Modify: `texnik_ijodkorlik/assets/content/topic_1.json` — `topic_8.json` gacha

Har bir faylda `"video": { ... }` obyektini toping va `"assetPath"` maydonini qo'shing.

- [ ] **Step 1: topic_1.json**

`"video"` obyektini toping va quyidagicha o'zgartiring:

```json
"video": {
  "title": "Mavzuga kirish videosi",
  "duration": "",
  "assetPath": "assets/videos/1-2 Avtomabil.mp4"
},
```

- [ ] **Step 2: topic_2.json**

```json
"video": {
  "title": "Mavzuga kirish videosi",
  "duration": "",
  "assetPath": "assets/videos/1-2 Avtomabil maketi kartondan -2.mp4"
},
```

- [ ] **Step 3: topic_3.json**

```json
"video": {
  "title": "Mavzuga kirish videosi",
  "duration": "",
  "assetPath": "assets/videos/2-3 Samalyot yasash.mp4"
},
```

- [ ] **Step 4: topic_4.json**

```json
"video": {
  "title": "Mavzuga kirish videosi",
  "duration": "",
  "assetPath": "assets/videos/3-4 Samalyot.mp4"
},
```

- [ ] **Step 5: topic_5.json**

```json
"video": {
  "title": "Mavzuga kirish videosi",
  "duration": "",
  "assetPath": "assets/videos/5-6 Kema yasash.mp4"
},
```

- [ ] **Step 6: topic_6.json**

```json
"video": {
  "title": "Mavzuga kirish videosi",
  "duration": "",
  "assetPath": "assets/videos/5-6 Kema.mp4"
},
```

- [ ] **Step 7: topic_7.json**

```json
"video": {
  "title": "Mavzuga kirish videosi",
  "duration": "",
  "assetPath": "assets/videos/uy yasash.mp4"
},
```

- [ ] **Step 8: topic_8.json**

```json
"video": {
  "title": "Mavzuga kirish videosi",
  "duration": "",
  "assetPath": "assets/videos/uy yasash maketi.mp4"
},
```

- [ ] **Step 9: Commit**

```bash
git add texnik_ijodkorlik/assets/content/
git commit -m "content: add assetPath to all 8 topic video objects"
```

---

### Task 3: VideoItem modelini yangilash

**Files:**
- Modify: `texnik_ijodkorlik/lib/data/models/models.dart` — `VideoItem` klassi
- Create: `texnik_ijodkorlik/test/models_test.dart`

- [ ] **Step 1: Muvaffaqiyatsiz test yozish**

`texnik_ijodkorlik/test/models_test.dart` faylini yarating:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:texnik_ijodkorlik/data/models/models.dart';

void main() {
  group('VideoItem.fromJson', () {
    test('assetPath ni to\'g\'ri o\'qiydi', () {
      final item = VideoItem.fromJson({
        'title': 'Test video',
        'duration': '5:00',
        'assetPath': 'assets/videos/test.mp4',
      });
      expect(item.assetPath, 'assets/videos/test.mp4');
    });

    test('assetPath yo\'q bo\'lsa bo\'sh string qaytaradi', () {
      final item = VideoItem.fromJson({'title': 'Test', 'duration': ''});
      expect(item.assetPath, '');
    });
  });
}
```

- [ ] **Step 2: Testni ishlatib muvaffaqiyatsizligini tekshirish**

```bash
cd texnik_ijodkorlik
flutter test test/models_test.dart -v
```

Kutilgan natija: FAIL — `VideoItem` da `assetPath` maydoni hali yo'q.

- [ ] **Step 3: VideoItem klassi ni yangilash**

`lib/data/models/models.dart` da `VideoItem` klassini almashtiring:

```dart
class VideoItem {
  final String title;
  final String duration;
  final String assetPath;
  const VideoItem({
    required this.title,
    required this.duration,
    required this.assetPath,
  });

  factory VideoItem.fromJson(Map<String, dynamic> j) => VideoItem(
        title: (j['title'] ?? 'Mavzuga kirish videosi') as String,
        duration: (j['duration'] ?? '') as String,
        assetPath: (j['assetPath'] ?? '') as String,
      );
}
```

- [ ] **Step 4: Testni ishlatib o'tishini tekshirish**

```bash
flutter test test/models_test.dart -v
```

Kutilgan natija: PASS — ikkala test yashil.

- [ ] **Step 5: Statik tahlil**

```bash
flutter analyze
```

Kutilgan natija: `No issues found!`

- [ ] **Step 6: Commit**

```bash
git add texnik_ijodkorlik/lib/data/models/models.dart texnik_ijodkorlik/test/models_test.dart
git commit -m "feat: add assetPath field to VideoItem model"
```

---

### Task 4: VideoStage ni Chewie player bilan qayta yozish

**Files:**
- Modify: `texnik_ijodkorlik/lib/features/topic/stages/video_stage.dart`

- [ ] **Step 1: video_stage.dart ni to'liq almashtirish**

`lib/features/topic/stages/video_stage.dart` faylining barcha tarkibini quyidagi kod bilan almashtiring:

```dart
import 'package:chewie/chewie.dart';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:video_player/video_player.dart';

import '../../../app/theme/app_colors.dart';
import '../../../app/theme/app_theme.dart';
import '../../../data/models/models.dart';
import '../../../state/providers.dart';
import '../../../widgets/common.dart';

class VideoStage extends ConsumerStatefulWidget {
  final Topic topic;
  const VideoStage({super.key, required this.topic});

  @override
  ConsumerState<VideoStage> createState() => _VideoStageState();
}

class _VideoStageState extends ConsumerState<VideoStage> {
  VideoPlayerController? _vc;
  ChewieController? _chewieController;
  bool _initialized = false;
  bool _completed = false;

  @override
  void initState() {
    super.initState();
    _completed =
        ref.read(progressProvider).progressFor(widget.topic.id).video;
    final path = widget.topic.video.assetPath;
    if (path.isNotEmpty) _initVideo(path);
  }

  Future<void> _initVideo(String assetPath) async {
    final vc = VideoPlayerController.asset(assetPath);
    _vc = vc;
    await vc.initialize();
    if (!mounted) return;
    _chewieController = ChewieController(
      videoPlayerController: vc,
      autoPlay: false,
      looping: false,
      allowFullScreen: true,
      aspectRatio: 16 / 9,
    );
    vc.addListener(_onProgress);
    setState(() => _initialized = true);
  }

  void _onProgress() {
    if (_completed) return;
    final vc = _vc;
    if (vc == null || !vc.value.isInitialized) return;
    final dur = vc.value.duration.inMilliseconds;
    final pos = vc.value.position.inMilliseconds;
    if (dur > 0 && pos / dur >= 0.9) {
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
    }
  }

  @override
  void dispose() {
    _vc?.removeListener(_onProgress);
    _chewieController?.dispose();
    _vc?.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final tp = ref.watch(progressProvider).progressFor(widget.topic.id);
    return ListView(
      padding: const EdgeInsets.all(18),
      children: [
        const StageTag(
            text: 'Bosqich 1 · Motivatsiya',
            color: AppColors.stageMotivation),
        const SizedBox(height: 14),
        _buildPlayer(),
        const SizedBox(height: 10),
        Row(
          mainAxisAlignment: MainAxisAlignment.spaceBetween,
          children: [
            Text(
              widget.topic.video.title,
              style: TextStyle(
                  color: context.mutedColor,
                  fontSize: 12,
                  fontWeight: FontWeight.w600),
            ),
            if (widget.topic.video.duration.isNotEmpty)
              Text(
                widget.topic.video.duration,
                style: TextStyle(
                    color: context.mutedColor,
                    fontSize: 12,
                    fontWeight: FontWeight.w600),
              ),
          ],
        ),
        const SizedBox(height: 16),
        Text(
          'Videoda mavzuning real hayotdagi qo\'llanilishi ko\'rsatiladi. '
          'Video 90% ko\'rilganda avtomatik yakunlanadi.',
          style: Theme.of(context).textTheme.bodyMedium,
        ),
        const SizedBox(height: 18),
        if (tp.video)
          AppCard(
            color: AppColors.ok.withOpacity(0.10),
            child: Row(
              children: const [
                Icon(Icons.check_circle_rounded, color: AppColors.ok),
                SizedBox(width: 10),
                Expanded(
                  child: Text(
                    'Bu bosqich yakunlangan',
                    style: TextStyle(
                        fontWeight: FontWeight.w700, color: AppColors.ok),
                  ),
                ),
              ],
            ),
          )
        else
          GradientButton(
            label: 'Videoni yakunlash (+10 ball)',
            gradient: const LinearGradient(
                colors: [AppColors.stageMotivation, Color(0xFFFF9234)]),
            onPressed: () {
              HapticFeedback.mediumImpact();
              ref
                  .read(progressProvider.notifier)
                  .completeStage(widget.topic.id, isVideo: true);
            },
          ),
      ],
    );
  }

  Widget _buildPlayer() {
    if (widget.topic.video.assetPath.isEmpty) {
      return _placeholderPlayer();
    }
    if (!_initialized || _chewieController == null) {
      return AspectRatio(
        aspectRatio: 16 / 9,
        child: Container(
          decoration: BoxDecoration(
            borderRadius: BorderRadius.circular(AppRadius.lg),
            color: const Color(0xFF1B2444),
          ),
          child:
              const Center(child: CircularProgressIndicator(color: Colors.white)),
        ),
      );
    }
    return AspectRatio(
      aspectRatio: 16 / 9,
      child: ClipRRect(
        borderRadius: BorderRadius.circular(AppRadius.lg),
        child: Chewie(controller: _chewieController!),
      ),
    );
  }

  Widget _placeholderPlayer() {
    return AspectRatio(
      aspectRatio: 16 / 10,
      child: Container(
        decoration: BoxDecoration(
          borderRadius: BorderRadius.circular(AppRadius.lg),
          gradient: const LinearGradient(
            begin: Alignment.topLeft,
            end: Alignment.bottomRight,
            colors: [Color(0xFF1B2444), Color(0xFF10193A)],
          ),
        ),
        alignment: Alignment.center,
        child: Container(
          width: 64,
          height: 64,
          decoration: BoxDecoration(
            color: Colors.white.withOpacity(0.95),
            shape: BoxShape.circle,
            boxShadow: [
              BoxShadow(
                  color: Colors.black.withOpacity(0.3), blurRadius: 20)
            ],
          ),
          child: const Icon(Icons.play_arrow_rounded,
              color: AppColors.primary, size: 40),
        ),
      ),
    );
  }
}
```

- [ ] **Step 2: Statik tahlil**

```bash
cd texnik_ijodkorlik
flutter analyze
```

Kutilgan natija: `No issues found!`

- [ ] **Step 3: Model testini qayta ishlatish**

```bash
flutter test test/models_test.dart -v
```

Kutilgan natija: PASS (model o'zgarishidan keyin ham ishlashi)

- [ ] **Step 4: Commit**

```bash
git add texnik_ijodkorlik/lib/features/topic/stages/video_stage.dart
git commit -m "feat: replace VideoStage placeholder with Chewie video player"
```

---

### Task 5: Qurilmada qo'lda tekshirish

- [ ] **Step 1: Ilovani ishga tushirish**

```bash
cd texnik_ijodkorlik
flutter run
```

- [ ] **Step 2: Topic 1 — video ijroni tekshirish**

- Ilovani oching → Mavzu 1 → "Video" tabiga o'ting
- Kutilgan: video player yuklanadi (loading spinner ko'rinadi, so'ng video)
- Play tugmasini bosing — video boshlanadi
- Videoni 90%+ gacha oldinga surting (seek bar orqali)
- Kutilgan: "🎬 Video yakunlandi! +10 ball" snackbar paydo bo'ladi
- Kutilgan: "Yakunlash" tugmasi yo'qoladi, "Bu bosqich yakunlangan" karta paydo bo'ladi

- [ ] **Step 3: Fullscreen ni tekshirish**

- Chewie UI dagi to'rtburchaklar belgisini bosing
- Kutilgan: video fullscreen ochiladi, landscape rejimda
- Orqaga tugmasini bosing yoki fullscreen belgisini bosing
- Kutilgan: tab ko'rinishiga qaytadi

- [ ] **Step 4: Qo'lda "Yakunlash" tugmasini tekshirish**

- Topic 2 (agar ochiq bo'lsa) → Video tab
- Videoni 90% ko'rmasdan to'g'ridan-to'g'ri "Videoni yakunlash (+10 ball)" tugmasini bosing
- Kutilgan: +10 ball qo'shiladi, "Yakunlangan" karta ko'rinadi

- [ ] **Step 5: Progress saqlanishini tekshirish**

- Ilovani yoping va qayta oching
- Topic 1 → Video tab: "Bu bosqich yakunlangan" hali ham ko'rinishi kerak

- [ ] **Step 6: Agar tuzatish kerak bo'lsa commit qiling**

```bash
git add texnik_ijodkorlik/lib/
git commit -m "fix: address issues found during manual testing"
```

(Agar hech qanday tuzatish kerak bo'lmasa bu qadamni o'tkazib yuboring.)
