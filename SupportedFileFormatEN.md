## 📦 Supported Inputs Overview

| Category | Formats / Targets | How to Import & Notes |
| :--- | :--- | :--- |
| **Images & Comics** | Static raster images: `.png` `.jpg` `.jpeg` `.webp` `.bmp` `.avif` and single-frame `.gif` (transparency supported; animated images excluded) | Drag straight into the `AGENT` input box (or an empty project); see [[Images & Comics Best Practices](https://github.com/neavo/LinguaGacha/wiki/ImageEN)] for translated and side-by-side bilingual renders |
| **Audio & Video** | Common audio (incl. cover art / ASMR) and video (anime, dynamic comics, movies, etc.) | Drag straight into the `AGENT` input box (or an empty project); see [[Audio & Video Best Practices](https://github.com/neavo/LinguaGacha/wiki/MediaEN)] |
| **Documents & E-books** | `.txt` `.md` `.pdf` `.epub` | Plain text and `.epub` work during project creation; drag `.pdf` straight into `AGENT` (supports page-by-page preview) |
| **Subtitles & Lyrics** | `.ass` `.ssa` `.lrc` `.srt` `.vtt` | Direct project creation, preserving timestamps and styles |
| **Structured JSON** | `.json` (`MTool` / `SExtractor` / `VNTextPatch`) | Direct project creation (KV-JSON & Message-JSON) |
| **Native Game Engines** | `Godot` (incl. `ACTION GAME MAKER`), `RenPy`, `Tyrano`, `WOLFRPG`, `RPGMAKER MV/MZ`, `RPGMAKER XP/VX/VX Ace` | Drag the game folder (or `.exe` where supported) for native parsing and writeback: [[Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN)] · [[RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)] · [[Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN)] · [[WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN)] · [[RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)] |
| **Other Formats** | Unlisted scripts, tables, or custom assets | Drag into an empty `AGENT` project so `AGENT` can inspect and extract them |

---

## ⚠️ Deprecated Formats

These formats remain readable for legacy compatibility, but are not recommended for new projects:

| Legacy Format | Former Use | Recommended Replacement |
| :--- | :--- | :--- |
| `.rpy` (loose scripts) | Old single-file RenPy workflow | Drag the **RenPy game folder or `.exe`**; see [[RenPy Guide](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)] |
| `.xlsx` | Translator++ spreadsheets | Use native game import or export to supported text / JSON |
| `.trans` | Translator++ project files | Use native `RPGMAKER` / `WOLFRPG` workflows instead |

---

## 📝 Text & JSON Examples

<details>
<summary>Subtitles: .srt / .vtt / .ass / .lrc</summary>

```srt
1
00:00:01,000 --> 00:00:03,000
Hello world
```

</details>

<details>
<summary>Documents & E-books: .txt / .md / .epub / .pdf</summary>

- `.txt` and `.md` preserve paragraph structure and line breaks
- `.epub` writes translations back into chapter HTML while keeping layout and images
- `.pdf` is processed via `AGENT` and supports side-by-side page checking in [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] (`Open preview`)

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
