# Amaliyot DOCX Viewer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the placeholder PracticalStage with a real DOCX viewer that renders `n_amaliy.docx` inline (headings, bold, italic, lists) and shows a downloadable/openable `n_topshiriq.docx` card.

**Architecture:** `DocxParser` unzips the DOCX asset and walks `word/document.xml` to produce `List<DocxBlock>`. `PracticalStage` uses two `FutureBuilder`s — one for the viewer, one to check if the topshiriq file exists. Platform file actions (download/open) live in conditional-import files so `dart:html` never pollutes mobile code.

**Tech Stack:** Flutter, Dart 3 sealed classes, `archive ^3.6.1` (unzip), `xml ^6.5.0` (XML parse), `path_provider ^2.1.4` (mobile dirs), `open_file_x ^3.5.0` (mobile open).

---

## File Map

| Path | Action | Responsibility |
|------|--------|---------------|
| `pubspec.yaml` | **Modify** | Add 4 packages + `assets/materials/` |
| `lib/features/topic/stages/docx_parser.dart` | **Create** | `DocxBlock` sealed class + `DocxParser` |
| `lib/features/topic/stages/docx_file_actions.dart` | **Create** | Conditional export (platform router) |
| `lib/features/topic/stages/docx_file_actions_stub.dart` | **Create** | Type-check stub (no-ops) |
| `lib/features/topic/stages/docx_file_actions_web.dart` | **Create** | `dart:html` download + open |
| `lib/features/topic/stages/docx_file_actions_io.dart` | **Create** | `path_provider` + `open_file_x` |
| `lib/features/topic/stages/reinforce_stages.dart` | **Modify** | Replace `PracticalStage` class only |
| `test/docx_parser_test.dart` | **Create** | Unit tests for DocxParser |

---

## Task 1 — pubspec.yaml: packages + assets

**Files:**
- Modify: `pubspec.yaml`

- [ ] **Step 1: Add packages and asset path**

In `pubspec.yaml`, replace the `dependencies` and `flutter.assets` sections with:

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
  archive: ^3.6.1
  xml: ^6.5.0
  path_provider: ^2.1.4
  open_file_x: ^3.5.0
```

```yaml
  assets:
    - assets/content/
    - assets/videos/
    - assets/materials/
```

- [ ] **Step 2: Install packages**

```
cd texnik_ijodkorlik
flutter pub get
```

Expected: `Resolving dependencies... Got dependencies!` (no errors).

---

## Task 2 — DocxParser: data model + failing tests

**Files:**
- Create: `lib/features/topic/stages/docx_parser.dart`
- Create: `test/docx_parser_test.dart`

- [ ] **Step 1: Create docx_parser.dart with types only (no parse logic yet)**

```dart
// lib/features/topic/stages/docx_parser.dart
import 'dart:convert';
import 'dart:typed_data';
import 'package:archive/archive.dart';
import 'package:xml/xml.dart';

sealed class DocxBlock {}

class HeadingBlock extends DocxBlock {
  final int level;
  final String text;
  HeadingBlock({required this.level, required this.text});
}

class TextRun {
  final String text;
  final bool bold;
  final bool italic;
  const TextRun({required this.text, this.bold = false, this.italic = false});
}

class ParagraphBlock extends DocxBlock {
  final List<TextRun> runs;
  ParagraphBlock({required this.runs});
}

class ListItemBlock extends DocxBlock {
  final String text;
  final int level;
  ListItemBlock({required this.text, required this.level});
}

class DocxParser {
  /// Parses raw DOCX bytes (ZIP). Returns [] on any error.
  static List<DocxBlock> parse(Uint8List bytes) {
    // TODO: implement
    return [];
  }

  /// Parses word/document.xml content. Public for unit testing.
  static List<DocxBlock> parseXml(String xml) {
    // TODO: implement
    return [];
  }
}
```

- [ ] **Step 2: Create test/docx_parser_test.dart**

```dart
// test/docx_parser_test.dart
import 'dart:convert';
import 'dart:typed_data';
import 'package:archive/archive.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:texnik_ijodkorlik/features/topic/stages/docx_parser.dart';

