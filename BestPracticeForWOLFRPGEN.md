## 🎯 What This Guide Covers

End-to-end guide for **`WOLFRPG`** games: unpacking, Ver3 upgrade, full-context translation, writeback, and font replacement.

---

## 🧰 Before You Start

- Complete the [Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN) at least once
- Work on a clean backup copy of the game directory (avoid games modified by `MTool` or prior patches)
- If the game is older than Ver3, download `UberWolf_0.6.4.zip` and `WOLF_RPG_Editor3_Pro_3.732_EN.zip` (or `_ZH`) from [WOLFRPG Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF_RPG)

> 🔍 **Check whether unpacking / upgrading is needed**: Right-click `Game.exe` → `Properties` → `Details` → **`File version`**:
> - **Starts with `3`**: If a loose `Data` folder exists and no `.wolf` files remain, jump straight to **Step 3**; if `.wolf` files still exist, run **Step 1** only
> - **Does not start with `3`**: Complete **Step 1** and **Step 2** in order

---

## 🚀 Step-by-Step

### 1. Unpack `.wolf` Archives (Skip if Loose `Data` Exists with No `.wolf`)

1. Extract and launch `UberWolf.exe`, drag `Game.exe` onto the top button, click **`Process/Unpack`**, and wait for `Done`
2. **Delete or move away `Data.wolf` and all other `.wolf` files** so the game stops loading old archives

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_01.jpg" alt="Unpack data" width="600">

### 2. Upgrade to Ver3 (Only Needed for Pre-Ver3 Games)

1. Extract `WOLF_RPG_Editor3_Pro` into the game root folder, overwriting files
2. Launch `EditorPro.exe`, run **`Convert (Data Conversion)`**, and pick **`No`** on the confirmation dialog
3. Close the editor and delete or move away `Backup_Before_Ver3` and `Data\Backup_Before_Ver3`
4. **Launch the game with `GamePro.exe` going forward**

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_02.jpg" alt="Upgrade engine" width="600">

### 3. Drag the Game In to Start a Project

1. In the startup **`Untitled`** project (or after clicking **`Create project`** in the sidebar), drag the prepared **game root folder** straight into the `AGENT` input box
2. Confirm **`Source language`** and **`Target language`** at the bottom of the composer, then press Enter to auto-save the `.lg` project and begin

> 💡 In-game images and media are skipped by default; specify exact targets in chat if you want them translated.

### 4. Let AGENT Translate & Review

The pre-filled workflow runs in order:

| Step | Stage | Purpose |
| :---: | :--- | :--- |
| 1 | `Extract terminology` | Keeps character, place, and item names consistent (verify main character names and genders after extraction) |
| 2 | `Translate full text` | Loads the `wolfrpg` skill and translates lines with full context (protecting database name lookups and asset paths) |
| 3 | `Review translation` | Checks control codes, text blocks, and syntax integrity |
| 4 | `Export translations` | Exports the translated directory automatically after review |

### 5. Write Translations Back to the Game

1. Export runs automatically at the end of Step 4 (to re-export after edits, click **`Instructions`** → **`Export translations`** in `AGENT`)
2. Open `{project name}_Translated/{game folder}/`
3. Copy all contents back into your game directory, overwriting matching files, then launch the game

### 6. Change Game Font (If Glyphs Show as Squares)

- **Option 1 (Recommended)**: Click **`Instructions`** → **`Change game font`** in `AGENT` and send (uses the built-in app font and current project game by default, or pass a custom `.ttf` path)
- **Option 2 (Manual)**: Download [LGBaseFont_20261221.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261221.zip) and extract `LGBaseFont.ttf` (covers CJK, Latin, Cyrillic, Vietnamese, Arabic, Thai, and more; or use your own `.ttf`), then apply it under **`Treasure Box`** → **`Change game font`**

---

## 🔧 Troubleshooting & FAQ

- **Errors, untranslated lines, or missing glyphs**: Send a screenshot straight to `AGENT` to diagnose and fix, then repeat **Step 5** (and **Step 6** if fonts changed)
- **About `Translator++` (`.trans` / `.tpp`) and `.xlsx` exports**: Both are now handled via dedicated `AGENT` skills (just drag them into `AGENT`), but the native folder workflow above is still strongly recommended for `WOLFRPG` to preserve full sentence context and database reference safety
