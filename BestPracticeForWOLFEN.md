## Foreword
- Before reading the advanced tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and ensure you have successfully run through the translation process.

## Overview
- In the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)], we introduced a simple process for game localization using [[MTool](https://mtool.app)].
- However, when exporting text, [[MTool](https://mtool.app)] splits sentences into several clauses or phrases, for example:
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```
- Directly translating these fragmented phrases often leads to incorrect results and lower translation quality due to missing elements like subjects.
- This tutorial will introduce another method, `Embedded Localization`, which can achieve better translation quality and does not require running the game through `MTool`.

## Download the Translator
- Download the latest version of `LinguaGacha` from the [[Releases]](https://github.com/neavo/LinguaGacha/releases) page and follow the setup instructions in the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)].

## Determine Engine Version
- Right-click on `Game.exe` or `GamePro.exe`, select `Properties`, switch to the `Details` tab, and check the `File version`.
- Games with engine version >= 3.500 are currently not supported. Please wait for an update to [[Translator++](https://dreamsavior.net/translator-plusplus)].

## Data Unpacking
- Please use a clean game installation. A game installation that has been injected by `MTool` cannot be used.
- If there are files with the `.wolf` extension in the game folder (including subfolders), you need to unpack the data first. If not, you can skip this step.
- Download `WolfDec_v0.3.3.zip` and `UberWolf_v0.4.1.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] and extract them to the game directory.
  - First, open `UberWolf.exe`. Drag the `.wolf` file(s) onto the button at the top. If unpacking is successful, a folder with the same name containing many small files will be generated.
  - If it fails, drag the `.wolf` file(s) onto the `WolfDec.exe` icon. This usually unpacks them successfully.
  - You can select and drag multiple `.wolf` files at once to unpack them.
  - If both methods fail, please explore other methods yourself. This tutorial does not cover them in detail.
- After unpacking, delete these `.wolf` files or move them to another directory.
- Ensure that the game folder (including subfolders) does not contain any `.wolf` files.

## Upgrade Engine
- Download `WOLF_RPG_Editor.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] and extract it to the game directory.
  - Overwrite files if they have the same name. Use `GamePro.exe` to launch the game afterwards.
- Open `EditorPro.exe`. If a pop-up window appears prompting for encoding conversion (as shown below):
  - Click the button in the bottom-left corner to perform the encoding conversion.
  - After the conversion is complete, please delete or move the automatically generated backup folders like "Backup_Before_Ver3".
  - If no pop-up window appears, simply close the editor.

![01 (1)](https://github.com/user-attachments/assets/fb614ca4-eaac-42ba-89a4-f8f3957555bc)

## Extract Text
- For games made with the `WOLF` engine series, we will use [[Translator++](https://dreamsavior.net/translator-plusplus)] (hereafter referred to as `T++`) to extract text.
- Download `Translator++_7.4.24_x64_dev_e006b516.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] and extract it to any directory.
- Double-click `Translator++.exe` to run the application.
- On the start screen, select `Create New Project` -> `Wolf RPG`, choose `WolfTL`, navigate to the game directory you want to translate, and click `Create Project`.
- Depending on the game's size, it will take some time to read the game content. After the progress bar completes, click the `Close` button.
- Press the shortcut `Ctrl + S` or click the save button in the top-left corner of the interface. Give the project file a name; here, we assume your project file is named `TPP.trans`.

## Create Glossary
- Please refer to the instructions in the [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)] page to create a glossary.
- On the `LinguaGacha` -> `Glossary` page, import the completed glossary file.

## Start Translation
- Copy the `TPP.trans` file to the input folder of `LinguaGacha`.
- Start the translation and wait for it to complete. The translated `TPP.trans` file will be saved in the output folder.

## Embed Text
- Open the translated `TPP.trans` file using `T++`.
- Click the `Export Project` button on the top-left toolbar, select `Export to folder`, and navigate to the game's root directory.
- Click the `Export files` button and wait for the progress bar to finish.

## Modify Font
- Open `EditorPro.exe`, go to `ゲーム設定` -> `ゲーム基本設定を開く`. In the `使用フォント` area in the top-right, enter `SimSun` in all four input fields. Alternatively:
  - Download `LGBaseFont.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)].
  - Then extract `LGBaseFont.ttf` to the game's root directory and set the font to `LGBaseFont` for better display effects.
- Click OK/Confirm. A message indicating that the game information has been saved will appear.
- Launch the game to check if the localization is complete and if it runs correctly.
- Most games made with the `WOLF` engine series can be run directly after translation. There might be a small amount of untranslated UI text, but this is generally not a major issue.
- If you have higher requirements for translation quality, please continue reading below.

## Text Proofreading and Translation Correction
- If you have higher standards for translation quality, you can use `T++` to proofread and correct the text.
- The main targets for proofreading include the following categories:
  - Translation Errors:
    - Issues with the literal meaning of the translation.
  - Code Errors:
    - The main peculiarity of game text is that it often mixes style or control codes like `\c[1]` `\n[2]` within the text.
    - Most of the time, these codes need to be preserved exactly as they are in the translated text. Errors can cause minor issues like incorrect text styling or major problems like preventing the game from running.
    - The translator tool includes many optimizations for this, but due to the randomness of AI translation and the variety of code formats, some errors might still occur.
  - Missed Translations, generally divided into two types:
    - Text that should have been translated but was missed by the AI model:
      - Similar to code errors, some text that should have been translated might remain untranslated due to the randomness of AI.
    - Theoretically doesn't need translation but actually does:
      - To avoid the aforementioned code errors, the translator automatically identifies and skips some text entries that theoretically don't require translation.
      - However, due to different coding practices among game developers, these skipped entries sometimes contain text that actually needs to be translated.
      - These `theoretically untranslatable` entries are usually tagged with `red`, `blue`, or `gold` labels.
      - You can focus your search for missed translations within these tagged entries.
- After identifying the text that needs proofreading and correction:
  - Manually correct it directly in `T++`.
  - Tag the text needing correction with the `aqua` label, then place the file back into the input folder for re-translation. The translator will only process these tagged entries.

## Frequently Asked Questions (FAQ)
- How to identify the game engine used:
  - You can refer to the video [[Identifying Several Game Engines (Part 1)](https://www.bilibili.com/video/BV1gx42127SX)] (Video is in Chinese).
- Does running the game require `LinguaGacha` or other translation tools?
  - No. Embedded translation directly modifies the original game files. Once the translation is complete, the translation tools are no longer needed.
- The game doesn't run correctly after embedding the text.
  - Although `LinguaGacha` can currently handle most games automatically, it's normal for a small number of games not to be fully processed automatically.
  - This situation is usually caused by translating text that shouldn't have been translated. Find the problematic text, revert it to its original state, and the issue should be resolved.
  - Finding the problematic text relies mainly on experience and intuition, as there's no universal rule. However, there is a generally applicable method:
    - The half-split method (binary search): Export only half of the files at a time. If the problem is resolved, the problematic text is in the other half. Repeat this process, narrowing down the scope until you pinpoint the specific issue.

## Related Tutorials
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFEN)
- [Best Practices for High-Quality Translation of RPG Maker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)