Uint8List _makeDocx(String xmlContent) {
  final archive = Archive();
  final bytes = utf8.encode(xmlContent);
  archive.addFile(ArchiveFile('word/document.xml', bytes.length, bytes));
  return Uint8List.fromList(ZipEncoder().encode(archive)!);
}

const _ns = 'xmlns:w="http://schemas.openxmlformats.org/wordprocessingml/2006/main"';

String _wrap(String body) =>
    '<?xml version="1.0" encoding="UTF-8"?>'
    '<w:document $_ns><w:body>$body</w:body></w:document>';

void main() {
  group('DocxParser.parseXml', () {
    test('returns HeadingBlock for pStyle val="1"', () {
      final xml = _wrap(
        '<w:p>'
        '<w:pPr><w:pStyle w:val="1"/></w:pPr>'
        '<w:r><w:t>Sarlavha</w:t></w:r>'
        '</w:p>',
      );
      final blocks = DocxParser.parseXml(xml);
      expect(blocks, hasLength(1));
      expect(blocks.first, isA<HeadingBlock>());
      final h = blocks.first as HeadingBlock;
      expect(h.level, 1);
      expect(h.text, 'Sarlavha');
    });

    test('returns HeadingBlock for pStyle val="Heading2"', () {
      final xml = _wrap(
        '<w:p>'
        '<w:pPr><w:pStyle w:val="Heading2"/></w:pPr>'
        '<w:r><w:t>H2</w:t></w:r>'
        '</w:p>',
      );
      final blocks = DocxParser.parseXml(xml);
      expect(blocks.first, isA<HeadingBlock>());
      expect((blocks.first as HeadingBlock).level, 2);
    });

    test('returns ParagraphBlock for plain paragraph', () {
      final xml = _wrap(
        '<w:p><w:r><w:t>Oddiy matn</w:t></w:r></w:p>',
      );
      final blocks = DocxParser.parseXml(xml);
      expect(blocks, hasLength(1));
      expect(blocks.first, isA<ParagraphBlock>());
      final p = blocks.first as ParagraphBlock;
      expect(p.runs.first.text, 'Oddiy matn');
      expect(p.runs.first.bold, false);
      expect(p.runs.first.italic, false);
    });

    test('detects bold run', () {
      final xml = _wrap(
        '<w:p>'
        '<w:r><w:rPr><w:b/></w:rPr><w:t>Qalin</w:t></w:r>'
        '</w:p>',
      );
      final blocks = DocxParser.parseXml(xml);
      final p = blocks.first as ParagraphBlock;
      expect(p.runs.first.bold, true);
      expect(p.runs.first.italic, false);
    });

    test('detects italic run', () {
      final xml = _wrap(
        '<w:p>'
        '<w:r><w:rPr><w:i/></w:rPr><w:t>Kursiv</w:t></w:r>'
        '</w:p>',
      );
      final blocks = DocxParser.parseXml(xml);
      final p = blocks.first as ParagraphBlock;
      expect(p.runs.first.italic, true);
      expect(p.runs.first.bold, false);
    });

    test('detects list item', () {
      final xml = _wrap(
        '<w:p>'
        '<w:pPr><w:numPr>'
        '<w:ilvl w:val="0"/><w:numId w:val="1"/>'
        '</w:numPr></w:pPr>'
        '<w:r><w:t>Element</w:t></w:r>'
        '</w:p>',
      );
      final blocks = DocxParser.parseXml(xml);
      expect(blocks.first, isA<ListItemBlock>());
      final li = blocks.first as ListItemBlock;
      expect(li.text, 'Element');
      expect(li.level, 0);
    });

    test('list item level from ilvl', () {
      final xml = _wrap(
        '<w:p>'
        '<w:pPr><w:numPr>'
        '<w:ilvl w:val="2"/><w:numId w:val="1"/>'
        '</w:numPr></w:pPr>'
        '<w:r><w:t>Nested</w:t></w:r>'
        '</w:p>',
      );
      final blocks = DocxParser.parseXml(xml);
      expect((blocks.first as ListItemBlock).level, 2);
    });

    test('skips empty paragraphs', () {
      final xml = _wrap('<w:p/>');
      expect(DocxParser.parseXml(xml), isEmpty);
    });

    test('skips paragraphs with only empty text runs', () {
      final xml = _wrap('<w:p><w:r><w:t></w:t></w:r></w:p>');
      expect(DocxParser.parseXml(xml), isEmpty);
    });

    test('concatenates multiple runs for heading text', () {
      final xml = _wrap(
        '<w:p>'
        '<w:pPr><w:pStyle w:val="1"/></w:pPr>'
        '<w:r><w:t>Bir </w:t></w:r>'
        '<w:r><w:t>ikki</w:t></w:r>'
        '</w:p>',
      );
      final h = DocxParser.parseXml(xml).first as HeadingBlock;
      expect(h.text, 'Bir ikki');
    });

    test('returns empty list for invalid XML', () {
      expect(DocxParser.parseXml('not xml {{{{'), isEmpty);
    });
  });

  group('DocxParser.parse', () {
    test('extracts paragraph from valid DOCX bytes', () {
      final xml = _wrap('<w:p><w:r><w:t>Salom</w:t></w:r></w:p>');
      final bytes = _makeDocx(xml);
      final blocks = DocxParser.parse(bytes);
      expect(blocks, hasLength(1));
      expect((blocks.first as ParagraphBlock).runs.first.text, 'Salom');
    });

    test('returns empty for invalid bytes', () {
      expect(DocxParser.parse(Uint8List.fromList([1, 2, 3])), isEmpty);
    });
  });
}
```

- [ ] **Step 3: Run tests — verify they fail**

```
cd texnik_ijodkorlik
flutter test test/docx_parser_test.dart
```

Expected: Most tests FAIL (parser returns `[]`). The `returns empty for invalid bytes` and `returns empty list for invalid XML` tests may already pass.

---

## Task 3 — DocxParser: full implementation

**Files:**
- Modify: `lib/features/topic/stages/docx_parser.dart`

- [ ] **Step 1: Replace the file with full implementation**

```dart
// lib/features/topic/stages/docx_parser.dart
import 'dart:convert';
import 'dart:typed_data';
import 'package:archive/archive.dart';
import 'package:xml/xml.dart';

