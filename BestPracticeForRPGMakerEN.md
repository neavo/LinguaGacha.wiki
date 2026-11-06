## 🎯 What You Will Do

Translate an `RPGMAKER` game and embed the translation into the game. After that, the game runs without any translation tool.

```mermaid
flowchart LR
  A(["Copy the game"]) --> B("Create a project")
  B --> C("Translate with AGENT")
  C --> D("Generate Translation")
  D --> E(["Copy back into the game"])
```

## 🧰 Before You Start

- You completed the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] one time
- A clean copy of the game: not injected by `MTool` and not translated
- `XP`, `VX`, `VX Ace`, `MV`, and `MZ` are supported. Encrypted or packed games also work directly

> ⚠️ We recommend that you make a full copy of the game folder and work on the copy

## 🚀 Steps

### 1. Create a Project

1. Open `AGENT` and click `Create Project`
2. Drag the game folder or `.exe` into the dialog
3. Click `Create Project`, confirm the `Project Languages`, and select where to save the `.lg` project file

The app reads `Game.ini` and RGSS archives in `XP`, `VX`, and `VX Ace` game folders automatically. Do not select configuration files or archives directly. A valid data folder does not need an `.exe` file.

> ⚠️ Before the project is created, the app asks you to back up the game folder. The app changes the game files only after you confirm
>
> 💡 If an `MV` or `MZ` game folder has more than one game executable packed with EVB, select the `.exe` that you want to translate. For `XP`, `VX`, and `VX Ace`, a folder with more than one RGSS archive still gives a conflict. Check that you selected the correct game folder

### 2. Translate with AGENT

After the project is created, the app opens `AGENT` with these steps already in the input box. Press Enter:

| Step | Instruction | Purpose |
|:---:|:---|:---|
| ① | `Extract terminology` | Keeps character, place, and item names consistent |
| ② | `Translate the full text` | Translates the game text |
| ③ | `Review the translation` | Finds errors and code problems |

> 💡 AGENT loads the `rpgmaker` skill automatically and processes text by the engine rules. No extra setup is necessary
>
> 💡 After terminology extraction, check the character names and genders

### 3. Generate and Embed the Translation

1. Click `Generate Translation`
2. Open the `{project name}_Translated/{game folder name}/` folder
3. Copy all of its contents into the game folder and overwrite files with the same names
4. Start the game

> ✅ Result: the game shows the translation and runs correctly

## 🔤 Extra Step: Change the Font

> 💡 Only `MV` and `MZ` games are supported

1. Prepare the font. For Chinese, download [[LGBaseFont_20261029.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261029.zip)] and extract `LGBaseFont.ttf`. For other languages, use your own `.ttf` font
2. Open `Toolbox` - `Modify Game Font`
3. Drag in the game folder or `.exe`, then the font file, and click `Modify`
4. Start the game

> ✅ Result: the game shows the translation with the new font
>
> 💡 `LGBaseFont` is a Chinese font. It contains only English and CJK characters. For other target languages, find a `.ttf` font that supports your language

## 🔧 Troubleshooting

For any problem that you see in the game, give AGENT a screenshot:

| Problem | What to say |
|:---|:---|
| Text is not translated | `This UI text is not translated, here is the screenshot, find it and translate it` |
| The game shows an error | `The game shows an error, here is the screenshot, help me find the translations that cause it` |
| Text shows as boxes | `The text in the game shows as boxes, here is the screenshot, how do I fix it` |

After AGENT corrects the problem, do step 3 again. If you changed the font, do the extra step again.

> 💡 Text that shows as boxes usually means that the game font does not support the target language. For `MV` and `MZ` games, do the extra step
>
> 💡 To restore the original game, copy your backup of the game folder back over it

## ❓ FAQ

**How do I know if a game is RPGMAKER?**
- Drag the game folder into the `Create Project` dialog. If the app identifies it, it is RPGMAKER
- You can also give AGENT a screenshot of the game folder: `This is the game folder, tell me which engine it uses and which tutorial to read`

**Does the translated game still need LinguaGacha?**
- No. The translation is written into the game files

**I still use the old Translator++ workflow. Does it still work?**
- Yes. `LinguaGacha` still supports `.trans` files, but for `RPGMAKER` games we recommend the native workflow above

## 📚 Related Tutorials

- [Best Practices for High-Quality Translation of Godot Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN)
- [Best Practices for High-Quality Translation of RenPy Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)
- [Best Practices for High-Quality Translation of Tyrano Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN)
- [Best Practices for High-Quality Translation of WOLFRPG Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN)
- [Best Practices for High-Quality Translation of RPGMAKER Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)
