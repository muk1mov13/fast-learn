# Amaliyot DOCX Viewer — Design Spec

**Date:** 2026-06-07  
**Status:** Approved

---

## Goal

Replace the placeholder `PracticalStage` UI with a real document viewer that:
1. Reads and renders `n_amaliy.docx` inline with bold, headings, and list formatting.
2. Shows a `n_topshiriq.docx` card below with **Yuklab olish** (save to Downloads) and **Ochish** (open with system app) buttons.

---

## New Packages

| Package | Version | Purpose |
|---------|---------|---------|
| `archive` | `^3.6.1` | Unzip DOCX (ZIP format) |
| `xml` | `^6.5.0` | Parse `word/document.xml` |
| `path_provider` | `^2.1.4` | Get temp / downloads dir on mobile |
| `open_file_x` | `^3.5.0` | Open file with system app on mobile |

---

## pubspec.yaml Changes

```yaml
assets:
  - assets/content/
  - assets/videos/
  - assets/materials/        # ← add this
```

```yaml
dependencies:
  archive: ^3.6.1
  xml: ^6.5.0
  path_provider: ^2.1.4
  open_file_x: ^3.5.0
```

---

## File Map

| Path | Action |
|------|--------|
| `lib/features/topic/stages/docx_parser.dart` | **Create** — `DocxBlock` types + `DocxParser.parse()` |
| `lib/features/topic/stages/reinforce_stages.dart` | **Modify** — replace `PracticalStage` only |

---

## DocxParser (`docx_parser.dart`)

### Data model

```dart
sealed class DocxBlock {}

class HeadingBlock extends DocxBlock {
  final int level;   // 1–3
  final String text;
}

class ParagraphBlock extends DocxBlock {
  final List<InlineSpan> spans;  // TextSpan with bold/italic
}

class ListItemBlock extends DocxBlock {
  final String text;
  final int level;   // 0-based indent
}
```

### Algorithm

```
parse(Uint8List bytes) → List<DocxBlock>
  1. ZipDecoder().decodeBytes(bytes)          // archive
  2. find 'word/document.xml' entry
  3. XmlDocument.parse(entry.content)        // xml
  4. walk <w:body> children:
       <w:p> → inspect <w:pPr>/<w:pStyle>
         val starts with 'Heading' → HeadingBlock(level)
         has <w:numPr>             → ListItemBlock
         else                      → ParagraphBlock
       collect <w:r> runs within each paragraph:
         <w:rPr><w:b/>  → bold=true
         <w:rPr><w:i/>  → italic=true
         <w:t>text</w:t> → span text
  5. return blocks (skip empty paragraphs)
```

Edge cases:
- `<w:t xml:space="preserve">` — preserve leading/trailing spaces
- Empty `<w:t>` — skip
- Unknown `pStyle` — treat as paragraph
- Parse exception → return `[ParagraphBlock([TextSpan('Hujjat o\'qib bo\'lmadi')])]`

---

## PracticalStage UI

```
[AMALIYOT tag]
[Amaliy topshiriq — headlineSmall]
[subtitle: topic.practical.task if non-empty]

── DocxViewer ─────────────────────────────
  FutureBuilder loading n_amaliy.docx:
    waiting → CircularProgressIndicator (centered)
    error   → Icon(error) + "Hujjat yuklanmadi"
    done    → ListView.builder over DocxBlock list:
                HeadingBlock(1) → textTheme.titleLarge + bold
                HeadingBlock(2) → textTheme.titleMedium + bold
                HeadingBlock(3) → textTheme.titleSmall + bold
                ParagraphBlock  → RichText (preserves bold/italic)
                ListItemBlock   → Row(• + Text, indent = level*16)
───────────────────────────────────────────

[SizedBox(height: 16)]

── TopshiriqCard (FutureBuilder, hide if asset missing) ──
  AppCard child:
    Row:
      Icon(description_outlined, color: primary)
      Column:
        Text('Topshiriq fayli', titleSmall)
        Text('${id}_topshiriq.docx', bodySmall, mutedColor)
      Spacer
    SizedBox(height: 12)
    Row:
      Expanded → OutlinedButton('Yuklab olish', onTap: _download)
      SizedBox(8)
      Expanded → ElevatedButton('Ochish',       onTap: _open)
────────────────────────────────────────────────────────
```

---

## Asset Paths (derived from topic.id)

```dart
String _amaliyotPath(int id) =>
    'assets/materials/topic_$id/amaliyot/${id}_amaliy.docx';

String _topshiriqPath(int id) =>
    'assets/materials/topic_$id/amaliyot/${id}_topshiriq.docx';
```

Topic 1 has no `1_topshiriq.docx` → `rootBundle.load` throws → `TopshiriqCard` is hidden.

---

## Platform Handling (topshiriq actions)

### Web (`kIsWeb`)

```dart
// Yuklab olish
final bytes = await rootBundle.load(path);
final blob = html.Blob([bytes.buffer.asUint8List()]);
final url = html.Url.createObjectUrlFromBlob(blob);
html.AnchorElement(href: url)
  ..setAttribute('download', fileName)
  ..click();
html.Url.revokeObjectUrl(url);

// Ochish
html.window.open(url, '_blank');
```

### Mobile

```dart
// Shared helper
Future<File> _extractToTemp(String assetPath) async {
  final bytes = await rootBundle.load(assetPath);
  final dir = await getTemporaryDirectory();
  final file = File('${dir.path}/${assetPath.split('/').last}');
  await file.writeAsBytes(bytes.buffer.asUint8List());
  return file;
}

// Yuklab olish
final dir = await getDownloadsDirectory() ?? await getTemporaryDirectory();
final file = File('${dir.path}/$fileName');
await file.writeAsBytes(...);
ScaffoldMessenger.of(context).showSnackBar(
  SnackBar(content: Text('Saqlandi: ${file.path}')));

// Ochish
final file = await _extractToTemp(path);
await OpenFile.open(file.path);
```

---

## Error States

| State | Behaviour |
|-------|-----------|
| `n_amaliy.docx` missing | DocxViewer shows error icon + "Hujjat yuklanmadi" |
| `n_topshiriq.docx` missing | TopshiriqCard hidden entirely |
| DOCX parse fails | Viewer shows single error paragraph |
| File write fails (mobile) | SnackBar with "Xatolik yuz berdi" |
| `open_file_x` no app | System handles (OS dialog) |

---

## Out of Scope

- Rendering images embedded in DOCX
- Tables
- Page headers/footers
- Editing or uploading files
