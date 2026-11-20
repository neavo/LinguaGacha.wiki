## 🎯 What You Will Do

Translate a **`Godot`** game (or an **`ACTION GAME MAKER`** game built on Godot 4) in full sentences and write the translations back into the game folder—no runtime hook required.

---

## 🧰 Before You Start

- Completed the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] at least once
- Work on a clean **copy** of the game folder that has not been patched beforehand
- Supports `Godot 4` builds (external or embedded `.pck`) and `ACTION GAME MAKER`; `Godot 3` and earlier or encrypted `.pck` archives are not supported

---

## 🚀 Steps

### 1. Create a Project

1. Open `AGENT` and click **`Create project`**
2. Drag the **game folder or `.exe`** into the dialog (never select `.pck` directly; valid extracted resource folders without `.exe` also work—pick the right directory if multiple carriers exist)
3. Confirm `Project languages`, choose where to save the `.lg` file, and create the project

> ⚠️ After confirming the backup warning, `.pck` assets are unpacked into the game folder so the game loads loose resources directly

### 2. Translate with AGENT

After creation, `AGENT` pre-fills these four standard steps—press Enter to run them:

| Step | Action | Purpose |
| :---: | :--- | :--- |
| ① | `Extract terminology` | Keeps character, place, and item names consistent (verify character names and genders right after extraction) |
| ② | `Translate the full text` | Loads the `godot` skill automatically and translates full sentences |
| ③ | `Review the translation` | Checks syntax, placeholders, and formatting issues |
| ④ | `Export translations` | Automatically exports the translated files once review finishes |

### 3. Apply Exported Translations

1. The workflow above exports automatically (to re-export after later edits, click **`Instructions`** → **`Export translations`** in `AGENT`)
2. Open `{project name}_Translated/{game folder name}/`
3. Copy all contents back into your game folder, overwriting existing files, then launch the game

### 4. Change Game Font (If Text Shows as Boxes)

- **Option 1 (Recommended)**: Click **`Instructions`** → **`Change game font`** in `AGENT` and send (defaults to the current project game and built-in app font; you can also provide a custom `.ttf` path)
- **Option 2 (Manual)**: For Chinese, download [[LGBaseFont_20261029.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261029.zip)] and extract `LGBaseFont.ttf` (use your own `.ttf` for other languages), then apply it under **`Toolbox`** → **`Change game font`**

---

## 🔧 Troubleshooting & FAQ

Send a screenshot directly to `AGENT` if anything breaks or stays untranslated:

| Issue | What to Tell AGENT |
| :--- | :--- |
| Untranslated UI or labels | `This UI text is not translated, here is the screenshot, find it and translate it` |
| Error or broken button | `The game shows an error, here is the screenshot, help me find the translations that cause it` |
| Boxes (`□□□`) instead of text | `The text in the game shows as boxes, here is the screenshot, how do I fix it` |

Repeat **Step 3** after fixes (and **Step 4** if font changes were affected).

- **Not automatically extracted**: `C# / Mono` scripts, GDExtension binaries, plain-text `.tscn` / `.tres`, custom `JSON` / `CSV` files, and image text (`AGENT` can still extract plain-text custom files on request)
- **Multi-language games**: Only the default working language is translated; switch back to the default language in-game if another locale shows original text
- **Why did a translated button break?**: Godot scripts sometimes compare button strings literally in code—send a screenshot to `AGENT` so it can locate and fix the exact line
