## 📂 Supported Files

When you create a project or add files on the `Workbench`, you can select one file or a full folder (including subfolders).

### ✅ Supported Formats

| Type | Format | Notes |
|:---|:---|:---|
| Subtitles | `.srt` `.ass` `.ssa` `.vtt` `.lrc` | - |
| E-books | `.txt` `.pdf` `.epub` | - |
| Markdown | `.md` | - |
| `KV-JSON` game text | `.json` | Source: [[MTool](https://mtool.app)] [[SExtractor](https://github.com/satan53x/SExtractor)] |
| `Message-JSON` game text | `.json` | Source: [[SExtractor](https://github.com/satan53x/SExtractor)] [[VNTextPatch](https://github.com/arcusmaximus/VNTranslationTools)] |
| `Godot 4` game files | `.exe` or game directory | Guide: [[Best Practices for High-Quality Translation of Godot Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN)] |
| `RenPy` game text | `.rpy` | Guide: [[Best Practices for High-Quality Translation of RenPy Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)] |
| `Tyrano` game files | `.exe` or game directory | Guide: [[Best Practices for High-Quality Translation of Tyrano Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN)] |
| `WOLFRPG 3` game files | `.exe` or game directory | Guide: [[Best Practices for High-Quality Translation of WOLFRPG Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN)] |
| `RPGMAKER MV/MZ` game files | `.exe` or game directory | Guide: [[Best Practices for High-Quality Translation of RPGMAKER Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)] |
| `RPGMAKER XP/VX/VXAce` game files | `.exe` or game directory | Guide: [[Best Practices for High-Quality Translation of RPGMAKER Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)] |
| `.xlsx` game text | `.xlsx` | Source: [SExtractor](https://github.com/satan53x/SExtractor) [Translator++](https://dreamsavior.net/translator-plusplus) [WOLF Official Translation Tool](https://silversecond.booth.pm/items/5151747)　`👈 Support ending soon` |
| `.trans` project files | `.trans` | Source: [Translator++](https://dreamsavior.net/translator-plusplus)　`👈 Support ending soon` |

### 🧩 Other Formats

Games, subtitles, and e-books that are not in the table above are supported too, for example games made with `Unity`, `Kirikiri`, `Bakin`, `RealLive`, or `Escude`.

- Drag the files, folder, or game into `AGENT`. AGENT writes its own programs to extract and write back the text
- After the write-back is verified, AGENT saves the experience as a skill and uses it again for similar formats
- AGENT must generate the translation for these projects. Tell it `Help me generate all translations`

## 📌 What You Need to Know

**Existing translations are kept**
- In `KV-JSON` and normal `.xlsx` files, items that already have a translation different from the source are treated as translated

**Some content is not translated by default**
- `.trans`: items with `red` or `blue` tags in `T++`
- Tables from the `WOLF official translation tool`: rows that the tool did not mark for translation
- `RPGMAKER` games: notes, comments, plugin parameters, scripts, and more. See the related tutorial
- `Godot` games: text that the code uses for comparison or lookup, translation tables of languages that are not selected, and more. See the related tutorial

**PDF is AGENT only**
- When you click `Start Translation` on the `Workbench`, the app asks you to hand the task to AGENT
- AGENT lays out each original page again, so the output can have a different number of pages
- You can preview page by page on the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page

**Name fields**
- `name` fields in `Message-JSON` are also translated
- When translations are generated, entries with a translated name use it. Entries with an empty translated name keep the original name
- In some GalGames, names are linked to character images or voice files, and a translated name causes errors. In this case, clear the translated names of those entries on the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page, or ask AGENT to clear them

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
<summary>JSON: KV-JSON / Message-JSON</summary>

```json
// KV-JSON: MTool / SExtractor
{
    "<Source text>": "<Translation>",
    "<Source text>": "<Translation>"
}
```

```json
// Message-JSON: SExtractor / VNTextPatch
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
