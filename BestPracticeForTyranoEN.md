## 🎯 What This Guide Covers

Translate **`Tyrano` (TyranoScript / TyranoBuilder)** games with full sentence context and write translations back directly—no external runtime hook needed.

---

## 🧰 Before You Start

- Complete the [Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN) at least once
- Work on a clean backup copy of the game directory
- Supports `.exe` builds packed with `resources/app.asar` as well as loose builds containing `data` and `tyrano` folders
- Games with built-in multi-language tables (`data/others/lang/`) or `.exe` builds enforcing strict `asar` integrity checks are not supported
- If import warns about a pending patch, launch the original game once to finish applying the patch, then import again

---

## 🚀 Step-by-Step

### 1. Drag the Game In to Start a Project

1. In the startup **`Untitled`** project (or after clicking **`Create project`** in the sidebar), drag the **game folder or `.exe`** straight into the `AGENT` input box (do not pick `app.asar` or individual `.ks` files)
2. Confirm **`Source language`** and **`Target language`** at the bottom of the composer, then press Enter to auto-save the `.lg` project and begin

> ⚠️ After confirming the backup prompt, packed games expand `resources/app.asar` into `resources/app`. In-game images and media are skipped by default unless explicitly requested.

### 2. Let AGENT Translate & Review

The pre-filled workflow runs in order:

| Step | Stage | Purpose |
| :---: | :--- | :--- |
| 1 | `Extract terminology` | Keeps character, place, and item names consistent (verify main character names and genders after extraction) |
| 2 | `Translate full text` | Loads the `tyrano` skill and translates game text with full context |
| 3 | `Review translation` | Checks tags, macros, and syntax integrity |
| 4 | `Export translations` | Exports the translated directory automatically after review |

> 💡 **About character names**: Tyrano character names often bind directly to sprites and voice triggers (`chara_new`, `voconfig`), so they are not blindly translated. If you want display names translated safely, tell `AGENT`: `Please translate character display names while keeping sprite and voice references intact`.

### 3. Write Translations Back to the Game

1. Export runs automatically at the end of Step 2 (to re-export after edits, click **`Instructions`** → **`Export translations`** in `AGENT`)
2. Open `{project name}_Translated/{game folder}/`
3. Copy all contents back into your game directory, overwriting matching files, then launch the game

### 4. Change Game Font (If Glyphs Show as Squares)

- **Option 1 (Recommended)**: Click **`Instructions`** → **`Change game font`** in `AGENT` and send (uses the built-in app font and current project game by default, or pass a custom `.ttf` path)
- **Option 2 (Manual)**: Download [LGBaseFont_20261221.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261221.zip) and extract `LGBaseFont.ttf` (covers CJK, Latin, Cyrillic, Vietnamese, Arabic, Thai, and more; or use your own `.ttf`), then apply it under **`Treasure Box`** → **`Change game font`**

> 💡 Font changes apply to dialogue boxes, text layers, and choice buttons (not image text), and persist across later re-exports.

---

## 🔧 Troubleshooting & FAQ

If you see untranslated UI, broken sprites/voices, or script errors, send a screenshot directly to `AGENT`:

| Issue | What to Tell AGENT |
| :--- | :--- |
| Missing UI or button text | `This UI text is untranslated—here is a screenshot, please find and translate it` |
| Game error or sprite/voice issue | `The game threw an error—here is a screenshot, please find the line causing it` |
| Missing glyphs / squares | `Text shows up as squares—here is a screenshot, please check how to fix it` |

After fixing, repeat **Step 3**.

- **Skipped by default**: Image text (requires explicit instruction in chat), Canvas/plugin-drawn text, files outside `data`, and runtime-concatenated variable text
