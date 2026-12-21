## 🎯 What This Guide Covers

Translate **`Godot`** (including **`ACTION GAME MAKER`** built on Godot 4) games with full sentence context and write translations back directly—no external runtime hook needed.

---

## 🧰 Before You Start

- Complete the [Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN) at least once
- Work on a clean backup copy of the game directory (avoid already-patched builds)
- Supports `Godot 4` exports (external `.pck` or embedded `.exe`) and `ACTION GAME MAKER`; `Godot 3` or earlier and encrypted `.pck` archives are not supported

---

## 🚀 Step-by-Step

### 1. Drag the Game In to Start a Project

1. In the startup **`Untitled`** project (or after clicking **`Create project`** in the sidebar), drag the **game folder or `.exe`** straight into the `AGENT` input box (do not pick a bare `.pck` file; a valid unpacked resource folder without `.exe` also works)
2. Confirm **`Source language`** and **`Target language`** at the bottom of the composer, then press Enter to auto-save the `.lg` project and begin
3. If the game uses multiple external `.pck` resource packs, confirm their override priority order when prompted

> ⚠️ After confirming the backup prompt, `.pck` archives are unpacked into the game directory so the game loads unpacked resources directly. In-game images, CGs, and media are skipped by default unless explicitly requested.

### 2. Let AGENT Translate & Review

The pre-filled workflow runs in order:

| Step | Stage | Purpose |
| :---: | :--- | :--- |
| 1 | `Extract terminology` | Keeps character, place, and item names consistent (verify main character names and genders after extraction) |
| 2 | `Translate full text` | Loads the `godot` skill and translates game text with full context |
| 3 | `Review translation` | Checks missing lines and control code integrity |
| 4 | `Export translations` | Exports the translated directory automatically after review |

### 3. Write Translations Back to the Game

1. Export runs automatically at the end of Step 2 (to re-export after manual tweaks, click **`Instructions`** → **`Export translations`** in `AGENT`)
2. Open `{project name}_Translated/{game folder}/`
3. Copy all contents back into your game directory, overwriting matching files, then launch the game

### 4. Change Game Font (If Glyphs Show as Squares)

- **Option 1 (Recommended)**: Click **`Instructions`** → **`Change game font`** in `AGENT` and send (uses the built-in app font and current project game by default, or pass a custom `.ttf` path)
- **Option 2 (Manual)**: Download [LGBaseFont_20261221.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261221.zip) and extract `LGBaseFont.ttf` (covers CJK, Latin, Cyrillic, Vietnamese, Arabic, Thai, and more; or use your own `.ttf`), then apply it under **`Treasure Box`** → **`Change game font`**

---

## 🔧 Troubleshooting & FAQ

If you see untranslated UI, broken buttons, or missing glyphs, send a screenshot directly to `AGENT`:

| Issue | What to Tell AGENT |
| :--- | :--- |
| Missing UI text | `This UI text is untranslated—here is a screenshot, please find and translate it` |
| Game error or broken option | `The game threw an error—here is a screenshot, please find the line causing it` |
| Missing glyphs / squares | `Text shows up as squares—here is a screenshot, please check how to fix it` |

After fixing, repeat **Step 3** (and **Step 4** if fonts were changed).

- **Content outside the native parser**: `C# / Mono` assemblies and GDExtension native libraries are not parsed; plain-text configs or custom `JSON` / `CSV` can be picked up by `AGENT`, while in-game image text requires explicit instruction
- **Multi-language games**: Only the selected default locale table is translated; switch back to the default language if another locale still shows original text
- **Why a button stops working after translation**: Some Godot scripts compare literal button labels in code—send a screenshot to `AGENT` to isolate and restore the key string
