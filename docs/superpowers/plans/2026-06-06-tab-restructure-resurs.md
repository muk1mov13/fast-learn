# Tab Restructure + Resurs bo'limi Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Mavzu tab tartibini qayta joylashtirish: Video → Ma'ruza (oxirida savollar) → Test → Glossariy → Krossvord → Amaliyot → Resurs; yangi "Resurs" bo'limini qo'shish.

**Architecture:** `ResourceItem` modeli qo'shiladi, barcha 8 ta JSON faylga `"resources": []` field qo'shiladi, `QuestionsStage` alohida tab sifatida o'chiriladi va uning kontenti `LessonStage` ichiga ko'chiriladi, yangi `ResourceStage` widget yaratiladi, `topic_screen.dart` dagi tab tartibi yangilanadi.

**Tech Stack:** Flutter, Dart, Riverpod, SharedPreferences, JSON assets (offline)

---

## Fayl xaritasi

| Fayl | O'zgarish |
|---|---|
| `lib/data/models/models.dart` | `ResourceItem` klassi qo'shish; `Topic` ga `resources` field |
| `assets/content/topic_1.json` … `topic_8.json` | `"resources": []` field qo'shish (8 ta fayl) |
| `lib/features/topic/stages/lesson_stage.dart` | Savollar bo'limini LessonStage oxirida render qilish |
| `lib/features/topic/stages/reinforce_stages.dart` | `QuestionsStage` o'chirish; `ResourceStage` qo'shish |
| `lib/features/topic/topic_screen.dart` | Tab tartibini yangilash (7 tab, yangi tartib) |
| `test/models_test.dart` | `ResourceItem.fromJson` testi qo'shish |

**Joriy tab tartibi** → **Yangi tab tartibi:**
```
0: Video        → 0: Video
1: Dars         → 1: Ma'ruza  (+ savollar pastda)
2: Glossariy    → 2: Test      ← ko'chirildi
3: Krossvord    → 3: Glossariy ← ko'chirildi
4: Savollar     → 4: Krossvord ← ko'chirildi
5: Amaliyot     → 5: Amaliyot
6: Test         → 6: Resurs    ← yangi
```

---

## Task 1: `ResourceItem` modelini qo'shish

**Files:**
- Modify: `texnik_ijodkorlik/lib/data/models/models.dart`
- Test: `texnik_ijodkorlik/test/models_test.dart`

- [ ] **Step 1: Avval test yozing (TDD)**

`test/models_test.dart` faylini oching va mavjud testlar OSTIGA quyidagini qo'shing:

```dart
  group('ResourceItem.fromJson', () {
    test('barcha fieldlarni to\'g\'ri o\'qiydi', () {
      final item = ResourceItem.fromJson({
        'title': 'Texnik ijodkorlik asoslari',
        'type': 'book',
        'description': 'Asosiy darslik',
        'url': '',
      });
      expect(item.title, 'Texnik ijodkorlik asoslari');
      expect(item.type, 'book');
      expect(item.description, 'Asosiy darslik');
      expect(item.url, '');
    });

    test('yo\'q fieldlar uchun default qaytaradi', () {
      final item = ResourceItem.fromJson({});
      expect(item.title, '');
      expect(item.type, 'link');
      expect(item.description, '');
      expect(item.url, '');
    });
  });

  group('Topic.fromJson resources', () {
    test('resources listni to\'g\'ri parse qiladi', () {
      final topic = Topic.fromJson({
        'id': 1,
        'order': 1,
        'title': 'Test',
        'isUnlocked': true,
        'video': {'title': 'v', 'duration': '', 'assetPath': ''},
        'lesson': {'title': 'l', 'bodyMarkdown': '', 'slideTitles': []},
        'glossary': [],
        'crossword': [],
        'questions': [],
        'practical': {'task': '', 'requirement': ''},
        'test': [],
        'resources': [
          {'title': 'Kitob 1', 'type': 'book', 'description': 'desc', 'url': ''},
        ],
      });
      expect(topic.resources.length, 1);
      expect(topic.resources.first.title, 'Kitob 1');
    });

    test('resources field yo\'q bo\'lsa bo\'sh list qaytaradi', () {
      final topic = Topic.fromJson({
        'id': 1,
        'order': 1,
        'title': 'Test',
        'isUnlocked': true,
        'video': {'title': 'v', 'duration': '', 'assetPath': ''},
        'lesson': {'title': 'l', 'bodyMarkdown': '', 'slideTitles': []},
        'glossary': [],
        'crossword': [],
        'questions': [],
        'practical': {'task': '', 'requirement': ''},
        'test': [],
      });
      expect(topic.resources, isEmpty);
    });
  });
```

