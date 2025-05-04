## Preface
- Before reading the advanced tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and ensure you have successfully run through the translation process.

## Overview
- In the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)], we introduced the process of using [[MTool](https://mtool.app)] for simple game localization.
- However, when [[MTool](https://mtool.app)] exports text, it splits sentences into several clauses or phrases, for example:
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```
- Directly translating these fragmented phrases often leads to incorrect results and lower translation quality due to missing grammatical elements like subjects.
- This tutorial will introduce another method, `Embedded Localization`, which can achieve better translation quality and does not require running the game with `MTool`.

## Download the Translator
- Download the latest version of `LinguaGacha` from the [[Releases]](https://github.com/neavo/LinguaGacha/releases) page and follow the setup instructions in the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)].

## Determine Engine Version
- Right-click on `Game.exe` or `GamePro.exe`, select `Properties`, switch to the `Details` tab, and check the `File version`.
- Games with engine version >= 3.500 are currently not supported. Please wait for an update from [[Translator++](https://dreamsavior.net/translator-plusplus)].

## Data Unpacking
- Please ensure you are using a clean game installation. Game files previously modified (injected) by `MTool` cannot be used.
- If there are files with the `.wolf` extension in the game folder (including subfolders), you need to unpack the data first. If not, you can skip this step.
- Download `WolfDec.zip` and `UberWolf.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] and extract them to the game directory.
  - First, open `UberWolf.exe`. Drag the `.wolf` file(s) onto the button at the top. If unpacking is successful, a folder with the same name containing many small files will be generated.
  - If it fails, drag the `.wolf` file(s) onto the `WolfDec.exe` icon. This usually unpacks successfully.
  - You can select multiple `.wolf` files and drag them together to unpack them all at once.
  - If both methods fail to unpack, please find other methods on your own. This tutorial does not elaborate further.
- After unpacking is complete, delete all these `.wolf` files or move them to another directory.
- Ensure that the game folder (including subfolders) does not contain any `.wolf` files.

## Upgrade Engine
- Download `WOLF_RPG_Editor.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] and extract it to the game directory.
  - Overwrite any existing files if prompted. Use `GamePro.exe` to launch the game afterwards.
- Open `EditorPro.exe`. If a pop-up window appears prompting for encoding conversion (as shown below):
  - Click the button in the bottom-left corner to perform the encoding conversion.
  - After the conversion is complete, please delete or move away the automatically generated backup folder (e.g., "Backup_Before_Ver3").
  - If no pop-up window appears, simply close the editor.

![01 (1)](https://github.com/user-attachments/assets/fb614ca4-eaac-42ba-89a4-f8f3957555bc)

## Extract Text
- We will use [[Translator++](https://dreamsavior.net/translator-plusplus)] (hereinafter referred to as `T++`) to extract text.
- Download `Translator++.7z` from [[Translator++ Assets](https://github.com/neavo/LinguaGachaAssets/releases/tag/Translator%2B%2B)] and extract it to any directory.
- Double-click `Translator++.exe` to run the application.
- On the start screen, select `Create new project` -> `Wolf RPG`, choose `WolfTL`, navigate to the game directory you want to translate, and click `Create Project`.
- Depending on the game's size, it will take some time to read the game content. After the progress bar finishes, click the `Close` button.
- Press the shortcut `Ctrl + S` or click the save icon/button in the top-left corner of the interface. Give the project file a name. Here, we assume your project file is named `TPP.trans`.

## Create Glossary
- Please refer to the instructions in the [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)] page to create a glossary.
- In `LinguaGacha`, on the `Glossary` page, import the completed glossary file.

## Start Translation
- Copy the `TPP.trans` file to the `Input` folder of `LinguaGacha`.
- Start the translation and wait for it to complete. The translated `TPP.trans` file will be saved in the `Output` folder.

## Embed Text
- Open the translated `TPP.trans` file using `T++`.
- Click the `Export project` button on the top toolbar, select `Export to folder`, and navigate to the game's root directory.
- Click the `Export file` button and wait for the progress bar to finish.

## Modify Font
- Open `EditorPro.exe`, go to `ゲーム設定` (Game Settings) -> `ゲーム基本設定を開く` (Open Basic Game Settings). In the top-right `使用フォント` (Font Used) area, enter `SimSun` in all four input fields. Alternatively:
  - Download `LGBaseFont.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)].
  - Then extract `LGBaseFont.ttf` to the game root directory and set the font to `LGBaseFont` for better display results.
- Click OK. You should see a confirmation that the game information has been saved.
- Launch the game to check if the localization is complete and if it runs correctly.
- Most games made with the `WOLF` engine series can be run directly after translation. There might be a few untranslated UI texts, but this is generally not a major issue.
- If you have higher standards for translation quality, please continue reading below.

## Text Proofreading and Correction
- If you have higher standards for translation quality, you can use `T++` to proofread and correct the text.
- The main targets for proofreading include the following categories:
  - Translation Errors:
    - Mistranslations (incorrect literal meaning or interpretation).
  - Code Errors:
    - The main specificity of game text is that it often contains style or control codes like `\c[1]` or `\n[2]`.
    - Most of the time, these codes must be kept exactly as they are in the translated text. Errors can lead to incorrect text styling (minor issue) or prevent the game from running (severe issue).
    - The translator (`LinguaGacha`) has many optimizations for this, but due to the randomness of AI translation and the variety of codes, some errors or omissions may still occur.
  - Missed Translations, generally falling into two types:
    - Text that should have been translated but was missed by the AI model.
      - Similar to code errors, some text that should have been translated might remain untranslated due to AI randomness.
    - Text theoretically not needing translation but actually requiring it.
      - To avoid the aforementioned code errors, the translator automatically identifies and skips some text entries that theoretically don't need translation.
      - However, due to different coding practices by game developers, these skipped entries might sometimes contain text that actually needs translation.
      - These "theoretically untranslatable" entries are often tagged with `Red (red)`, `Blue (blue)`, or `Gold (gold)` labels.
      - You can focus your search for such items within these tags.
- After finding text that needs proofreading or correction:
  - Correct them manually directly within `T++`.
  - Tag the text needing correction with the `Aqua (aqua)` label, then put the `TPP.trans` file back into the `Input` folder for translation. The translator will only process the text with this tag.

## Frequently Asked Questions (FAQ)
- How to identify the game engine used:
  - You can refer to the video [[Identifying Several Game Engines (Part 1)](https://www.bilibili.com/video/BV1gx42127SX)].
- Does running the game require `LinguaGacha` or other translation tools?
  - No. Embedded translation directly modifies the game's original files. Once the translation is complete, translation tools are no longer needed.
- After embedding the text, the game fails to run correctly.
  - Although `LinguaGacha` can currently handle most games automatically, it's normal for a small number of games that cannot be fully processed automatically.
  - This situation is usually caused by certain text segments that should not have been translated being translated. Find the problematic text, revert it to its original state, and the problem should be resolved.
  - Troubleshooting largely relies on experience and intuition, as there are no universal rules. However, there is a somewhat general method:
    - The Bisection Method (Half-Splitting): Export only half of the files at a time. If the problem is resolved, the problematic text is in the other half. Repeat this process, narrowing down the scope until you find the specific entry causing the issue.

## Tutorials in this Series
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFEN)
- [Best Practices for High-Quality Translation of RPGMaker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)