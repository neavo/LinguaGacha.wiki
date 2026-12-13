## 🎯 What This Guide Covers

Translate **`RPGMAKER`** (`XP`, `VX`, `VX Ace`, `MV`, `MZ`) games with full sentence context and write translations back directly—no external runtime hook needed.

---

## 🧰 Before You Start

- Complete the [Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN) at least once
- Work on a clean backup copy of the game directory (avoid games modified by `MTool` or prior patches)
- Standard encrypted or packed game folders are supported; do not mix with fragmented `MTool` exports

---

## 🚀 Step-by-Step

### 1. Drag the Game In to Start a Project

1. In the startup **`Untitled`** project (or after clicking **`Create project`** in the sidebar), drag the game entry into the `AGENT` input box based on engine version:
   - **`MV` / `MZ`**: Drag the **game folder or `.exe`** (if multiple EVB-packed `.exe` files exist, **drag the exact `.exe` you actually launch**)
   - **`XP` / `VX` / `VX Ace`**: Drag the **game folder** containing `Game.ini` and the RGSS archive (do not select individual archive/config files; resolve conflicting archives first)
2. Confirm **`Source language`** and **`Target language`** at the bottom of the composer, then press Enter to auto-save the `.lg` project and begin

> 💡 In-game images and media are skipped by default; specify exact targets in chat if you want them translated.

### 2. Let AGENT Translate & Review

The pre-filled workflow runs in order:

| Step | Stage | Purpose |
| :---: | :--- | :--- |
| 1 | `Extract terminology` | Keeps character, place, and item names consistent (verify main character names and genders after extraction) |
| 2 | `Translate full text` | Loads the `rpgmaker` skill and translates game text with full context |
| 3 | `Review translation` | Checks control codes, escape sequences, and plugin parameters |
| 4 | `Export translations` | Exports the translated directory automatically after review |

### 3. Write Translations Back to the Game

1. Export runs automatically at the end of Step 2 (to re-export after edits, click **`Instructions`** → **`Export translations`** in `AGENT`)
2. Open `{project name}_Translated/{game folder}/`
3. Copy all contents back into your game directory, overwriting matching files, then launch the game

### 4. Change Game Font (`MV / MZ` Only)

> 💡 Built-in font replacement supports `MV` and `MZ` only; for `XP / VX / VX Ace`, check `Game.ini` and system font settings.

- **Option 1 (Recommended)**: Click **`Instructions`** → **`Change game font`** in `AGENT` and send (uses the built-in app font and current project game by default, or pass a custom `.ttf` path)
- **Option 2 (Manual)**: Download [LGBaseFont_20261214.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261214.zip) and extract `LGBaseFont.ttf` (covers CJK, Latin, Cyrillic, Vietnamese, Arabic, Thai, and more; or use your own `.ttf`), then apply it under **`Treasure Box`** → **`Change game font`**

---

## 🔧 Troubleshooting & FAQ

If you see untranslated UI, script errors, or missing glyphs, send a screenshot directly to `AGENT`:

| Issue | What to Tell AGENT |
| :--- | :--- |
| Missing UI or menu text | `This UI text is untranslated—here is a screenshot, please find and translate it` |
| Game script error | `The game threw an error—here is a screenshot, please find the line causing it` |
| Missing glyphs / squares | `Text shows up as squares—here is a screenshot, please check how to fix it` |

After fixing, repeat **Step 3** (and **Step 4** for `MV / MZ` if fonts changed).

- **About `Translator++` (`.trans` / `.tpp`) files**: Handled via a dedicated `AGENT` skill (just drag them into `AGENT`), though the native folder workflow above is still strongly recommended for better full-sentence context and stability