sealed class DocxBlock {}

class HeadingBlock extends DocxBlock {
  final int level;
  final String text;
  HeadingBlock({required this.level, required this.text});
}

class TextRun {
  final String text;
  final bool bold;
  final bool italic;
  const TextRun({required this.text, this.bold = false, this.italic = false});
}

class ParagraphBlock extends DocxBlock {
  final List<TextRun> runs;
  ParagraphBlock({required this.runs});
}

class ListItemBlock extends DocxBlock {
  final String text;
  final int level;
  ListItemBlock({required this.text, required this.level});
}

class DocxParser {
  /// Parses raw DOCX bytes (ZIP). Returns [] on any error.
  static List<DocxBlock> parse(Uint8List bytes) {
    try {
      final archive = ZipDecoder().decodeBytes(bytes);
      final file = archive.findFile('word/document.xml');
      if (file == null) return [];
      final xmlStr = utf8.decode(file.content as List<int>);
      return parseXml(xmlStr);
    } catch (_) {
      return [];
    }
  }

  /// Parses the content of word/document.xml. Public for unit testing.
  static List<DocxBlock> parseXml(String xml) {
    try {
      final doc = XmlDocument.parse(xml);
      final body = doc.descendants
          .whereType<XmlElement>()
          .firstWhere((e) => e.localName == 'body');

      final blocks = <DocxBlock>[];
      for (final para in body.childElements.where((e) => e.localName == 'p')) {
        final block = _parseParagraph(para);
        if (block != null) blocks.add(block);
      }
      return blocks;
    } catch (_) {
      return [];
    }
  }

