## Overview
- When you create a project or add files on the `Workbench`, the app reads the selected files, or all supported files in the selected folder and its subfolders:

| Type | Formats |
|:---|:---|
| Subtitles | `.srt` `.ass` `.ssa` `.vtt` `.lrc` |
| E-books | `.txt` `.epub` `.pdf` |
| Markdown | `.md` |
| [RPG Maker](https://www.rpgmakerweb.com) games | `XP` `VX` `VX Ace` `MV` `MZ` game folders. See [[RPGMaker Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)] |
| Game text exported by [RenPy](https://www.renpy.org) | `.rpy` |
| Game text exported by [MTool](https://mtool.app) | `.json` |
| Game text exported by [SExtractor](https://github.com/satan53x/SExtractor) | `.txt` `.json` `.xlsx` |
| Game text exported by [VNTextPatch](https://github.com/arcusmaximus/VNTranslationTools) | `.json` |
| [Translator++](https://dreamsavior.net/translator-plusplus) project files | `.trans` |
| Game text exported by [Translator++](https://dreamsavior.net/translator-plusplus) | `.xlsx` |
| Game text exported by the [WOLF official translation tool](https://silversecond.booth.pm/items/5151747) | `.xlsx` |

- The `Supported File Formats` list in `Project Home` shows the formats of your current version

## Details
- The full contents of documents and e-books (`.md`, `.txt`, and `.epub`) are translated
- `.pdf` files can be translated only with [[AGENT](https://github.com/neavo/LinguaGacha/wiki/AgentEN)]. The `Workbench` marks them with `AGENT`
  - AGENT writes the translation for each original page and lays it out again. The output can have a different number of pages
  - You can preview the result page by page on the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page
- For Translator++ project files (`.trans`), all untranslated text without a `red` or `blue` tag is translated
- For RPG Maker games, text is extracted by the engine structure. For what is translated or skipped by default, see [[RPGMaker Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)]
- Other formats are processed by the rules below. `<Source text>` marks the content that is translated

### .srt
```js
1
00:00:08,120 --> 00:00:10,460
<Source text>

2
00:00:14,000 --> 00:00:15,880
<Source text>
```

### .ass .ssa
```js
[Script Info]
; This is an Advanced Sub Station Alpha v4+ script.
...

[V4+ Styles]
...

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 0,0:00:08.12,0:00:10.46,Default,,0,0,0,,<Source text>
Dialogue: 0,0:00:14.00,0:00:15.88,Default,,0,0,0,,<Source text>
```

### .vtt
```js
WEBVTT

00:00:08.120 --> 00:00:10.460
<Source text>

00:00:14.000 --> 00:00:15.880
<Source text>
```

### .lrc
```js
[ti:<Ignored>]
[00:08.12]<Source text>
[00:14.00]<Source text>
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
- Type 1: game text exported by [MTool](https://mtool.app). If the translation is different from the source text, the item is treated as translated and the translation is kept
```json
  {
      "<Source text>": "<Translation>",
      "<Source text>": "<Translation>",
      "<Source text>": "<Translation>",
  }
```
- Type 2: game text exported by [SExtractor](https://github.com/satan53x/SExtractor) or [VNTextPatch](https://github.com/arcusmaximus/VNTranslationTools)
```json
  [
      { "name": "<Name>", "message": "<Source text>" },
      { "name": "<Name>", "message": "<Source text>" },
      { "name": "<Name>", "message": "<Source text>" },
  ]
```
- `Expert Settings` - `Write Translated Name Fields to the Output File` controls whether translated `name` fields are written to the output file

### .xlsx
- Type 1: a normal two-column table. The first worksheet is read
  - The first column is the source text, and the second column is the translation
  - Rows where the second column has content that is different from the source text are treated as translated, and the translation is kept
```js
<Source text>,<Empty>
<Source text>,<Existing translation>
<Source text>,<Empty>
```
- Type 2: a table exported by the [WOLF official translation tool](https://silversecond.booth.pm/items/5151747). The header starts with `code` `flag` `type` `info` …
  - Column 6 is the source text, and column 7 is the translation
  - Only rows where the source cell has the tool's marker fill color are translated. Other rows are skipped
