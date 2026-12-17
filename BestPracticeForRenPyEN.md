## 🎯 What This Guide Covers

Translate **`RenPy`** engine games with full sentence context and export ready-to-play deliverables (supporting both **overwrite packages** and **standalone `tl` language packs**)—no runtime hook required.

---

## 🧰 Before You Start

- Complete the [Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN) at least once
- Work on a clean backup copy of the game directory (avoid games modified by `MTool` or prior patches)
- Typical layout includes `game`, `renpy`, and `lib` folders; `.rpa` archives are supported, while encrypted `.rpe`/`.rpi` extensions are not
- If import reports missing compiled scripts, launch the original game once so it generates `.rpyc` files, then import again

> 💡 For a full game, dragging the **complete game folder or `.exe`** is recommended. If you only have standalone `.rpy` scripts or an existing `game/tl/<lang>/` folder, you can drag those straight into `AGENT` as well.

---

## 🚀 Step-by-Step

### 1. Create a Project & Drag the Game In

1. In the startup **`Untitled`** project (or after clicking **`Create project`** in the sidebar and selecting languages), drag the **game folder, `game` folder, or `.exe`** straight into the `AGENT` input box
2. Confirm **`Source language`** and **`Target language`** at the bottom of the composer, then press Enter to auto-save the `.lg` project and begin
3. If untranslated empty `game/tl/` skeletons are detected, `AGENT` asks whether to import as a native RenPy game (recommended) or import the existing `tl` directory

> ⚠️ After you confirm the backup prompt, native import automatically extracts `.rpa` archives and parses compiled scripts. Images, CGs, and voice files inside the game folder are skipped by default unless you explicitly ask to translate them.

### 2. Let `AGENT` Translate & Review

The pre-filled workflow runs through four stages in order:

| Step | Stage | Purpose |
| :---: | :--- | :--- |
| 1 | `Extract terminology` | Keeps character, place, and item names consistent (check main character names and genders after extraction) |
| 2 | `Translate full text` | Loads the `renpy` skill and translates lines with engine rules |
| 3 | `Review translation` | Catches broken control tags, interpolations, and syntax issues |
| 4 | `Export translations` | Exports deliverables using your chosen delivery mode |

### 3. Choose an Export Mode & Apply to the Game

`AGENT` supports two offline delivery modes (if unspecified, it asks which one you prefer):

| Export Mode | Behavior & Installation |
| :--- | :--- |
| **Overwrite package (Default)** | Updates game scripts directly for the broadest coverage; copy everything from `{project name}_Translated/{game folder}/` back into your prepared game directory |
| **Standalone `tl` language pack** | Generates a clean `game/tl/<language>/` pack and automatically wires up dynamic UI text that standard packs often miss; **no unpacking of the original game needed**—drop it into `game/` to install, delete to remove |

### 4. Game Fonts (Auto-Applied for 8 Target Languages)

- When the target language is **Simplified Chinese, Traditional Chinese, Japanese, Korean, Russian, Arabic, Thai, or Vietnamese**, both export modes **automatically bundle and configure built-in multilingual Regular & Bold fonts** (plus proper Unicode line wrapping for CJK)—manual font patching is usually unnecessary
- If you want a custom `.ttf` font or are translating into another language:
  - **Option 1 (Recommended)**: Click **`Instructions`** → **`Change game font`** in `AGENT` and provide your custom `.ttf` path
  - **Option 2 (Manual)**: Open **`Treasure Box`** → **`Change game font`** in the sidebar and drop the game folder and `.ttf` file (the built-in multilingual font is also downloadable from [LGBaseFont_20261214.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261214.zip))

---

## 🔧 Troubleshooting & FAQ

If you see untranslated UI, script errors, or missing glyphs, send a screenshot directly to `AGENT`:

| Issue | What to Tell `AGENT` |
| :--- | :--- |
| Missing UI or menu text | `This UI text is still untranslated—here is a screenshot, please find and translate it` |
| Game script error | `The game threw an error—here is a screenshot, please find the line causing it` |
| Missing glyphs / squares | `Text shows up as squares—here is a screenshot, please check what is wrong` |

After fixing, re-run **`Export translations`** and overwrite the game files.

- **Multi-language games**: Translates the base language; if the game was switched to another language and still shows original text, switch back to the default language (or choose your installed `tl` language for standalone packs)
- **Does `LinguaGacha` need to stay open while playing?**: No—translations and fonts are written directly into the game directory
