## 🎯 What You Will Do

Translate a `RenPy` engine game and embed the translation into the game. After that, the game runs without any translation tool.

```mermaid
flowchart LR
  A(["Copy the game"]) --> B("Create a project")
  B --> C("Translate with AGENT")
  C --> D("Generate Translation")
  D --> E("Copy back into the game")
  E --> F(["Change the font"])
```

> 💡 Compared with text exported by `MTool`, this method translates full sentences, so the quality is better

## 🧰 Before You Start

- You completed the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] one time
- A clean copy of the game: not injected by `MTool` and not translated
- The game folder has the `game`, `renpy`, and `lib` folders. Games with `.rpa` archives are supported

> ⚠️ We recommend that you make a full copy of the game folder and work on the copy
>
> ⚠️ Games with protected extensions such as `.rpe` and `.rpi` are not supported

## 🚀 Steps

### 1. Create a Project

1. Open `AGENT` and click `Create Project`
2. Drag the game folder, the `game` folder, or the `.exe` into the dialog
3. Click `Create Project`, confirm the `Project Languages`, and select where to save the `.lg` project file

The app extracts `.rpa` archives and moves the `.rpy` source files out automatically. Do not select an archive or a script file directly.

> ⚠️ Before the project is created, the app asks you to back up the game folder. The app changes the game files only after you confirm
>
> 💡 If the app says that the game has no compiled scripts, start the original game one time, then create the project again

### 2. Translate with AGENT

After the project is created, the app opens `AGENT` with these steps already in the input box. Press Enter:

| Step | Instruction | Purpose |
|:---:|:---|:---|
| ① | `Extract terminology` | Keeps character, place, and item names consistent |
| ② | `Translate the full text` | Translates the game text |
| ③ | `Review the translation` | Finds errors and code problems |

> 💡 AGENT loads the `renpy` skill automatically and processes text by the engine rules. No extra setup is necessary
>
> 💡 After terminology extraction, check the character names and genders

### 3. Generate and Embed the Translation

1. Click `Generate Translation`
2. Open the `{project name}_Translated/{game folder name}/` folder
3. Copy all of its contents into the game folder and overwrite files with the same names

> ✅ Result: the translation is written into the game files

### 4. Change the Font

> ⚠️ Do not skip this step. Most fonts included with `RenPy` games do not support the target language, and the text shows as boxes until you change the font

1. Prepare the font. For Chinese, download [[LGBaseFont_20261029.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261029.zip)] and extract `LGBaseFont.ttf`. For other languages, use your own `.ttf` font
2. Open `Toolbox` - `Modify Game Font`
3. Drag in the game folder or `.exe`, then the font file, and click `Modify`
4. Start the game

> ✅ Result: the game shows the translation with the new font and runs correctly
>
> 💡 `LGBaseFont` is a Chinese font. It contains only English and CJK characters. For other target languages, find a `.ttf` font that supports your language
>
> 💡 This step also changes the line-break rules, so long sentences wrap correctly

## 🔧 Troubleshooting

For any problem that you see in the game, give AGENT a screenshot:

| Problem | What to say |
|:---|:---|
| Text is not translated | `This UI text is not translated, here is the screenshot, find it and translate it` |
| The game shows an error | `The game shows an error, here is the screenshot, help me find the translations that cause it` |
| Text shows as boxes | `The text in the game shows as boxes, here is the screenshot, how do I fix it` |

After AGENT corrects the problem, do step 3 and step 4 again.

> 💡 Text that shows as boxes usually means that you did not change the font yet. Do step 4
>
> 💡 To restore the original game, copy your backup of the game folder back over it

## ❓ FAQ

**How do I know if a game is RenPy?**
- The game folder usually has the `game`, `renpy`, and `lib` folders
- Drag the game folder into the `Create Project` dialog. If the app identifies it, it is RenPy
- You can also give AGENT a screenshot of the game folder: `This is the game folder, tell me which engine it uses and which tutorial to read`

**The game has more than one language. Which one is translated?**
- Only the default language of the game is translated. After you embed the translation, the game always shows the translation of this language
- If you change to a different language in the game settings, the game shows the original text of that language

**Which content is not translated?**
- Text in images

**Does the translated game still need LinguaGacha?**
- No. The translation is written into the game files

## 📚 Related Tutorials

- [Best Practices for High-Quality Translation of Godot Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN)
- [Best Practices for High-Quality Translation of RenPy Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)
- [Best Practices for High-Quality Translation of Tyrano Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN)
- [Best Practices for High-Quality Translation of WOLFRPG Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN)
- [Best Practices for High-Quality Translation of RPGMAKER Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)