- [ ] **Step 2: Testni ishlatib muvaffaqiyatsiz ekanini tekshiring**

```
cd texnik_ijodkorlik
flutter test test/models_test.dart
```

Kutilgan natija: `FAIL` — `ResourceItem` aniqlanmagan.

- [ ] **Step 3: `models.dart` ga `ResourceItem` klassi va `Topic.resources` qo'shing**

`lib/data/models/models.dart` faylida `PracticalTask` klassidan OLDIN quyidagini qo'shing:

```dart
class ResourceItem {
  final String title;
  final String type; // 'book', 'article', 'link', 'video'
  final String description;
  final String url;
  const ResourceItem({
    required this.title,
    required this.type,
    required this.description,
    required this.url,
  });

  factory ResourceItem.fromJson(Map<String, dynamic> j) => ResourceItem(
        title: (j['title'] ?? '') as String,
        type: (j['type'] ?? 'link') as String,
        description: (j['description'] ?? '') as String,
        url: (j['url'] ?? '') as String,
      );
}
```

- [ ] **Step 4: `Topic` klassiga `resources` fieldini qo'shing**

`models.dart` da `Topic` klassida `final List<TestQuestion> test;` qatoridan KEYIN qo'shing:

```dart
  final List<ResourceItem> resources;
```

`const Topic(...)` konstruktoriga qo'shing:

```dart
    required this.resources,
```

`Topic.fromJson` da `test: ...` qatoridan KEYIN qo'shing:

```dart
        resources: ((j['resources'] as List?) ?? const [])
            .map((e) => ResourceItem.fromJson(e as Map<String, dynamic>))
            .toList(),
```

- [ ] **Step 5: Testni ishlatib o'tganini tekshiring**

```
flutter test test/models_test.dart
```

Kutilgan natija: barcha testlar `PASS`.

- [ ] **Step 6: Statik analiz**

```
flutter analyze lib/data/models/models.dart
```

Kutilgan natija: `No issues found!`

---

## Task 2: Barcha 8 JSON faylga `"resources": []` qo'shish

**Files:**
- Modify: `assets/content/topic_1.json` … `assets/content/topic_8.json`

> **Eslatma:** Bu faqat struktura o'zgarishi. Haqiqiy kontent keyinchalik qo'shiladi.

- [ ] **Step 1: Har bir JSON faylda `"test": [...]` bloklaridan keyin `"resources": []` qo'shing**

`topic_1.json` — `"test": [...]` array oxiridan keyin (fayl oxiri `}` dan oldin):

```json
  "resources": []
```

Xuddi shunday `topic_2.json`, `topic_3.json`, `topic_4.json`, `topic_5.json`, `topic_6.json`, `topic_7.json`, `topic_8.json` uchun ham.

- [ ] **Step 2: JSON formatini tekshiring**

```
flutter analyze
```

Kutilgan natija: JSON parse xatoligi yo'q.

---

## Task 3: `LessonStage` ichiga savollar bo'limini qo'shish

**Files:**
- Modify: `texnik_ijodkorlik/lib/features/topic/stages/lesson_stage.dart`

- [ ] **Step 1: `LessonStage.build()` metodida slide titles blokidan KEYIN, yakunlash tugmasidan OLDIN savollar bo'limini qo'shing**

`lesson_stage.dart` da `const SizedBox(height: 22),` qatorini toping (slide titles bloki oxiri). Undan KEYIN, yakunlash tugmasidan OLDIN quyidagini qo'shing:

