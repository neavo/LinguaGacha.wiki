## 📦 Supported Inputs Overview

Formats supported by `LinguaGacha` fall into two categories:

- **Built-in direct formats**: Can be imported, translated, and exported via `AGENT`, direct `Workbench` batch translation, or [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN)
- **AGENT-handled formats**: Unpacked, recognized visually or by speech, and written back automatically through `AGENT`

### Built-In Direct Formats

| Category | Formats / Targets | How to Import & Notes |
| :--- | :--- | :--- |
| **Documents & E-books** | `.txt`, `.md`, `.epub` | Drag into `AGENT` or add under `Workbench` → `Files`; `.epub` preserves chapters, layout, and images |
| **Subtitles & Lyrics** | `.ass`, `.ssa`, `.srt`, `.vtt`, `.lrc` | Preserves timestamps and styling; exports both translated and bilingual subtitles |
| **Structured JSON** | `.json` (`MTool` / `SExtractor` / `VNTextPatch`) | Auto-detects KV-JSON and Message-JSON |
| **Native Game Engines** | `Godot` (incl. `ACTION GAME MAKER`), `RenPy` (full game folder), `Tyrano` (`TyranoScript` / `TyranoBuilder`), `WOLFRPG`, `RPGMAKER` (`XP` / `VX` / `VX Ace` / `MV` / `MZ`) | Drag the game folder (or `.exe` where supported); see engine guides: [Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN) · [RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN) · [Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN) · [WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN) · [RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN) |

### AGENT-Handled Formats (Drag Into `AGENT`)

| Category | Formats / Targets | Notes & Deliverables |
| :--- | :--- | :--- |
| **Images & Comics** | Static images: `.png`, `.jpg`, `.jpeg`, `.webp`, `.bmp`, `.avif`, and single-frame `.gif` (transparency supported; animated images excluded) | Multimodal cross-page sheet recognition (any language pair), background noise filtering, stroke-level erasing, horizontal/vertical/rotated typesetting, and full-page visual review (WebGPU accelerated, no CUDA required); delivers translated images and side-by-side bilingual renders. See [Manga & Image Best Practices](https://github.com/neavo/LinguaGacha/wiki/ImageEN) |
| **Audio & Video** | Common audio (incl. cover art / ASMR) and video (anime, dynamic comics, movies, etc.) | Local 12-language speech recognition (auto-detect by default) + on-screen text detection (no CUDA required) with automatic subtitle style normalization; delivers translated/bilingual `.ass`, plus a burned-in bilingual `.mp4` for audio-only files. See [Audio & Video Best Practices](https://github.com/neavo/LinguaGacha/wiki/MediaEN) |
| **Documents & Tables** | `.pdf`, `.xlsx` (incl. WOLF RPG exports), `Translator++` (`.trans` / `.tpp`), standalone `.rpy` scripts or `game/tl/<lang>/` folders | `.pdf` is translated visually in page batches and exported as a laid-out PDF (a strong vision **`Main model`** is recommended); `.xlsx` preserves workbook layout and styling; `Translator++` and standalone `.rpy` write back accurately |
| **Additional Game Engines** | `Unity` (incl. `Naninovel`), `Kirikiri` (`KAG` / `TJS`), `RPG Developer Bakin`, `SRPG Studio`, `LiveMaker`, `Escude`, `RealLive`, `YU-RIS`, `Selene`, `Artemis`, `Bruns` | Back up a clean game copy first and drag the full game folder into `AGENT` for unpacking, translation, and writeback with automatic font, cross-codepage encoding, and locale-free compatibility handling; some engines include an incremental patch archive, font mapping, or compatibility patch—place it into the game directory as instructed by `AGENT` |
| **Other Custom Formats** | Unlisted scripts, data tables, or mixed assets | Drag into `AGENT` so it can inspect the structure and build an extraction and writeback plan |

---

## 📌 Scope & Delivery Rules

- **In-game images and media are skipped by default**: Inside game folders or archives, images, CGs, UI textures, voice clips, and cutscenes are kept untouched unless you explicitly specify the files you want translated
- **Bilingual folder is created only when needed**: `{project name}_Translated_Bilingual` is created only if bilingual outputs exist (e.g., reading/novel `.txt`, `.epub`, subtitles/lyrics, comic side-by-side renders, bilingual `.ass`, and audio `.mp4`). Game files, non-reading `.txt` files (such as `README` or changelogs), `.md`, `.json`, `.pdf`, `.xlsx`, and `Translator++` projects produce translated-only outputs without an empty bilingual folder
- **Full RenPy games vs. standalone `.rpy`**: For a full game, dragging the complete game folder or `.exe` is still recommended; standalone `.rpy` scripts or existing `game/tl/<lang>/` folders can also be dropped directly into `AGENT`. See [RenPy Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)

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

- `.txt` and `.md` preserve paragraph structure and line breaks; `AGENT` includes bilingual copies for `.txt` only when it is standalone reading material (novels, articles, e-books)
- `.epub` writes translations back into chapter HTML while keeping layout and images
- `.pdf` is translated visually by `AGENT` and exported as a laid-out translated PDF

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
