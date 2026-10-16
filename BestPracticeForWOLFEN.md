## Foreword
- Before reading the advanced tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and ensure you have successfully run the translation process.

## Overview
- Exporting text with [[MTool](https://mtool.app)] is the easiest way to translate a game.
- However, when [[MTool](https://mtool.app)] exports text, it splits sentences into several sub-clauses or phrases, for example:
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```
- Directly translating these fragmented phrases often leads to incorrect results and lower translation quality due to missing elements like the subject.
- This tutorial will introduce another method, the `Embedded Localization Method`, which can achieve better translation quality and does not require running the game with `MTool`.

## Download the Translator
- Download the latest version of `LinguaGacha` from the [[Release Page]](https://github.com/neavo/LinguaGacha/releases) and follow the setup instructions in the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)].

## Determine Engine Version
- Right-click on `Game.exe` or `GamePro.exe`, select `Properties`, switch to the `Details` tab, and check the `File version`.
- Games with engine version >= 3.595 are currently not supported.

## Data Unpacking
- Please use a clean copy of the game. Game files that have been injected by `MTool` cannot be used.
- If there are files with the `.wolf` extension in the game folder (including subfolders), you need to unpack the data first. If not, you can skip this step.
- Download `WolfDec.zip` and `UberWolf.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] and extract them to the game directory.
  - First, open `UberWolf.exe`. Drag the `.wolf` file(s) onto the button at the top. If unpacking is successful, a folder with the same name containing many small files will be generated.
  - If it fails, drag the `.wolf` file(s) onto the `WolfDec.exe` icon. This usually successfully unpacks the files.
  - You can select multiple `.wolf` files and drag them together for batch unpacking.
  - If both methods fail, please explore other methods yourself; this tutorial does not cover them in detail for now.
- After unpacking is complete, delete these `.wolf` files or move them to another directory.
- Ensure that the game folder (including subfolders) does not contain any `.wolf` files.

## Upgrade Engine
- Download `WOLF_RPG_Editor.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] and extract it to the game directory.
  - Overwrite files if prompted. Use `GamePro.exe` to launch the game afterwards.
- Open `EditorPro.exe`. If a pop-up window appears asking to convert encoding (as shown below):
  - Click the button in the lower-left corner to perform the encoding conversion.
  - If no pop-up appears, simply close the editor.
  - After conversion, please delete or move the automatically generated backup folder like "Backup_Before_Ver3".

![01 (1)](https://github.com/user-attachments/assets/fb614ca4-eaac-42ba-89a4-f8f3957555bc)

## Extract Text
- Download `Translator++.7z` from [[Translator++](https://github.com/neavo/LinguaGachaAssets/releases/tag/Translator%2B%2B)] and extract it to any directory.
- Double-click `Translator++.exe` to run the application.
- On the start screen, select `Create New Project` -> `Wolf RPG`, choose `WolfTL`, navigate to the game directory you want to translate, and click `Create Project`.
- Depending on the amount of game content, it will take some time to read the game data. After the progress bar finishes, click the `Close` button.
- Press `Ctrl + S` or click the save button in the upper-left corner of the interface. Name your project file; let's assume it's called `TPP.trans` here.

## Create Glossary
- In `AGENT`, click `Help me extract terminology`, or make and import a glossary manually as described in [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)].

## Start Translation
- In `Project Home`, select `TPP.trans` to create a project.
- In `AGENT`, click `Help me translate the full text`, then `Help me review and correct the translation`.
- Items with `red` or `blue` tags in `T++`, and items that the translator identifies as not needing translation, are not translated by default. They can contain text that the player sees. If you find untranslated text after embedding, see `Troubleshooting` below.
- When done, click `Generate Translation`. The translated `TPP.trans` is saved in the `{project name}_Translated` folder.

## Embed Text
- Open the translated `TPP.trans` file using `T++`.
- Click the `Export Project` button on the top-left toolbar, select `Export to folder`, and navigate to the game's root directory.
- Click the `Export Files` button and wait for the progress bar to finish.

## Modify Font
- Open `EditorPro.exe`, go to `ゲーム設定` -> `ゲーム基本設定を開く`. In the `使用フォント` (Font Used) area in the upper-right corner, enter `SimSun` in all four input fields. Alternatively:
  - Download `LGBaseFont.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)].
  - Then, extract `LGBaseFont.ttf` to the game's root directory and set the font to `LGBaseFont` for better display effects.
- Click OK; a message will indicate that game settings have been saved.
- Start the game and check that the translation shows and that the game runs correctly.

## Troubleshooting
- For any problem that you find in the game, such as untranslated text, errors, garbled text or boxes, or misaligned text, take a screenshot and give it to AGENT:
  - Drag the screenshot into the `AGENT` input box and describe the problem in a few words
  - `This UI text is not translated, here is the screenshot, find it and translate it`
  - `The game shows an error, here is the screenshot, help me find the translations that can cause it`
  - `The text in the game shows as boxes, here is the screenshot, how do I fix it`
- After AGENT corrects them, `Generate Translation` again and export it to the game folder again as described in `Embed Text`.
- Notes:
  - Text that shows as boxes or blank usually means that the font does not support the target language. See `Modify Font` above.
  - If the game does not run, usually text that the program uses was translated. Change the translations of those items back to the source text.

## Common Issues
- How to identify the game engine used:
  - Give AGENT a screenshot of the game folder: `This is the game folder, tell me which engine it uses and which tutorial to read`
- Does the game require `LinguaGacha` or other translation tools to run after translation?
  - No. Embedded translation directly modifies the game's original files. Once the translation is complete, the translation tool is no longer needed.

## Tutorials in This Series
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFEN)
- [Best Practices for High-Quality Translation of RenPy Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)
- [Best Practices for High-Quality Translation of RPGMaker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)
