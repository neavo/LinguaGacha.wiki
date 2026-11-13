## 🎯 Core Workflow

LinguaGacha includes built-in native parsers for major visual novel and RPG engines. It reads compiled scripts or archives directly and translates full sentences without injection tools. All supported engines follow this shared workflow:

```mermaid
flowchart LR
  A(["Back up clean game"]) --> B("Create project")
  B --> C("Translate & review with AGENT")
  C --> D("Export translations & overwrite game")
  D --> E(["Change game font"])
```

> 💡 Check your specific engine guide before starting for prerequisites and engine-specific notes:
> - [[Godot / ACTION GAME MAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN)]
> - [[RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)]
> - [[Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN)]
> - [[WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN)]
> - [[RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)]

---

## 🚀 Five Standard Steps

### 1. Back Up a Clean Copy

- Make a full copy of the game folder and work on the copy
- Use an unmodified copy that has not been patched or injected with `MTool`

### 2. Create a Project

1. Open `AGENT` and click `Create project`
2. Drag the game folder (or `.exe`, depending on the engine) into the dialog
3. Click `Create project`, confirm `Project languages`, and choose where to save the `.lg` project file

> ⚠️ Engines that unpack or modify game files show a backup warning before making any disk changes

### 3. Translate with AGENT

After creation, `AGENT` pre-fills these three standard steps in the input box—just press Enter:

| Step | Action | Purpose |
| :---: | :--- | :--- |
| ① | `Extract terminology` | Keeps character, location, and item names consistent |
| ② | `Translate the full text` | Translates full sentences cleanly (the matching engine skill loads automatically) |
| ③ | `Review the translation` | Catches syntax breaks, missed terms, and control-code issues |

> 💡 After extracting terminology, quickly check character names and genders before starting the full translation

### 4. Export and Apply Translations

1. Click `Instructions` → `Export translations` in the `AGENT` composer
2. Open `{project name}_Translated/{game folder name}/`
3. Copy all contents back into your game folder, overwriting existing files

### 5. Change Game Font

If characters in your target language render as squares (`□□□`) or wrap poorly, switch the game to a compatible font.

**Option 1: Ask AGENT Directly (Recommended)**

1. Click `Instructions` → **`Change game font`** in `AGENT`
2. Optionally specify a font file or game path; if omitted, it uses the current project's game and built-in app font automatically

**Option 2: Manual Update via Toolbox**

Supported engines: `Godot · RenPy · Tyrano · WOLFRPG · RPGMAKER MV/MZ`

1. Prepare a font: for Chinese, download [[LGBaseFont_20261029.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261029.zip)] and extract `LGBaseFont.ttf`; for other languages, use any `.ttf` font supporting your target alphabet
2. Open `Toolbox` → `Change game font`
3. Drag in the game folder (or `.exe`) and the `.ttf` font file, then click apply

---

## 🔧 General Troubleshooting

Send a screenshot directly to `AGENT` whenever something looks wrong in-game:

| Issue | What to Tell AGENT |
| :--- | :--- |
| Untranslated UI or text | `This UI text is not translated, here is the screenshot, find it and translate it` |
| In-game error or broken feature | `The game shows an error, here is the screenshot, help me find the translations that cause it` |
| Boxes (`□□□`) instead of text | `The text in the game shows as boxes, here is the screenshot, how do I fix it` |
| Unsure which engine a game uses | `This is the game folder, tell me which engine it uses and which tutorial to read` |

After `AGENT` updates the entries, repeat **Step 4** (and **Step 5** if font adjustments are needed).
