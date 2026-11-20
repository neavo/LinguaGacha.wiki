## 🎯 What You Will Do

Complete pre-import unpacking, Ver3 upgrade, full-sentence translation, writeback, and font replacement for a **`WOLFRPG`** game.

---

## 🧰 Before You Start

- Completed the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] at least once
- Work on a clean **copy** of the game folder (not patched or injected with `MTool`)
- For pre-Ver3 games, download `UberWolf_0.6.4.zip` and `WOLF_RPG_Editor3_Pro_3.732_ZH.zip` (or `_EN` for English UI) from [[WOLFRPG Toolkit](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF_RPG)]

> 🔍 **Check if unpacking or upgrading is needed**: Right-click `Game.exe` → `Properties` → `Details` → **`File version`**:
> - **Starts with `3`**: If an unpacked `Data` folder already exists without `.wolf` archives, skip straight to **Step 3 (Create a Project)**; if `.wolf` files remain, run **Step 1** first
> - **Does not start with `3`**: Complete **Step 1** and **Step 2** in order

---

## 🚀 Steps

### 1. Unpack `.wolf` Archives (Skip if `Data` Exists Without `.wolf`)

1. Extract and run `UberWolf.exe`, drag `Game.exe` onto the top button, and run unpack until complete
2. **Delete or move away `Data.wolf` and all other `.wolf` archives** so the game loads the unpacked `Data` folder

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_01.jpg" alt="UberWolf unpacking data" width="600">

### 2. Upgrade to Ver3 (Only for Pre-Ver3 Games)

1. Extract `WOLF_RPG_Editor3_Pro` into the game root, overwriting existing files
2. Open `EditorPro.exe`, run the data conversion command, and select **`No`** on the confirmation dialog
3. Close the editor and remove `Backup_Before_Ver3` and `Data\Backup_Before_Ver3`
4. **Launch the game using `GamePro.exe` from then on**

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_02.jpg" alt="EditorPro upgrade" width="600">

### 3. Create a Project

1. Open `AGENT` and click **`Create project`**
2. Drag the prepared **game root folder** into the dialog
3. Confirm `Project languages`, choose where to save the `.lg` file, and create the project

### 4. Translate with AGENT

After creation, `AGENT` pre-fills these four standard steps—press Enter to run them:

| Step | Action | Purpose |
| :---: | :--- | :--- |
| ① | `Extract terminology` | Keeps character, place, and item names consistent (verify character names and genders right after extraction) |
| ② | `Translate the full text` | Loads the `wolfrpg` skill automatically and translates full sentences |
| ③ | `Review the translation` | Checks control codes, text blocks, and syntax issues |
| ④ | `Export translations` | Automatically exports the translated files once review finishes |

### 5. Apply Exported Translations

1. The workflow above exports automatically (to re-export after later edits, click **`Instructions`** → **`Export translations`** in `AGENT`)
2. Open `{project name}_Translated/{game folder name}/`
3. Copy all contents back into your game folder, overwriting existing files, then launch the game

### 6. Change Game Font (If Text Shows as Boxes)

- **Option 1 (Recommended)**: Click **`Instructions`** → **`Change game font`** in `AGENT` and send (defaults to the current project game and built-in app font; you can also specify a `.ttf` path)
- **Option 2 (Manual)**: For Chinese, download [[LGBaseFont_20261029.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261029.zip)] and extract `LGBaseFont.ttf` (use your own `.ttf` for other languages), then apply it under **`Toolbox`** → **`Change game font`**

---

## 🔧 Troubleshooting & FAQ

- **Untranslated text, errors, or boxes (`□□□`)**: Send a screenshot directly to `AGENT`, then repeat **Step 5** (and **Step 6** if font updates are needed)
- **Legacy `.trans` files**: Still supported for compatibility, though the native workflow above produces far better full-sentence translations