```dart
        if (topic.questions.isNotEmpty) ...[
          const SizedBox(height: 22),
          Text('Muhokama savollari',
              style: Theme.of(context).textTheme.titleMedium),
          const SizedBox(height: 10),
          ...List.generate(topic.questions.length, (i) {
            return Container(
              margin: const EdgeInsets.only(bottom: 10),
              padding: const EdgeInsets.all(14),
              decoration: BoxDecoration(
                color: context.surfaceColor,
                borderRadius: BorderRadius.circular(AppRadius.sm),
                border: Border(
                  left: const BorderSide(color: AppColors.accent, width: 3),
                  top: BorderSide(color: context.lineColor),
                  right: BorderSide(color: context.lineColor),
                  bottom: BorderSide(color: context.lineColor),
                ),
              ),
              child: Text.rich(TextSpan(children: [
                TextSpan(
                    text: '${i + 1}. ',
                    style: const TextStyle(fontWeight: FontWeight.w800)),
                TextSpan(text: topic.questions[i]),
              ]), style: Theme.of(context).textTheme.bodyMedium),
            );
          }),
          const SizedBox(height: 4),
        ],
```

- [ ] **Step 2: `AppColors` import mavjudligini tekshiring**

`lesson_stage.dart` fayl boshida bu import mavjud bo'lishi kerak:
```dart
import '../../../app/theme/app_colors.dart';
```

Agar yo'q bo'lsa qo'shing.

- [ ] **Step 3: Analiz**

```
flutter analyze lib/features/topic/stages/lesson_stage.dart
```

Kutilgan natija: `No issues found!`

---

## Task 4: `reinforce_stages.dart` — `QuestionsStage` o'chirish, `ResourceStage` qo'shish

**Files:**
- Modify: `texnik_ijodkorlik/lib/features/topic/stages/reinforce_stages.dart`

- [ ] **Step 1: `QuestionsStage` klassini o'chiring**

`reinforce_stages.dart` faylidan quyidagi to'liq bloklarni o'chiring (79-127 qatorlar):

```dart
/// ---------- SAVOLLAR ----------
class QuestionsStage extends StatelessWidget {
  ...
}
```

`_Empty` klassi saqlanib qolsin — u `CrosswordStage` tomonidan ishlatiladi.

- [ ] **Step 2: `ResourceStage` klassini faylning oxiriga (`_Empty` klassidan OLDIN) qo'shing**

```dart
/// ---------- RESURS ----------
class ResourceStage extends StatelessWidget {
  final Topic topic;
  const ResourceStage({super.key, required this.topic});

  @override
  Widget build(BuildContext context) {
    final resources = topic.resources;
    if (resources.isEmpty) {
      return const _Empty(text: 'Bu mavzu uchun resurslar tez orada qo\'shiladi.');
    }
    return ListView(
      padding: const EdgeInsets.all(18),
      children: [
        const StageTag(
            text: 'Bosqich 6 · Resurslar', color: AppColors.stageReinforce),
        const SizedBox(height: 14),
        Text('Qo\'shimcha materiallar',
            style: Theme.of(context).textTheme.headlineSmall),
        const SizedBox(height: 4),
        Text('O\'rganishni chuqurlashtirish uchun tavsiya etilgan resurslar.',
            style: Theme.of(context).textTheme.bodySmall),
        const SizedBox(height: 14),
        ...resources.map((r) => _ResourceCard(item: r)),
      ],
    );
  }
}

class _ResourceCard extends StatelessWidget {
  final ResourceItem item;
  const _ResourceCard({required this.item});

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.only(bottom: 10),
      child: AppCard(
        child: Row(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Container(
              width: 42,
              height: 42,
              decoration: BoxDecoration(
                color: AppColors.primary.withOpacity(0.10),
                borderRadius: BorderRadius.circular(AppRadius.sm),
              ),
              alignment: Alignment.center,
              child: Icon(_typeIcon(item.type),
                  color: AppColors.primary, size: 20),
            ),
            const SizedBox(width: 12),
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(item.title,
                      style: Theme.of(context).textTheme.titleSmall),
                  if (item.description.isNotEmpty) ...[
                    const SizedBox(height: 4),
                    Text(item.description,
                        style: Theme.of(context).textTheme.bodySmall),
                  ],
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }

  IconData _typeIcon(String type) {
    switch (type) {
      case 'book':
        return Icons.menu_book_rounded;
      case 'video':
        return Icons.play_circle_outline_rounded;
      case 'article':
        return Icons.article_outlined;
      default:
        return Icons.link_rounded;
    }
  }
}
```