  static DocxBlock? _parseParagraph(XmlElement p) {
    final pPr = _child(p, 'pPr');
    final styleVal = _attr(_child(pPr, 'pStyle'), 'val') ?? '';
    final numPr = _child(pPr, 'numPr');

    final runs = p.childElements
        .where((e) => e.localName == 'r')
        .map(_parseRun)
        .where((r) => r.text.isNotEmpty)
        .toList();

    if (runs.isEmpty) return null;

    final fullText = runs.map((r) => r.text).join();

    if (_isHeading(styleVal)) {
      return HeadingBlock(level: _headingLevel(styleVal), text: fullText);
    }
    if (numPr != null) {
      final ilvlVal = _attr(_child(numPr, 'ilvl'), 'val') ?? '0';
      return ListItemBlock(text: fullText, level: int.tryParse(ilvlVal) ?? 0);
    }
    return ParagraphBlock(runs: runs);
  }

  static TextRun _parseRun(XmlElement r) {
    final rPr = _child(r, 'rPr');
    final bold = rPr != null && rPr.childElements.any((e) => e.localName == 'b');
    final italic = rPr != null && rPr.childElements.any((e) => e.localName == 'i');
    final t = _child(r, 't');
    final text = t?.innerText ?? '';
    return TextRun(text: text, bold: bold, italic: italic);
  }

  static bool _isHeading(String val) {
    if (val.isEmpty) return false;
    if (RegExp(r'^[1-6]$').hasMatch(val)) return true;
    if (RegExp(r'(?i)heading\s*[1-6]').hasMatch(val)) return true;
    return false;
  }

  static int _headingLevel(String val) {
    final m = RegExp(r'[1-6]').firstMatch(val);
    return int.tryParse(m?.group(0) ?? '1') ?? 1;
  }

  static XmlElement? _child(XmlElement? el, String localName) {
    if (el == null) return null;
    for (final c in el.childElements) {
      if (c.localName == localName) return c;
    }
    return null;
  }

  static String? _attr(XmlElement? el, String localName) {
    if (el == null) return null;
    for (final a in el.attributes) {
      if (a.localName == localName) return a.value;
    }
    return null;
  }
}
```

- [ ] **Step 2: Run tests — all should pass**

```
flutter test test/docx_parser_test.dart
```

Expected: All tests PASS.

- [ ] **Step 3: Run flutter analyze on the new file**

```
flutter analyze lib/features/topic/stages/docx_parser.dart
```

Expected: `No issues found!`

- [ ] **Step 4: Commit**

```
git add lib/features/topic/stages/docx_parser.dart test/docx_parser_test.dart
git commit -m "feat: add DocxParser for DOCX-to-block conversion"
```

---

## Task 4 — Platform file action helpers

**Files:**
- Create: `lib/features/topic/stages/docx_file_actions_stub.dart`
- Create: `lib/features/topic/stages/docx_file_actions_web.dart`
- Create: `lib/features/topic/stages/docx_file_actions_io.dart`
- Create: `lib/features/topic/stages/docx_file_actions.dart`

- [ ] **Step 1: Create stub (no-ops — used when neither dart:html nor dart:io is available)**

```dart
// lib/features/topic/stages/docx_file_actions_stub.dart
import 'package:flutter/widgets.dart';

Future<void> downloadAsset(
    BuildContext context, String assetPath, String fileName) async {}

Future<void> openAsset(
    BuildContext context, String assetPath, String fileName) async {}
```

- [ ] **Step 2: Create web implementation**

```dart
// lib/features/topic/stages/docx_file_actions_web.dart
// ignore: avoid_web_libraries_in_flutter
import 'dart:html' as html;
import 'package:flutter/services.dart';
import 'package:flutter/widgets.dart';

