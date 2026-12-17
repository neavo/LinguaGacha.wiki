## 🎯 What It Does

Hand **comics** (manga, western comics, black-and-white or color, horizontal, vertical, or rotated text) or **text-bearing images** (including transparent, translucent solid-color, or transparent-edge overlays) directly to `AGENT`. It handles text detection, lettering removal, color matching, batch translation, bubble- and angle-fitted typesetting, and full-page visual QA in one workflow.

| Item | Scope & Defaults |
| :--- | :--- |
| **Supported Formats** | Static images: `.png`, `.jpg`, `.jpeg`, `.webp`, `.bmp`, `.avif`, and single-frame `.gif` (animated images and vector graphics are not supported) |
| **Quality & Typesetting** | Preserves original format, clarity, and transparency, leaving untouched pages unchanged; matches source text colors with contrasting outlines and supports horizontal, vertical, and **auto-rotated angled text** |
| **Default Deliverables** | **`{project name}_Translated`** (translated images) + **`{project name}_Translated_Bilingual`** (full-resolution side-by-side original/translated renders), preserving folder structure |

> 💡 Drag standalone images or comic folders straight in; **images inside a game folder** are skipped by default in game projects—specify exact target files in chat if you want them translated.

### Sample Output

- **Bubble-Fitted Typesetting & Side-by-Side Comparison**: Adapts automatically to oval bubbles, rectangular boxes, angled signs, and unframed regions, matching source colors and cleanly erasing lettering even on full-color art

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/image.jpg" alt="Comic translation bubble-fitted typesetting and bilingual comparison sample" width="760">

---

## 🚀 Getting Started

### 1. Pick a Strong Vision-Capable `Main model`

Image and comic workflows perform full-page visual QA after rendering to catch leftover strokes, cramped bubbles, overflow, and background text choices, relying heavily on **`Main model`** vision quality:

- In [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN), assign a strong vision model such as **`Gemini`** as your **`Main model`**
- For large batches where you want lower text-translation cost, assign a dedicated **`Translation model`** under `AGENT` **`Submodels`**

### 2. Create a Project & Drag Images In

1. In the startup **`Untitled`** project (or after clicking **`Create project`** in the sidebar and selecting languages), drag your image files or comic folder directly into the `AGENT` input box
2. Verify **`Source language`** and **`Target language`** at the bottom of the composer, then press Enter to auto-save the `.lg` project and run the pre-filled workflow

### 3. First-Run Environment & Hardware Setup (Automatic, No CUDA Required)

- On the first image run, `AGENT` installs local dependencies and downloads roughly **`130 MB`** of lightweight recognition and lettering-removal models (resumable, reused across projects, and sharing OCR models with media tasks)
- **No CUDA required, automatic acceleration**: Uses WebGPU by default to prefer a discrete GPU or macOS hardware GPU and uses CPU otherwise; if GPU inference fails, it falls back automatically to CPU so the run completes smoothly (you can also ask `AGENT` to force CPU when troubleshooting)

### 4. Automated Recognition, Translation & Full-Page Visual QA

Everything runs automatically without manual box drawing:

1. **Batch scan & fast lettering removal**: Detects bubbles and text regions, removes original lettering, captures source colors, and estimates rotation angles for tilted text
2. **Smart handling of framed vs. unframed text**:
   - **Framed text (inside bubbles/boxes)**: Translated in bulk by default
   - **Unframed text (background text, SFX, decorative art, margin ads)**: Left untouched initially; during visual QA, `AGENT` inspects each full page and enables only dialogue, narration, key clues, or items you explicitly requested
3. **Render & bounded visual QA**: `AGENT` reviews full-page side-by-side renders in batches, fixing **hard defects** that hurt readability or accuracy (missed story text, translated ads, crammed connected bubbles, heavy residue, cramped tiny text). To avoid endless loops, standard automated QA runs at most **1 full-book pass + 1 targeted re-check**, without repeatedly re-typesetting minor subjective details

### 5. Export Deliverables

The pre-filled workflow exports automatically once QA completes. To export again after later adjustments, click **`Instructions`** → **`Export translations`**:

- **`{project name}_Translated`**: Clean translated images
- **`{project name}_Translated_Bilingual`**: Full-resolution side-by-side original/translated renders for quick review

---

## 📌 Tips & Targeted Polish

Standard automated QA handles most pages cleanly. If you want page-specific polish or local fixes, just tell `AGENT` the page number and spot (or send a screenshot), then export again:

| Issue | What to Tell `AGENT` |
| :--- | :--- |
| Background narration, SFX, or transparent UI text stayed untranslated | `Please also translate the background narration and SFX on page 3` |
| Margin ads or decorative art got erased by mistake | `Keep the margin text in the bottom-right of page 5 untouched` |
| Connected bubble text crammed into one side | `The double bubble in the top-right of page 8 is crammed on one side—split and re-typeset it` |
| Leftover strokes on complex color art or screentones | `There is leftover original text in the middle bubble on page 12—please clean it up` |
| A text area was completely missed | `The sign in the top-left of page 6 was missed—please add and translate it` |
| Tilted sign or bubble angle looks off | `The sign in the middle of page 9 is tilted at the wrong angle—please align it with the sign` |
| Font size, line breaks, or text color looks off | `Make the font smaller in the bottom-left bubble on page 4 and change its text color to white` |

- **Horizontal, vertical & punctuation**: Adapts automatically to bubble shapes, keeps vertical characters upright with proper vertical exclamation/question combinations—just write natural translations
- **Manual line tweaks**: You can also edit individual lines in [Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN), then return to `AGENT` and export again to re-render