- [ ] **Step 3: `ResourceItem` importini tekshiring**

`reinforce_stages.dart` faylida `models.dart` import mavjud:
```dart
import '../../../data/models/models.dart';
```
Bu allaqachon bor — o'zgartirish shart emas.

- [ ] **Step 4: Analiz**

```
flutter analyze lib/features/topic/stages/reinforce_stages.dart
```

Kutilgan natija: `No issues found!`

---

## Task 5: `topic_screen.dart` — tab tartibini yangilash

**Files:**
- Modify: `texnik_ijodkorlik/lib/features/topic/topic_screen.dart`

- [ ] **Step 1: `reinforce_stages.dart` importidan `QuestionsStage` yo'qolganini eslang — import o'zgarmaydi**

Import qatori o'zgarishsiz qoladi:
```dart
import 'stages/reinforce_stages.dart';
```

- [ ] **Step 2: `_tabs` konstantasini yangilang**

Eskilari:
```dart
  static const _tabs = [
    ('🎬 Video', 0),
    ('📖 Dars', 1),
    ('🗂 Glossariy', 2),
    ('🧩 Krossvord', 3),
    ('❓ Savollar', 4),
    ('🛠 Amaliyot', 5),
    ('📝 Test', 6),
  ];
```

Yangilari:
```dart
  static const _tabs = [
    ('🎬 Video', 0),
    ('📖 Ma\'ruza', 1),
    ('📝 Test', 2),
    ('🗂 Glossariy', 3),
    ('🧩 Krossvord', 4),
    ('🛠 Amaliyot', 5),
    ('📚 Resurs', 6),
  ];
```

- [ ] **Step 3: `TabBarView` children tartibini yangilang**

Eskilari:
```dart
                  children: [
                    VideoStage(topic: topic),
                    LessonStage(topic: topic),
                    GlossaryStage(topic: topic),
                    CrosswordStage(topic: topic),
                    QuestionsStage(topic: topic),
                    PracticalStage(topic: topic),
                    TestStage(topic: topic),
                  ],
```

Yangilari:
```dart
                  children: [
                    VideoStage(topic: topic),
                    LessonStage(topic: topic),
                    TestStage(topic: topic),
                    GlossaryStage(topic: topic),
                    CrosswordStage(topic: topic),
                    PracticalStage(topic: topic),
                    ResourceStage(topic: topic),
                  ],
```

- [ ] **Step 4: Analiz**

```
flutter analyze lib/features/topic/topic_screen.dart
```

Kutilgan natija: `No issues found!`

---

## Task 6: Yakuniy tekshirish

- [ ] **Step 1: Barcha testlarni ishlatish**

```
flutter test
```

Kutilgan natija: barcha testlar `PASS`.

- [ ] **Step 2: To'liq loyiha analizi**

```
flutter analyze
```

Kutilgan natija: `No issues found!`

- [ ] **Step 3: Ilovani ishga tushirish va vizual tekshirish**

```
flutter run
```

Tekshirish ro'yxati:
- [ ] Mavzuni ochganda 7 ta tab ko'rinadi
- [ ] Tab 0 (Video) ishlaydi
- [ ] Tab 1 (Ma'ruza) — matn pastida savollar ko'rinadi
- [ ] Tab 2 (Test) — test to'g'ri ishlaydi
- [ ] Tab 3 (Glossariy) — flashcard ishlaydi
- [ ] Tab 4 (Krossvord) — ishlaydi
- [ ] Tab 5 (Amaliyot) — ishlaydi
- [ ] Tab 6 (Resurs) — "tez orada" xabari ko'rinadi (kontent keyinchalik qo'shiladi)

---

## Keyingi qadam: Resurs kontentini to'ldirish

Har bir `topic_N.json` faylda `"resources"` massiviga quyidagi formatda kontent qo'shiladi:

```json
"resources": [
  {
    "title": "Resurs nomi",
    "type": "book",
    "description": "Qisqacha tavsif",
    "url": ""
  }
]
```

`type` qiymatlari: `"book"`, `"article"`, `"link"`, `"video"`