Future<void> downloadAsset(
    BuildContext context, String assetPath, String fileName) async {
  final data = await rootBundle.load(assetPath);
  final bytes = data.buffer.asUint8List();
  final blob = html.Blob([bytes]);
  final url = html.Url.createObjectUrlFromBlob(blob);
  html.AnchorElement(href: url)
    ..setAttribute('download', fileName)
    ..click();
  html.Url.revokeObjectUrl(url);
}

Future<void> openAsset(
    BuildContext context, String assetPath, String fileName) async {
  final data = await rootBundle.load(assetPath);
  final bytes = data.buffer.asUint8List();
  final blob = html.Blob([bytes]);
  final url = html.Url.createObjectUrlFromBlob(blob);
  html.window.open(url, '_blank');
}
```

- [ ] **Step 3: Create mobile/desktop implementation**

```dart
// lib/features/topic/stages/docx_file_actions_io.dart
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:open_file_x/open_file_x.dart';
import 'package:path_provider/path_provider.dart';

Future<void> downloadAsset(
    BuildContext context, String assetPath, String fileName) async {
  try {
    final data = await rootBundle.load(assetPath);
    final bytes = data.buffer.asUint8List();
    final dir = (Platform.isAndroid
            ? await getExternalStorageDirectory()
            : null) ??
        await getApplicationDocumentsDirectory();
    final file = File('${dir.path}/$fileName');
    await file.writeAsBytes(bytes);
    if (context.mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Saqlandi: ${file.path}')),
      );
    }
  } catch (_) {
    if (context.mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Xatolik yuz berdi')),
      );
    }
  }
}

Future<void> openAsset(
    BuildContext context, String assetPath, String fileName) async {
  try {
    final data = await rootBundle.load(assetPath);
    final bytes = data.buffer.asUint8List();
    final dir = await getTemporaryDirectory();
    final file = File('${dir.path}/$fileName');
    await file.writeAsBytes(bytes);
    await openFile(file.path);
  } catch (_) {
    if (context.mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Xatolik yuz berdi')),
      );
    }
  }
}
```

- [ ] **Step 4: Create the conditional-export router**

```dart
// lib/features/topic/stages/docx_file_actions.dart
export 'docx_file_actions_stub.dart'
    if (dart.library.html) 'docx_file_actions_web.dart'
    if (dart.library.io) 'docx_file_actions_io.dart';
```

- [ ] **Step 5: Run analyze on the 4 new files**

```
flutter analyze lib/features/topic/stages/docx_file_actions.dart lib/features/topic/stages/docx_file_actions_stub.dart lib/features/topic/stages/docx_file_actions_io.dart
```

Expected: `No issues found!`

(Skip `docx_file_actions_web.dart` in the analyze command — it imports `dart:html` which analyze flags on non-web targets; this is normal and expected.)

---

## Task 5 — PracticalStage rewrite

**Files:**
- Modify: `lib/features/topic/stages/reinforce_stages.dart`

- [ ] **Step 1: Add imports at the top of reinforce_stages.dart**

After the existing imports, add:

```dart
import 'docx_parser.dart';
import 'docx_file_actions.dart';
```

So the imports block becomes:

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

import '../../../app/theme/app_colors.dart';
import '../../../app/theme/app_theme.dart';
import '../../../data/models/models.dart';
import '../../../widgets/common.dart';
import 'crossword_solver.dart';
import 'docx_parser.dart';
import 'docx_file_actions.dart';
```

- [ ] **Step 2: Replace the entire `PracticalStage` class**

Find the block starting with `/// ---------- AMALIYOT ----------` (around line 603) through the closing `}` of the `PracticalStage` class and replace it with:

