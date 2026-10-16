## 🎯 What You Will Do

Translate a `WOLF` engine game and embed the translation into the game. After that, the game runs without any translation tool.

```mermaid
flowchart LR
  A(["Prepare the game"]) --> B("Extract text with T++")
  B --> C("Translate with AGENT")
  C --> D("Embed with T++")
  D --> E(["Change the font"])
```

## 🧰 Before You Start

- You completed the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] one time
- A clean copy of the game: not injected by `MTool`
- Download `WolfDec.zip`, `UberWolf.zip`, `WOLF_RPG_Editor.zip`, and `LGBaseFont.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)]
- Download `Translator++.7z` from [[Translator++](https://github.com/neavo/LinguaGachaAssets/releases/tag/Translator%2B%2B)]

> ⚠️ Games with engine version 3.595 or later are not supported yet. To check: right-click `Game.exe` or `GamePro.exe`, select `Properties` - `Details`, and look at `File version`

## 🚀 Steps

### 1. Unpack the Data

> 💡 If the game folder (including subfolders) has no `.wolf` files, skip this step

1. Extract `WolfDec.zip` and `UberWolf.zip` into the game folder
2. Open `UberWolf.exe` and drag the `.wolf` files onto the top button. You can drag more than one at a time
3. If this fails, drag the `.wolf` files onto the `WolfDec.exe` icon
4. After unpacking, delete the `.wolf` files or move them somewhere else

> ✅ Result: each `.wolf` file became a folder with the same name, and the game folder has no `.wolf` files

### 2. Upgrade the Engine

1. Extract `WOLF_RPG_Editor.zip` into the game folder and overwrite files with the same names
2. Open `EditorPro.exe`
3. If a prompt about encoding conversion shows (see the image below), click the bottom-left button. If no prompt shows, close the editor
4. Delete or move the backup folders that were created, such as `Backup_Before_Ver3`

![01 (1)](https://github.com/user-attachments/assets/fb614ca4-eaac-42ba-89a4-f8f3957555bc)

> ✅ Result: from now on, start the game with `GamePro.exe`

### 3. Extract Text with T++

1. Extract `Translator++.7z` and double-click `Translator++.exe`
2. Select `Create New Project` - `Wolf RPG` - `WolfTL`
3. Go to the game folder, click `Create Project`, and click `Close` when the progress bar completes
4. Press `Ctrl + S` to save. Here we assume the file name is `TPP.trans`

### 4. Translate with AGENT

1. In `Project Home`, create a project from `TPP.trans`
2. In `AGENT`, click in sequence:

| Step | Instruction | Purpose |
|:---:|:---|:---|
| ① | `Help me extract terminology` | Keeps character, place, and item names consistent |
| ② | `Help me translate the full text` | Translates the game text |
| ③ | `Help me review and correct the translation` | Finds errors and code problems |

3. Click `Generate Translation`

> ✅ Result: the `{project name}_Translated` folder contains the translated `TPP.trans`
>
> 💡 Items with `red` or `blue` tags in `T++` are not translated

### 5. Embed the Translation with T++

1. Open the translated `TPP.trans` with `T++`
2. Click `Export Project` - `Export to folder` at the top left, and select the game root folder
3. Click `Export Files` and wait for the progress bar to complete

### 6. Change the Font

1. Extract `LGBaseFont.ttf` from `LGBaseFont.zip` into the game root folder
2. Open `EditorPro.exe` and go to `ゲーム設定` - `ゲーム基本設定を開く`
3. In the four `使用フォント` (Font Used) fields at the top right, enter `LGBaseFont`. You can also enter `SimSun`
4. Click OK
5. Start the game with `GamePro.exe`

> ✅ Result: the game shows the translation and runs correctly

## 🆘 Troubleshooting

For any problem that you see in the game, give AGENT a screenshot:

| Problem | What to say |
|:---|:---|
| Text is not translated | `This UI text is not translated, here is the screenshot, find it and translate it` |
| The game shows an error | `The game shows an error, here is the screenshot, help me find the translations that can cause it` |
| Text shows as boxes | `The text in the game shows as boxes, here is the screenshot, how do I fix it` |

After AGENT corrects the problem, `Generate Translation` again, then do step 5 again.

> 💡 Text that shows as boxes usually means that the font is not set correctly. Check step 6

## ❓ FAQ

**How do I know if a game is WOLF?**
- Give AGENT a screenshot of the game folder: `This is the game folder, tell me which engine it uses and which tutorial to read`

**Does the translated game still need LinguaGacha?**
- No. The translation is written into the game files

## 📚 Related Tutorials

- [Best Practices for High-Quality Translation of RPGMaker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFEN)
- [Best Practices for High-Quality Translation of RenPy Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)
