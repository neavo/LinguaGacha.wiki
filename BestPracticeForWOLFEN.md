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

## Text Proofreading and Translation Correction
- Before you embed the text into the game, complete the proofreading in `LinguaGacha`. The main targets include these categories:
  - Translation errors:
    - Literal meaning errors.
  - Code errors:
    - The main peculiarity of game text is that it often contains style or control codes like `\c[1]` or `\n[2]`.
    - Most of the time, these codes must stay exactly as they are in the translation. Errors can range from incorrect text styling (minor) to the game crashing (major).
  - Missed translations, roughly divided into two types:
    - Text that should be translated but that the model missed.
    - Text that theoretically needs no translation but actually needs it:
      - To avoid code errors, items with `red` or `blue` tags in `T++`, and items that the translator identifies as not needing translation, are not translated.
      - But because game developers have different coding habits, these items sometimes contain text that actually needs translation.
- `Help me review and correct the translation` handles most translation errors, code errors, and missed translations.
- For the remaining problems:
  - On the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page, filter by warning type, or filter items with the `Rule Skipped` status.
  - Ask AGENT to check the skipped items: `Check the rule-skipped items for game text that needs translation`.
  - You can also use `Edit this item` or `Retranslate` manually, or use `Set Translation Status` to include skipped items in translation.
- After proofreading, click `Generate Translation`. The translated `TPP.trans` is saved in the `{project name}_Translated` folder.

## Embed Text
- Open the translated `TPP.trans` file using `T++`.
- Click the `Export Project` button on the top-left toolbar, select `Export to folder`, and navigate to the game's root directory.
- Click the `Export Files` button and wait for the progress bar to finish.

## Modify Font
- Open `EditorPro.exe`, go to `ゲーム設定` -> `ゲーム基本設定を開く`. In the `使用フォント` (Font Used) area in the upper-right corner, enter `SimSun` in all four input fields. Alternatively:
  - Download `LGBaseFont.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)].
  - Then, extract `LGBaseFont.ttf` to the game's root directory and set the font to `LGBaseFont` for better display effects.
- Click OK; a message will indicate that game settings have been saved.
- Launch the game to see if the localization is complete and if it runs normally.
- Most games made with the `WOLF` engine series can run directly after translation. There might be a few untranslated UI texts, but they are usually not critical.

## Common Issues
- How to identify the game engine used:
  - You can refer to the video [[Identifying Several Game Engines (Part 1)](https://www.bilibili.com/video/BV1gx42127SX)]
- Does the game require `LinguaGacha` or other translation tools to run after translation?
  - No. Embedded translation directly modifies the game's original files. Once the translation is complete, the translation tool is no longer needed.
- After embedding the text, the game doesn't run properly.
  - Usually, text that should not be translated was translated. Find the problem text and revert it to solve the issue.
  - Drag a screenshot of the error or the abnormal screen into the `AGENT` input box and let AGENT help you find the cause: `The game shows an error, here is the screenshot, help me find the translations that can cause it`
  - After you find the problem items, change their translations back to the source text on the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page with `Edit this item`, then generate and embed the translation again.
- The game shows garbled text, boxes, or other display problems
  - Send a screenshot of the problem to AGENT and ask for the cause. Usually, the font does not support the target language. See `Modify Font` above.

## Tutorials in This Series
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFEN)
- [Best Practices for High-Quality Translation of RenPy Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)
- [Best Practices for High-Quality Translation of RPGMaker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)