```dart
/// ---------- AMALIYOT ----------
class PracticalStage extends StatefulWidget {
  final Topic topic;
  const PracticalStage({super.key, required this.topic});

  @override
  State<PracticalStage> createState() => _PracticalStageState();
}

class _PracticalStageState extends State<PracticalStage> {
  late final Future<List<DocxBlock>> _docFuture;
  late final Future<bool> _topshiriqExists;

  @override
  void initState() {
    super.initState();
    _docFuture = _loadDocx(_amaliyotPath(widget.topic.id));
    _topshiriqExists = _checkAsset(_topshiriqPath(widget.topic.id));
  }

  String _amaliyotPath(int id) =>
      'assets/materials/topic_$id/amaliyot/${id}_amaliy.docx';

  String _topshiriqPath(int id) =>
      'assets/materials/topic_$id/amaliyot/${id}_topshiriq.docx';

  Future<List<DocxBlock>> _loadDocx(String path) async {
    try {
      final data = await rootBundle.load(path);
      return DocxParser.parse(data.buffer.asUint8List());
    } catch (_) {
      return [];
    }
  }

  Future<bool> _checkAsset(String path) async {
    try {
      await rootBundle.load(path);
      return true;
    } catch (_) {
      return false;
    }
  }

  @override
  Widget build(BuildContext context) {
    return ListView(
      padding: const EdgeInsets.all(18),
      children: [
        const StageTag(text: 'Amaliyot', color: AppColors.stageReinforce),
        const SizedBox(height: 14),
        Text('Amaliy topshiriq',
            style: Theme.of(context).textTheme.headlineSmall),
        const SizedBox(height: 14),
        _DocxViewer(future: _docFuture),
        const SizedBox(height: 16),
        FutureBuilder<bool>(
          future: _topshiriqExists,
          builder: (context, snap) {
            if (snap.data != true) return const SizedBox.shrink();
            return _TopshiriqCard(
              path: _topshiriqPath(widget.topic.id),
              fileName: '${widget.topic.id}_topshiriq.docx',
            );
          },
        ),
      ],
    );
  }
}

class _DocxViewer extends StatelessWidget {
  final Future<List<DocxBlock>> future;
  const _DocxViewer({required this.future});

  @override
  Widget build(BuildContext context) {
    return FutureBuilder<List<DocxBlock>>(
      future: future,
      builder: (context, snap) {
        if (snap.connectionState == ConnectionState.waiting) {
          return const Center(
            child: Padding(
              padding: EdgeInsets.all(32),
              child: CircularProgressIndicator(),
            ),
          );
        }
        if (snap.data == null || snap.data!.isEmpty) {
          return AppCard(
            child: Row(
              children: [
                Icon(Icons.error_outline, color: context.mutedColor),
                const SizedBox(width: 8),
                Text('Hujjat yuklanmadi',
                    style: TextStyle(color: context.mutedColor)),
              ],
            ),
          );
        }
        return AppCard(
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children:
                snap.data!.map((b) => _buildBlock(context, b)).toList(),
          ),
        );
      },
    );
  }

  Widget _buildBlock(BuildContext context, DocxBlock block) {
    final theme = Theme.of(context);
    switch (block) {
      case HeadingBlock(:final level, :final text):
        return Padding(
          padding: const EdgeInsets.only(top: 12, bottom: 4),
          child: Text(
            text,
            style: switch (level) {
              1 => theme.textTheme.titleLarge
                  ?.copyWith(fontWeight: FontWeight.w800),
              2 => theme.textTheme.titleMedium
                  ?.copyWith(fontWeight: FontWeight.w800),
              _ => theme.textTheme.titleSmall
                  ?.copyWith(fontWeight: FontWeight.w700),
            },
          ),
        );
      case ParagraphBlock(:final runs) when runs.isNotEmpty:
        return Padding(
          padding: const EdgeInsets.only(bottom: 6),
          child: RichText(
            text: TextSpan(
              style: theme.textTheme.bodyMedium,
              children: runs
                  .map((r) => TextSpan(
                        text: r.text,
                        style: TextStyle(
                          fontWeight:
                              r.bold ? FontWeight.bold : FontWeight.normal,
                          fontStyle:
                              r.italic ? FontStyle.italic : FontStyle.normal,
                        ),
                      ))
                  .toList(),
            ),
          ),
        );
      case ListItemBlock(:final text, :final level):
        return Padding(
          padding: EdgeInsets.only(left: level * 16.0, bottom: 4),
          child: Row(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              const Text('• ', style: TextStyle(fontWeight: FontWeight.bold)),
              Expanded(
                child: Text(text, style: theme.textTheme.bodyMedium),
              ),
            ],
          ),
        );
      default:
        return const SizedBox.shrink();
    }
  }
}

class _TopshiriqCard extends StatelessWidget {
  final String path;
  final String fileName;
  const _TopshiriqCard({required this.path, required this.fileName});

  @override
  Widget build(BuildContext context) {
    return AppCard(
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Row(
            children: [
              Container(
                width: 40,
                height: 40,
                decoration: BoxDecoration(
                  color: AppColors.primary.withValues(alpha: 0.10),
                  borderRadius: BorderRadius.circular(AppRadius.sm),
                ),
                alignment: Alignment.center,
                child: const Icon(Icons.description_outlined,
                    color: AppColors.primary, size: 22),
              ),
              const SizedBox(width: 12),
              Expanded(
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text('Topshiriq fayli',
                        style: Theme.of(context).textTheme.titleSmall),
                    Text(
                      fileName,
                      style: TextStyle(
                          color: context.mutedColor, fontSize: 12),
                    ),
                  ],
                ),
              ),
            ],
          ),
          const SizedBox(height: 12),
          Row(
            children: [
              Expanded(
                child: OutlinedButton.icon(
                  onPressed: () =>
                      downloadAsset(context, path, fileName),
                  icon: const Icon(Icons.download_rounded, size: 18),
                  label: const Text('Yuklab olish'),
                  style: OutlinedButton.styleFrom(
                    padding: const EdgeInsets.symmetric(vertical: 10),
                  ),
                ),
              ),
              const SizedBox(width: 8),
              Expanded(
                child: ElevatedButton.icon(
                  onPressed: () => openAsset(context, path, fileName),
                  icon: const Icon(Icons.open_in_new_rounded, size: 18),
                  label: const Text('Ochish'),
                  style: ElevatedButton.styleFrom(
                    backgroundColor: AppColors.primary,
                    foregroundColor: Colors.white,
                    padding: const EdgeInsets.symmetric(vertical: 10),
                    elevation: 0,
                  ),
                ),
              ),
            ],
          ),
        ],
      ),
    );
  }
}
```

