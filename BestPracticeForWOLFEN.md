## Foreword
- Before reading the advanced tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and ensure you have successfully run the translation process.

## Overview
- In the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)], we introduced the process of user-friendly game localization using [[MTool](https://mtool.app)].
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
- We will use [[Translator++](https://dreamsavior.net/translator-plusplus)] (hereinafter referred to as `T++`) to extract text.
- Download `Translator++.7z` from [[Translator++](https://github.com/neavo/LinguaGachaAssets/releases/tag/Translator%2B%2B)] and extract it to any directory.
- Double-click `Translator++.exe` to run the application.
- On the start screen, select `Create New Project` -> `Wolf RPG`, choose `WolfTL`, navigate to the game directory you want to translate, and click `Create Project`.
- Depending on the amount of game content, it will take some time to read the game data. After the progress bar finishes, click the `Close` button.
- Press `Ctrl + S` or click the save button in the upper-left corner of the interface. Name your project file; let's assume it's called `TPP.trans` here.

## Create Glossary
- Please refer to the instructions in [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossarEN)] to create a glossary.
- On the `LinguaGacha` -> `Glossary` page, import the created glossary file.

## Start Translation
- Copy the `TPP.trans` file to the input folder of `LinguaGacha`.
- Start the translation and wait for it to complete. The translated `TPP.trans` will be saved in the output folder.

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
- If you have higher requirements for translation quality, please continue reading below.

## Text Proofreading and Translation Correction
- If you have higher standards for translation quality, you can use `T++` to proofread and correct the text.
- The main targets for proofreading include the following categories:
  - Translation Errors:
    - Literal meaning errors.
  - Code Errors:
    - The main peculiarity of game text is that it often contains style or control codes like `\c[1]` or `\n[2]`.
    - Most of the time, these codes need to be preserved exactly as they are in the translated text. Errors can range from incorrect text styling (minor) to the game crashing (major).
    - The translator includes many optimizations for this, but due to the stochastic nature of AI translation and the variety of codes, some mistakes might still occur.
  - Missed Translations, roughly divided into two types:
    - Text that should have been translated but was missed by the model:
      - Similar to code errors, some text that should be translated might be skipped due to the randomness of AI translation.
    - Text theoretically not needing translation but actually requiring it:
      - To avoid the aforementioned code errors, the translator automatically identifies and skips some text entries that theoretically don't need translation.
      - However, due to different coding habits of game developers, sometimes these skipped entries contain text that actually needs translation.
      - These `theoretically not needing translation` entries are often tagged with `red`, `blue`, or `gold` labels.
      - You can focus your search for targets within these tagged entries.
- After identifying the targets needing proofreading and correction:
  - Manually correct them directly in `T++`.
  - Alternatively, tag the text needing correction with the `aqua` label, then place the file back into the input folder for re-translation. The translator will only process these tagged entries.

## Common Issues
- How to identify the game engine used:
  - You can refer to the video [[Identifying Several Game Engines (Part 1)](https://www.bilibili.com/video/BV1gx42127SX)]
- Does the game require `LinguaGacha` or other translation tools to run after translation?
  - No. Embedded translation directly modifies the game's original files. Once the translation is complete, the translation tool is no longer needed.
- After embedding the text, the game doesn't run properly.
  - Although `LinguaGacha` can automatically handle most games now, it's normal for a small number of games not to be fully processable automatically.
  - This situation is usually caused by translating text that shouldn't have been translated. Find the problematic text and revert it to solve the issue.
  - Finding the problem relies mainly on experience and intuition, with no universal rule. However, there is a somewhat general method:
    - Half-Split Method (Binary Search): Export only half of the files at a time. If the problem is resolved, the problematic text is in the other half. Repeat this process, narrowing down the scope until the specific issue is found.

## Tutorials in This Series
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLF)
- [Best Practices for High-Quality Translation of RPGMaker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)