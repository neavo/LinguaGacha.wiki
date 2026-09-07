## Overview

- When a task starts, the application reads all supported files in the input folder and its subfolders, including but not limited to:
  - Subtitles (.srt .ass)
  - E-books (.txt .epub)
  - Markdown (.md)
  - Game text exported by [RenPy](https://www.renpy.org) (.rpy)
  - Game text exported by [MTool](https://mtool.app) (.json)
  - Game text exported by [SExtractor](https://github.com/satan53x/SExtractor) (.txt .json .xlsx)
  - Game text exported by [VNTextPatch](https://github.com/arcusmaximus/VNTranslationTools) (.json)
  - [Translator++](https://dreamsavior.net/translator-plusplus) project files (.trans)
  - Game text exported by [Translator++](https://dreamsavior.net/translator-plusplus) (.xlsx)

## Details

- The full contents of documents and e-books (`.md`, `.txt`, and `.epub`) are translated.
- For Translator++ project files (`.trans`), all untranslated text without a `red` or `blue` tag is translated.
- Other formats are processed according to the rules below. In the examples, `<Source text>` marks the content that will be translated.

### .srt

```text
1
00:00:08,120 --> 00:00:10,460
<Source text>

2
00:00:14,000 --> 00:00:15,880
<Source text>

3
00:00:15,880 --> 00:00:17,300
<Source text>
```

### .ass

```text
[Script Info]
; This is an Advanced Sub Station Alpha v4+ script.
...

[V4+ Styles]
...

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 0,0:00:08.12,0:00:10.46,Default,,0,0,0,,<Source text>
Dialogue: 0,0:00:14.00,0:00:15.88,Default,,0,0,0,,<Source text>
Dialogue: 0,0:00:15.88,0:00:17.30,Default,,0,0,0,,<Source text>
```

### .rpy

```python
# game/script.rpy:95
translate piglatin start_636ae3f5:
    # e "<Source text>"
    e "<Ignored>"

translate None strings:
    old "<Source text>"
    new "<Ignored>"
```

### .json

- Type 1: Game text exported by [MTool](https://afdian.com/a/AdventCirno). If a translation differs from its source text, the existing translation is preserved.

```json
  {
      "<Source text>": "<Translation>",
      "<Source text>": "<Translation>",
      "<Source text>": "<Translation>",
  }
```

- Type 2: Game text exported by [SExtractor](https://github.com/satan53x/SExtractor).

```json
  {
      { "name": "<Ignored>", "message": "<Source text>" },
      { "name": "<Ignored>", "message": "<Source text>" },
      { "name": "<Ignored>", "message": "<Source text>" },
  }
```

### .xlsx

- Text is read only from rows where the first column contains text and the second column is empty.

```text
<Source text>,<Empty>
<Source text>,<Ignored>
<Source text>,<Empty>
```
