## 🎯 What You Will Do

Translate an **`RPGMAKER`** game (`XP`, `VX`, `VX Ace`, `MV`, or `MZ`) in full sentences and write the translations back into the game folder—no runtime hook required.

---

## 🧰 Before You Start

- Completed the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] at least once
- Work on a clean **copy** of the game folder (not patched or injected with `MTool`)
- Standard encrypted or packed builds are supported; avoid mixing legacy `MTool` or `.trans` workflows with native projects

---

## 🚀 Steps

### 1. Create a Project

1. Open `AGENT` and click **`Create project`**
2. Drag the right input depending on the engine version:
   - **`MV` / `MZ`**: Drag the **game folder or `.exe`** (if multiple EVB-packed `.exe` files exist in the folder, **drag the exact `.exe` you run**)
   - **`XP` / `VX` / `VX Ace`**: Drag the **game folder** containing `Game.ini` and the RGSS archive (never select `.rgssad` or `.ini` alone; resolve duplicate archives if prompted)
3. Confirm `Project languages`, choose where to save the `.lg` file, and create the project

### 2. Translate with AGENT

After creation, `AGENT` pre-fills these four standard steps—press Enter to run them:

| Step | Action | Purpose |
| :---: | :--- | :--- |
| ① | `Extract terminology` | Keeps character, place, and item names consistent (verify character names and genders right after extraction) |
| ② | `Translate the full text` | Loads the `rpgmaker` skill automatically and translates full sentences |
| ③ | `Review the translation` | Checks control codes, escape sequences, and script safety |
| ④ | `Export translations` | Automatically exports the translated files once review finishes |

### 3. Apply Exported Translations

1. The workflow above exports automatically (to re-export after later edits, click **`Instructions`** → **`Export translations`** in `AGENT`)
2. Open `{project name}_Translated/{game folder name}/`
3. Copy all contents back into your game folder, overwriting existing files, then launch the game

### 4. Change Game Font (`MV / MZ` Only)

> 💡 Built-in font changing supports **`MV / MZ`** games only; for `XP / VX / VX Ace`, inspect `Game.ini` and system-installed fonts

- **Option 1 (Recommended)**: Click **`Instructions`** → **`Change game font`** in `AGENT` and send (defaults to the current project game and built-in app font; you can also specify a `.ttf` path)
- **Option 2 (Manual)**: For Chinese, download [[LGBaseFont_20261029.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261029.zip)] and extract `LGBaseFont.ttf` (use your own `.ttf` for other languages), then apply it under **`Toolbox`** → **`Change game font`**

---

## 🔧 Troubleshooting & FAQ

Send a screenshot directly to `AGENT` whenever something looks wrong in-game:

| Issue | What to Tell AGENT |
| :--- | :--- |
| Untranslated UI or menu | `This UI text is not translated, here is the screenshot, find it and translate it` |
| In-game script error | `The game shows an error, here is the screenshot, help me find the translations that cause it` |
| Boxes (`□□□`) instead of text | `The text in the game shows as boxes, here is the screenshot, how do I fix it` |

Repeat **Step 3** after fixes (and **Step 4** for `MV / MZ` if needed).

- **Still using Translator++ `.trans` files?**: Legacy `.trans` imports remain supported for existing projects, but dragging the clean game folder for native extraction gives much higher translation quality
