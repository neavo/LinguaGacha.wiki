## 📦 Supported Formats Overview

Every format supported by `LinguaGacha` can be imported, translated, reviewed, and exported end to end through desktop **`AGENT`** or [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN) (unattended `AGENT`). Formats fall into two groups:

- **Built-in direct formats**: Parsed and written back natively—besides `AGENT`, they can also be imported, batch-translated, and exported directly from **`Workbench`** without invoking `AGENT`
- **`AGENT`-handled formats**: Unpacked, recognized visually or by speech, and written back by `AGENT` (skipped by direct Workbench export)

### Built-In Direct Formats

| Category | Formats / Targets | Notes & Guides |
| :--- | :--- | :--- |
| **Documents & E-books** | `.txt`, `.md`, `.epub` | Preserves paragraphs and chapter structure; `.epub` keeps layout and images intact |
| **Subtitles & Lyrics** | `.ass`, `.ssa`, `.srt`, `.vtt`, `.lrc` | Preserves timestamps and styles; exports translated and bilingual files |
| **Structured JSON** | `.json` (`MTool` / `SExtractor` / `VNTextPatch`) | Auto-detects KV-JSON and Message-JSON |
| **Native Game Engines** | `Godot` (incl. `ACTION GAME MAKER`), `RenPy` (full game folder), `Tyrano` (`TyranoScript` / `TyranoBuilder`), `WOLFRPG`, `RPGMAKER` (`XP` / `VX` / `VX Ace` / `MV` / `MZ`) | Drop the game folder (or `.exe` where supported)<br>Engine guides: [Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN) · [RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN) · [Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN) · [WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN) · [RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN) |

### `AGENT`-Handled Formats

| Category | Formats / Targets | Workflow & Default Deliverables |
| :--- | :--- | :--- |
| **Images & Comics** | Static images: `.png`, `.jpg`, `.jpeg`, `.webp`, `.bmp`, `.avif`, and single-frame `.gif` (transparency supported; animated images excluded) | • Full-page-aware concurrent recognition & pre-translation (any language pair), stroke-level erasing, horizontal/vertical/angled typesetting, and parallel **`Subagents`** visual QA (WebGPU accelerated, no CUDA needed)<br>• Delivers translated images and side-by-side bilingual renders; see [Manga & Image Best Practices](https://github.com/neavo/LinguaGacha/wiki/ImageEN) |
| **Audio & Video** | Common audio (incl. cover art / ASMR) and video (anime, dynamic comics, movies, etc.) | • Local 12-language speech recognition (auto-detect by default) + video text detection (no CUDA needed) with normalized subtitle styling<br>• Delivers translated/bilingual `.ass`, plus a burned-in bilingual `.mp4` for audio-only files; see [Audio & Video Best Practices](https://github.com/neavo/LinguaGacha/wiki/MediaEN) |
| **Documents & Tables** | `.pdf`, `.xlsx` (incl. WOLF RPG exports), `Translator++` (`.trans` / `.tpp`), standalone `.rpy` scripts or `game/tl/<lang>/` folders | • `.pdf`: Concurrent page-visual recognition & pre-translation, followed by parallel **`Subagents`** visual QA on figures, tables, and formulas to export a laid-out `PDF` (`GPT` / `Gemini` or another strong vision model recommended)<br>• `.xlsx`: Preserves workbook layout and styles; `Translator++` and standalone `.rpy` write back in place |
| **Additional Game Engines** | `Unity` (incl. `Naninovel`), `Kirikiri` (`KAG` / `TJS`), `RPG Developer Bakin`, `SRPG Studio`, `LiveMaker`, `Escude`, `RealLive`, `YU-RIS`, `Selene`, `Artemis`, `Bruns` | • Back up a clean copy first and pass the full game folder to `AGENT` for unpacking, translation, and writeback<br>• Automatically handles fonts, cross-codepage encodings, and locale-free compatibility patches |
| **Other Custom Formats** | Unlisted scripts, data tables, or mixed archives | Hand them to `AGENT` to inspect the format and build an extraction and writeback workflow |

---

## 📌 Scope & Delivery Rules

- **In-game images and media stay untouched by default**: In game projects, images, CGs, UI textures, voice clips, and cutscenes inside folders or archives are skipped unless you explicitly name the target files in chat
- **Bilingual folders are created on demand**:
  - `{project name}_Translated_Bilingual` is created only when bilingual deliverables exist (standalone reading/novel `.txt`, `.epub`, subtitles/lyrics, side-by-side comic renders, bilingual `.ass`, and audio `.mp4`)
  - Games, non-reading `.txt` files (`README`, changelogs), `.md`, `.json`, `.pdf`, `.xlsx`, and `Translator++` produce translated-only outputs without an empty folder
- **Full `RenPy` games vs. standalone `.rpy`**: For complete games, drop the full game folder or `.exe`; if you only have standalone `.rpy` scripts or an existing `game/tl/<lang>/` folder, drop them into `AGENT`. See [RenPy Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)

---

## 📝 Text & JSON Examples

<details>
<summary>Subtitles & Lyrics: .srt / .vtt / .ass / .ssa / .lrc</summary>

```srt
1
00:00:01,000 --> 00:00:03,000
Hello world
```

</details>

<details>
<summary>Documents & E-books: .txt / .md / .epub / .pdf</summary>

- `.txt` and `.md` preserve paragraphs and line breaks; `AGENT` outputs bilingual copies for `.txt` only when translating standalone reading material (novels, articles, stories)
- `.epub` writes translations back into chapter HTML while preserving layout and illustrations
- `.pdf` runs concurrent page-visual pre-translation and parallel subagent layout QA to output a laid-out translated `PDF`

</details>

<details>
<summary>JSON: KV-JSON (MTool / SExtractor) & Message-JSON (SExtractor / VNTextPatch)</summary>

```json
// KV-JSON: MTool / SExtractor
{
    "<Source text>": "<Translation>",
    "<Source text 2>": "<Translation 2>"
}
```

```json
// Message-JSON: SExtractor / VNTextPatch
[
    { "name": "<Name>", "message": "<Source text>" },
    { "name": "<Name>", "message": "<Source text 2>" }
]
```

</details>
