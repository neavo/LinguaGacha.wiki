## 📂 Supported Files

When you create a project or add files on the `Workbench`, you can select one file or a full folder (including subfolders).

### ✅ Supported Formats

| Type | Formats | Notes |
|:---|:---|:---|
| Subtitles | `.srt` `.ass` `.ssa` `.vtt` `.lrc` | Translates the lines and keeps timing and styles |
| E-books | `.txt` `.epub` | Translates all content |
| PDF | `.pdf` | AGENT only |
| Markdown | `.md` | Translates all content |
| Text exported by [RenPy](https://www.renpy.org) | `.rpy` | |
| JSON game text | `.json` | Supports text exported by [MTool](https://mtool.app), [SExtractor](https://github.com/satan53x/SExtractor), and [VNTextPatch](https://github.com/arcusmaximus/VNTranslationTools) |
| Text exported by [SExtractor](https://github.com/satan53x/SExtractor) | `.txt` | |
| [WOLF RPG](https://silversecond.com/WolfRPGEditor) games | Game folder | Supports `WOLF RPG 3`. See [[WOLF RPG Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN)] |
| [RPGMaker](https://www.rpgmakerweb.com) games | Game folder | Supports `XP` `VX` `VX Ace` `MV` `MZ`. See [[RPGMaker Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)] |

### ⏳ Formats to Be Discontinued

| Type | Formats | Notes |
|:---|:---|:---|
| XLSX game text | `.xlsx` | Supports text exported by [SExtractor](https://github.com/satan53x/SExtractor), [Translator++](https://dreamsavior.net/translator-plusplus), and the [WOLF official translation tool](https://silversecond.booth.pm/items/5151747)<br>For `SExtractor`, use `.txt` or `.json` instead. For `WOLF RPG`, import the game folder instead |
| [Translator++](https://dreamsavior.net/translator-plusplus) project files | `.trans` | |

> 💡 The `Supported File Formats` and `File Formats to Be Discontinued` lists in `Project Home` show the formats of your current version

## 📌 What You Need to Know

**Existing translations are kept**
- In `MTool` `.json` and normal `.xlsx` files, items that already have a translation different from the source are treated as translated

**Some content is not translated by default**
- `.trans`: items with `red` or `blue` tags in `T++`
- Tables from the `WOLF official translation tool`: rows that the tool did not mark for translation
- `RPGMaker` games: notes, comments, plugin parameters, scripts, and more. See the related tutorial

**PDF is AGENT only**
- The `Workbench` marks PDF files with `AGENT`
- AGENT lays out each original page again, so the output can have a different number of pages
- You can preview page by page on the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page

**Name fields**
- `name` fields in text exported by `SExtractor` or `VNTextPatch` are also translated
- In some GalGames, names are linked to character images or voice files, and a translated name causes errors. In this case, turn off `Write Translated Name Fields to the Output File` in `Expert Settings`

## 📄 Format Examples

`<Source text>` marks the content that is translated.

<details>
<summary>Subtitles: .srt / .ass / .ssa / .vtt / .lrc</summary>

```js
// .srt
1
00:00:08,120 --> 00:00:10,460
<Source text>
```

```js
// .ass .ssa
Dialogue: 0,0:00:08.12,0:00:10.46,Default,,0,0,0,,<Source text>
```

```js
// .vtt
WEBVTT

00:00:08.120 --> 00:00:10.460
<Source text>
```

```js
// .lrc
[ti:<Ignored>]
[00:08.12]<Source text>
```

</details>

<details>
<summary>RenPy: .rpy</summary>

```python
translate piglatin start_636ae3f5:
    # e "<Source text>"
    e "<Ignored>"

translate None strings:
    old "<Source text>"
    new "<Ignored>"
```

</details>

<details>
<summary>JSON: MTool / SExtractor / VNTextPatch</summary>

```json
// MTool
{
    "<Source text>": "<Translation>",
    "<Source text>": "<Translation>"
}
```

```json
// SExtractor / VNTextPatch
[
    { "name": "<Name>", "message": "<Source text>" },
    { "name": "<Name>", "message": "<Source text>" }
]
```

</details>

<details>
<summary>Tables: .xlsx</summary>

```js
// First column: source text. Second column: translation
<Source text>,<Empty>
<Source text>,<Existing translation>
```

</details>
