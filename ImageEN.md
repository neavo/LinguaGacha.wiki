## 🎯 What It Does

Drop **comics** (manga, western comics, webtoons, black-and-white or full-color, horizontal, vertical, or angled text) or **text-bearing images** (including transparent and translucent overlays) straight into `AGENT`. It runs layout scanning, page-aware multimodal recognition + pre-translation, lettering removal, color matching, bubble-fitted typesetting, and **parallel subagent visual QA** end to end.

| Item | Scope & Defaults |
| :--- | :--- |
| **Supported Formats** | Static images: `.png`, `.jpg`, `.jpeg`, `.webp`, `.bmp`, `.avif`, and single-frame `.gif` (animated images and vector graphics are not supported) |
| **Recognition & Languages** | Combines full-page visual context with sharp region crops for one-step multimodal recognition and pre-translation across **any language pair** (no local OCR required) |
| **Quality & Typesetting** | Preserves original format, resolution, and transparency, passing untouched pages through intact; matches source text colors with high-contrast outlines and supports horizontal, vertical, and **auto-rotated angled lettering** |
| **Default Deliverables** | **`{project name}_Translated`** (translated images) + **`{project name}_Translated_Bilingual`** (full-resolution side-by-side original/translated renders), preserving folder hierarchy |

> 💡 Drag standalone images or entire comic folders straight in; **images inside a game folder** are skipped by default in game projects—name specific files in chat if you want them translated.

### Sample Output

- **Bubble-Fitted Typesetting & Side-by-Side Comparison**: Adapts to oval bubbles, boxes, connected bubbles, angled signs, and unframed narration while cleanly removing source lettering even over complex color art

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/image.jpg" alt="Comic translation bubble-fitted typesetting and bilingual comparison sample" width="760">

---

## 🚀 Getting Started

### 1. Pick a Strong Vision Model

Both **multimodal recognition + pre-translation** and **subagent full-page visual QA** rely heavily on visual understanding:

- In [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN), choose a strong vision model from the **`GPT`** or **`Gemini`** series as your **`Main model`**
- Leaving **`Translation model`** on **`Follow main model`** works out of the box; if you assign a separate **`Translation model`**:
  - Pick one that supports image input (other text-only channels will stop and ask you to switch)
  - `SakuraLLM` / `Hy-MT3` / `Index-Translate` automatically fall back to **`Main model`** for recognition

### 2. Create a Project & Drop Images In

1. On the `AGENT` page of an **`Untitled`** project (or after clicking **`Create project`** and choosing languages), drag your images or comic folder into the input box
2. Verify **`Source language`** and **`Target language`** in the bottom bar (keeping **`Source language`** at **`ALL`** works for any language)
3. Mention reading direction (manga defaults to right-to-left; webtoons and western comics use left-to-right) or double-page spreads if needed
4. Press Enter to save the `.lg` project and start the workflow (or batch-run headlessly with `translate` in [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN))

### 3. First-Run Environment & Hardware Setup (Automatic, No CUDA Needed)

- On first use, `AGENT` automatically prepares local dependencies and downloads roughly **`108 MB`** of lightweight detection and erasing models (resumable, shared across projects, and sharing detection weights with audio/video tasks)
- **Automatic GPU acceleration & seamless CPU fallback**: Uses WebGPU by default to prefer a discrete GPU or macOS hardware GPU and uses CPU otherwise; if WebGPU errors or crashes, it automatically retries on CPU with no CUDA setup or driver tweaking required (you can also ask `AGENT` to force CPU for troubleshooting)

### 4. Automated Recognition, Typesetting & Parallel Subagent Visual QA

Everything runs end to end without manual box drawing:

```mermaid
flowchart LR
  Scan("Scan layout & bubbles") --> Recog("Concurrent multimodal recognition & pre-translation")
  Recog --> Pack("Align terms, erase & typeset")
  Pack --> QA("Parallel subagent full-book visual QA")
  QA --> Deliver(["Consolidate fixes & export"])
```

| Stage | What Happens Automatically |
| :--- | :--- |
| **Scan & concurrent pre-translation** | Detects bubbles, unframed text, and tilt angles, transcribes and pre-translates regions concurrently with full-page context, and aligns proper nouns, forms of address, and punctuation across pages |
| **Framed vs. unframed routing** | Filters out artwork false positives; **framed text** is enabled and typeset immediately, while **unframed text** stores its pre-translation and keeps the original art until visual QA inspects the page |
| **Erase & bubble-fitted layout** | Erases source lettering and reconstructs background fills (using stroke-level erase on unframed text to protect nearby line art), partitions connected bubbles, matches text colors, and typesets in reading order |
| **Parallel subagent visual QA** | Dispatches **`Subagents`** across page shards in parallel to inspect side-by-side renders (capped at **1 full-book pass + at most 1 targeted re-check**):<br>• Enables story-relevant unframed text (narration, chapter titles, notes, messages) while leaving SFX, background signage, and margin ads untouched<br>• Fixes uneven connected-bubble splits, crowding, leftover strokes, or low-contrast colors |

### 5. Collect Deliverables

Deliverables export automatically once QA finishes; to export again after edits, click **`Instructions`** → **`Export translations`**:

- **`{project name}_Translated`**: Final single-language translated images
- **`{project name}_Translated_Bilingual`**: Full-resolution side-by-side original/translated comparisons for quick review

---

## 📌 How to Ask for Targeted Polish

To keep full-book runs fast and clean, automated QA leaves SFX and decorative background lettering untouched and does not hand-draw polygons for rare detection misses. For page-specific polish, tell `AGENT` the page number and area (or attach a screenshot), then re-export:

| What You Want to Adjust | What to Tell `AGENT` |
| :--- | :--- |
| Translate SFX or background signage too | `Please also translate the background SFX and sign on page 3` |
| Restore margin ads or decorative text to original | `Do not translate the margin text at the bottom-right of page 5—restore the original art` |
| Re-split or rebalance a connected bubble | `The lines in the connected bubble at the top-right of page 8 are split unevenly—re-split and typeset it` |
| Clean up leftover strokes over complex art | `There is leftover source text in the middle bubble on page 12—please clean it up` |
| Add a missed stylized title or small sign | `The text on the top-left sign on page 6 was missed—please add and translate it` |
| Tweak tilt angle, font size, or text color | `Straighten the sign angle at the bottom-left of page 4, make the font smaller, and set the text color to white` |

- **Vertical text & punctuation**: Vertical lettering stays upright and automatically combines consecutive `!`/`?` marks horizontally—just write natural translations
- **Quick text edits**: You can also edit lines directly in **`Workbench`** → [Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN), then ask `AGENT` to export again
