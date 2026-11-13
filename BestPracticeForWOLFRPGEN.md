## 🎯 Scope & Core Workflow

This page covers the pre-import preparation (unpacking and Ver3 upgrade) and engine-specific notes for **`WOLFRPG`** games.

For the full five-step workflow (backup → create project → translate with AGENT → export & apply → `Instructions - Change game font` → troubleshooting), see **[[General Game Translation Workflow & Font Guide](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGamesEN)]**.

---

## 🧰 Pre-Import Check: Unpacking & Ver3 Upgrade

Download `UberWolf_0.6.4.zip` and `WOLF_RPG_Editor3_Pro_3.732_ZH.zip` (or `_EN` for English UI) from [[WOLFRPG Toolkit](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF_RPG)].

Right-click `Game.exe` → `Properties` → `Details` and check **`File version`**:
- **Starts with `3`**: If an unpacked `Data` folder exists and no `.wolf` archives remain, proceed straight to project creation; if `.wolf` files still exist, run Step 1 first
- **Does not start with `3`**: Complete **Step 1 (Unpack)** and **Step 2 (Upgrade to Ver3)** below

### 1. Unpack `.wolf` Archives (Skip if `Data` Exists Without `.wolf`)

1. Extract and run `UberWolf.exe`
2. Drag `Game.exe` onto the top button and click process/unpack until the log finishes
3. **Delete or move away all `.wolf` archives (such as `Data.wolf`)** so the game reads the unpacked `Data` folder

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_01.jpg" alt="UberWolf unpacking data" width="600">

### 2. Upgrade to Ver3 (Only for Pre-Ver3 Games)

1. Extract `WOLF_RPG_Editor3_Pro` into the game root, overwriting existing files
2. Launch `EditorPro.exe`, run the data conversion option, and click **`No`** on the confirmation dialog
3. Close the editor when done and remove `Backup_Before_Ver3` and `Data\Backup_Before_Ver3`
4. **Launch the game with `GamePro.exe` from then on**

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_02.jpg" alt="EditorPro upgrade" width="600">

---

## 📦 Import & FAQ

- Drag the prepared **game root folder** (containing `Data`) into `Create project`
- `AGENT` loads the `wolfrpg` skill automatically
- Legacy Translator++ `.trans` files still import, but the native workflow above produces significantly cleaner full-sentence translations
