## 🎯 What You Will Do

Translate a **`RenPy`** game in full sentences and write the translations back into the game folder—no runtime hook required.

---

## 🧰 Before You Start

- Completed the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] at least once
- Work on a clean **copy** of the game folder (not patched or injected with `MTool`)
- Folder structure usually contains `game`, `renpy`, and `lib`; `.rpa` archives are supported, while protected extensions like `.rpe` and `.rpi` are not
- If the app reports missing compiled scripts, launch the unmodified game once to generate `.rpyc` files, then create the project again

> ⚠️ Loose `.rpy` file selection is deprecated—always drag the **game folder or `.exe`**

---

## 🚀 Steps

### 1. Create a Project

1. Open `AGENT` and click **`Create project`**
2. Drag the **game folder, `game` folder, or `.exe`** into the dialog (never select `.rpa` or `.rpy` directly)
3. Confirm `Project languages`, choose where to save the `.lg` file, and create the project

> ⚠️ After confirming the backup warning, `.rpa` archives are unpacked and compiled scripts are prepared automatically

### 2. Translate with AGENT

After creation, `AGENT` pre-fills these four standard steps—press Enter to run them:

| Step | Action | Purpose |
| :---: | :--- | :--- |
| ① | `Extract terminology` | Keeps character, place, and item names consistent (verify character names and genders right after extraction) |
| ② | `Translate the full text` | Loads the `renpy` skill automatically and translates full sentences |
| ③ | `Review the translation` | Checks variables, tags, and common script breaks |
| ④ | `Export translations` | Automatically exports the translated files once review finishes |

### 3. Apply Exported Translations

1. The workflow above exports automatically (to re-export after later edits, click **`Instructions`** → **`Export translations`** in `AGENT`)
2. Open `{project name}_Translated/{game folder name}/`
3. Copy all contents back into your game folder, overwriting existing files

### 4. Change Game Font (Strongly Recommended)

Most `RenPy` default fonts lack localized glyphs (such as CJK) and show boxes (`□□□`) or broken line wraps without a font swap:

- **Option 1 (Recommended)**: Click **`Instructions`** → **`Change game font`** in `AGENT` and send (defaults to the current project game and built-in app font; you can also specify a `.ttf` path)
- **Option 2 (Manual)**: For Chinese, download [[LGBaseFont_20261029.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261029.zip)] and extract `LGBaseFont.ttf` (use your own `.ttf` for other languages), then apply it under **`Toolbox`** → **`Change game font`**

---

## 🔧 Troubleshooting & FAQ

Send a screenshot directly to `AGENT` whenever you spot missing text or errors in-game:

| Issue | What to Tell AGENT |
| :--- | :--- |
| Untranslated UI or menu text | `This UI text is not translated, here is the screenshot, find it and translate it` |
| In-game traceback error | `The game shows an error, here is the screenshot, help me find the translations that cause it` |
| Boxes (`□□□`) instead of text | `The text in the game shows as boxes, here is the screenshot, how do I fix it` |

Repeat **Step 3** after fixes (and **Step 4** if needed).

- **Multi-language games**: Only the base source language is translated; switch back to the default language in-game if another locale is active
- **Do I still need LinguaGacha after translation?**: No—translations and font updates are already embedded in the game files
