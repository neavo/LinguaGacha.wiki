## 🎯 What You Will Do

Translate a **`Tyrano` (`TyranoScript` / `TyranoBuilder`)** game in full sentences and write the translations back into the game folder—no runtime hook required.

---

## 🧰 Before You Start

- Completed the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] at least once
- Work on a clean **copy** of the game folder
- Supports packaged `.exe` builds containing `resources/app.asar`, as well as unpacked folders with `data` and `tyrano`
- Not supported: games with built-in language switch tables (`data/others/lang/`), or `.exe` builds that enforce strict `asar` integrity checks
- If an update patch is pending, launch the original game once first before creating the project

---

## 🚀 Steps

### 1. Create a Project

1. Open `AGENT` and click **`Create project`**
2. Drag the **game folder or `.exe`** into the dialog (never select `app.asar` or `.ks` directly)
3. Confirm `Project languages`, choose where to save the `.lg` file, and create the project

> ⚠️ After confirming the backup warning, `resources/app.asar` is unpacked to `resources/app` for packaged builds

### 2. Translate with AGENT

After creation, `AGENT` pre-fills these four standard steps—press Enter to run them:

| Step | Action | Purpose |
| :---: | :--- | :--- |
| ① | `Extract terminology` | Keeps character, place, and item names consistent (verify character names and genders right after extraction) |
| ② | `Translate the full text` | Loads the `tyrano` skill automatically and translates full sentences |
| ③ | `Review the translation` | Checks tags, macro calls, and script syntax |
| ④ | `Export translations` | Automatically exports the translated files once review finishes |

> 💡 **About speaker names**: `Tyrano` speaker labels are often coupled to character portraits and voice clips, so they stay untouched by default. To translate them safely, tell `AGENT`: `Translate the speaker names and update every reference to them`

### 3. Apply Exported Translations

1. The workflow above exports automatically (to re-export after later edits, click **`Instructions`** → **`Export translations`** in `AGENT`)
2. Open `{project name}_Translated/{game folder name}/`
3. Copy all contents back into your game folder, overwriting existing files, then launch the game

### 4. Change Game Font (If Text Shows as Boxes)

- **Option 1 (Recommended)**: Click **`Instructions`** → **`Change game font`** in `AGENT` and send (defaults to the current project game and built-in app font; you can also specify a `.ttf` path)
- **Option 2 (Manual)**: For Chinese, download [[LGBaseFont_20261029.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261029.zip)] and extract `LGBaseFont.ttf` (use your own `.ttf` for other languages), then apply it under **`Toolbox`** → **`Change game font`**

> 💡 Font changes apply to dialogue boxes, text layers, and choice buttons (not image text or custom plugin rendering), and stay intact across translation re-exports

---

## 🔧 Troubleshooting & FAQ

Send a screenshot directly to `AGENT` if text is missed, portraits/voices break, or an error appears:

| Issue | What to Tell AGENT |
| :--- | :--- |
| Untranslated UI or buttons | `This UI text is not translated, here is the screenshot, find it and translate it` |
| Error or broken portrait/voice | `The game shows an error, here is the screenshot, help me find the translations that cause it` |
| Boxes (`□□□`) instead of text | `The text in the game shows as boxes, here is the screenshot, how do I fix it` |

Repeat **Step 3** after `AGENT` fixes the affected lines.

- **Not automatically extracted**: Image text, Canvas/plugin-drawn text, files outside `data`, and runtime-concatenated variable strings