- [ ] **Step 3: Run flutter analyze**

```
flutter analyze lib/features/topic/stages/reinforce_stages.dart
```

Expected: `No issues found!`

- [ ] **Step 4: Run all tests**

```
flutter test
```

Expected: All tests PASS.

- [ ] **Step 5: Commit**

```
git add lib/features/topic/stages/reinforce_stages.dart lib/features/topic/stages/docx_file_actions.dart lib/features/topic/stages/docx_file_actions_stub.dart lib/features/topic/stages/docx_file_actions_web.dart lib/features/topic/stages/docx_file_actions_io.dart
git commit -m "feat: amaliyot tab shows DOCX content + topshiriq download card"
```

---

## Task 6 — Smoke test

- [ ] **Step 1: Run the app**

```
cd texnik_ijodkorlik
flutter run -d chrome --web-port 8080
```

- [ ] **Step 2: Navigate to Topic 1 → Amaliyot tab**

Open `http://localhost:8080`, tap topic 1, then tap the **Amaliyot** tab.

Verify:
- Loading spinner appears briefly while DOCX is parsed
- Amaliyot content renders with headings, bold text, and lists
- Topic 1: TopshiriqCard is **not shown** (no `1_topshiriq.docx`)

- [ ] **Step 3: Navigate to Topic 2 → Amaliyot tab**

Verify:
- DOCX content renders
- TopshiriqCard is **shown** at the bottom with file name `2_topshiriq.docx`
- "Yuklab olish" button triggers browser download
- "Ochish" button opens the file in a new tab

- [ ] **Step 4: Final analyze**

```
flutter analyze
```

Expected: `No issues found!`
