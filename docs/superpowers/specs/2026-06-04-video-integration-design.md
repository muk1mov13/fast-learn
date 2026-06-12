# Video Integration Design
**Date:** 2026-06-04  
**Project:** texnik_ijodkorlik (Flutter)  
**Status:** Approved

## Maqsad

8 ta mavzu uchun `assets/videos/` papkasidagi MP4 fayllarni `VideoStage` da real ijro qilish. Hozirgi placeholder (soxta play tugmasi) to'liq video player bilan almashtiriladi.

## Video → Mavzu Mosligi

| Mavzu ID | Mavzu | Video fayl |
|----------|-------|-----------|
| 1 | Texnik ijodkorlik va fanining mohiyati | `1-2 Avtomabil.mp4` |
| 2 | Texnik ijodkorlik va konstruksiyalash | `1-2 Avtomabil maketi kartondan -2.mp4` |
| 3 | Respublikada texnik ijodkorlik tashkiliy asoslari | `2-3 Samalyot yasash.mp4` |
| 4 | Intellektual mulk agentligi | `3-4 Samalyot.mp4` |
| 5 | Kashfiyot — texnik masalalarni yechish | `5-6 Kema yasash.mp4` |
| 6 | Rasionalizatorlik takliflari | `5-6 Kema.mp4` |
| 7 | Texnik ijodkorlikni rivojlantirish metodlari | `uy yasash.mp4` |
| 8 | Texnik konstruksiyalash va modellashtirish | `uy yasash maketi.mp4` |

## Paketlar

```yaml
video_player: ^2.9.2
chewie: ^1.8.5
```

- `video_player` — Flutter rasmiy video backend (asset/network/file)
- `chewie` — UI overlay: play/pause, fullscreen, progress bar, volume

## Arxitektura

### Ma'lumot oqimi
```
topic_N.json ["video"]["assetPath"]
  → VideoItem.assetPath (model)
    → VideoStage: AssetVideoController(assetPath)
      → ChewieController (fullscreen enabled)
        → listener: 90% → completeStage(isVideo: true) [bir marta]
        → Tugma: "Videoni yakunlash (+10 ball)" [saqlanadi]
```

### O'zgaradigan fayllar

| Fayl | O'zgarish |
|------|-----------|
| `pubspec.yaml` | `assets/videos/` qo'shish |
| `assets/content/topic_1..8.json` | `"assetPath"` maydoni qo'shish |
| `lib/data/models/models.dart` | `VideoItem.assetPath` maydoni |
| `lib/features/topic/stages/video_stage.dart` | Chewie player bilan to'liq qayta yozish |

## VideoItem Model

```dart
class VideoItem {
  final String title;
  final String duration;
  final String assetPath; // yangi maydon
}
```

`fromJson` da: `assetPath: (j['assetPath'] ?? '') as String`

## VideoStage Widget

`ConsumerWidget` → `ConsumerStatefulWidget` ga o'tkaziladi.

**Lifecycle:**
- `initState`: `VideoPlayerController.asset(assetPath)` → `initialize()` → `ChewieController` → `addListener(_onProgress)`
- `dispose`: listener olib tashlanadi, ikkala controller `dispose` qilinadi

**90% avtomatik yakunlash:**
```dart
void _onProgress() {
  final pos = _vc.value.position.inMilliseconds;
  final dur = _vc.value.duration.inMilliseconds;
  if (!_completed && dur > 0 && pos / dur >= 0.9) {
    _completed = true;
    ref.read(progressProvider.notifier).completeStage(topic.id, isVideo: true);
  }
}
```

**Build tuzilmasi:**
1. `StageTag` — "Bosqich 1 · Motivatsiya"
2. `AspectRatio(16/9)` → `Chewie(controller: _chewieController)`
3. Video sarlavhasi va davomiyligi
4. Tavsif matni
5. `if (tp.video)` → "Yakunlangan" karta `else` → "Videoni yakunlash" tugmasi

**Allaqachon yakunlangan holat:** `tp.video == true` bo'lsa `_completed = true` initState da o'rnatiladi — listener ishlaydi lekin `completeStage` chaqirilmaydi.

## pubspec.yaml

```yaml
flutter:
  assets:
    - assets/content/
    - assets/videos/
```

## JSON Namuna (topic_1.json)

```json
"video": {
  "title": "Mavzuga kirish videosi",
  "duration": "",
  "assetPath": "assets/videos/1-2 Avtomabil.mp4"
}
```

## Xato holatlari

- `assetPath` bo'sh string bo'lsa → mavjud placeholder UI ko'rsatiladi (loading xatosi o'rniga)
- Video initialize bo'lmasa → `CircularProgressIndicator` ko'rsatiladi
- Foydalanuvchi boshqa tabga o'tsa → controller dispose, qaytganda qayta initialize (progress state saqlanadi)

## Miqyos

- Video fayllar o'zgarmaydi, original nomlar saqlanadi
- Firebase ga o'tishda `assetPath` → `networkUrl` ga almashtiriladi, faqat `VideoItem` va controller o'zgaradi
