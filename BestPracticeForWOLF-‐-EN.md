## Preface
- Before reading the advanced tutorial series, please carefully read [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial-‐-EN)] and actually run through the translation process.

## Overview
- In the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial-‐-EN)], we introduced the fool-proof game localization process using [[MTool](https://mtool.app)]
- However, when [[MTool](https://mtool.app)] exports text, it will split sentences into several clauses or phrases, for example:
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```
- If you directly translate these fragmented phrases, you will often get incorrect results with low translation quality because subjects and other linguistic elements are missing.
- This tutorial will introduce another `Embedded Translation` method that can achieve better translation quality and does not require relying on `MTool` to run the game.

## Download Translator
- Download the latest version of `LinguaGacha` from the [[Release Page]](https://github.com/neavo/LinguaGacha/releases), and refer to the introduction in [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial-‐-EN)] for settings.

## Checking Engine Version
- Right-click on `Game.exe` or `GamePro.exe`, select `Properties`, switch to the `Details` tab, and observe `File version`.
- Games with engine version >= 3.300 are temporarily not supported. Please wait for [[Translator++](https://dreamsavior.net/translator-plusplus)] update.

## Data Unpacking
- If there are files with the `.wolf` extension in the game's `root directory` or `.\data (and its subfolders)`, you need to unpack the data first. If not, you can skip this step.
- Download [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)], and extract `UberWolf.exe` and `WolfDec.exe` to the same folder as the `.wolf` files.
  - First, open `UberWolf.exe` and drag the `.wolf` file onto the button above. If unpacking is successful, a folder with the same name containing many small files will be generated.
  - If it fails, drag the `.wolf` file onto the icon of `WolfDec.exe`. This usually ensures successful unpacking.
  - You can select multiple `.wolf` files at once to drag and unpack.
  - If both methods fail to unpack, please explore other methods yourself. This tutorial will not detail them.
- After unpacking, delete or move these `.wolf` files to other directories.
- Ensure that the game folder (including subfolders) does not contain any `.wolf` files.

## Engine Upgrade
- Download [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)], and extract the files in `WOLF_RPG_Editor.zip` to the game directory.
  - Overwrite if there are files with the same name. Use `GamePro.exe` to start the game afterwards.
- Open `EditorPro.exe`. If a pop-up window appears prompting for encoding conversion (as shown below):
  - Click the button in the lower left corner to perform encoding conversion.
  - After the conversion is complete, please delete or move the automatically generated backup folders such as "Backup_Before_Ver3".
  - If no pop-up window appears, simply close the editor.

![01 (1)](https://github.com/user-attachments/assets/fb614ca4-eaac-42ba-89a4-f8f3957555bc)

## Extract Text
- For games made with the `WOLF` series engine, we choose [[Translator++](https://dreamsavior.net/translator-plusplus)] (hereinafter referred to as `T++`) to extract text.
- Download `T++` from the [[Download Page]](https://github.com/neavo/LinguaGachaAssets/releases/tag/Translator%2B%2B), extract it to any directory, and double-click `Translator++.exe` to run the application.
- In the startup interface, select `Create New Project` - `Wolf RPG`, locate the game directory to be translated, and click `Create Project`.
- Depending on the amount of game content, it will take some time to read the game content. After the progress bar is complete, click the `Close` button.
- Press the shortcut key `Ctrl + S` or click the save button in the upper left corner of the interface to name the project file. Here, we assume your project file is named `TPP.trans`.

## Create Glossary
- Please refer to the instructions in [[Glossary](https://github.com/neavo/LinguaGacha/wiki/Glossary-‐-EN)] to create a glossary.
- On the `LinguaGacha` - `Glossary` page, import the created glossary file.

## Start Translation
- Copy the `TPP.trans` file to the input folder of `LinguaGacha`.
- Start translation and wait for the translation to complete. The translated `TPP.trans` will be saved in the output folder.

## Embed Text
- Use `T++` to open the translated `TPP.trans`.
- Click the `Export Project` button on the toolbar in the upper left corner, select `Export to Folder`, and locate the game root directory.
- In `Export Settings`, change `Maximum number of line in message box` to 0.
- Click the `Export File` button and wait for the progress bar to complete.

## Modify Font
- Open `EditorPro.exe`, `Game Settings` - `Open Game Basic Settings`, and enter `SimSun` in all four input fields in the `Font Used` area in the upper right corner.
  - Alternatively, download `LGBaseFont.zip` from [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)].
  - Then extract `LGBaseFont.ttf` to the game root directory, and set the font to `LGBaseFont` for better display.
- Click OK, and a message will prompt that the game information has been saved.
- Enter the game to see if the localization is complete and if it runs normally.
- Most games made with the `WOLF` series engine can be run directly after translation. There may be a small amount of UI text that is not translated, but it is generally harmless.
- If you have higher requirements for translation quality, please continue reading.

## Text Proofreading and Translation Correction
- If you have higher requirements for translation quality, you can use `T++` to proofread and correct the text.
- The targets of proofreading mainly include the following categories:
  - Translation errors:
    - Literal meaning
  - Code errors:
    - The biggest peculiarity of game text is that the text will be mixed with some style or control codes similar to `\c[1]` `\n[2]`.
    - These codes usually need to be preserved as they are in the translation. If there are errors, the text style will be wrong at best, and the game will not run at worst.
    - The translator has also done a lot of optimization in this regard, but due to the randomness of AI translation and the diversity of codes, there will be some errors more or less.
  - Missing translation, roughly divided into two categories:
    - Needs translation but model missed translation
      - Similar to code errors, some text should have been translated, but was not actually translated due to the randomness of AI translation.
    - Theoretically does not need translation but actually needs translation
      - In order to avoid the aforementioned code errors, the translator will automatically identify and skip some text entries that theoretically do not need to be translated.
      - However, due to the different coding habits of game developers, sometimes some entries that actually need to be translated are mixed in.
      - These entries that are `theoretically do not need to be translated` will be labeled with `red`, `blue`, and `gold` tags.
      - You can focus on finding targets in these tags.
- After finding the targets that need to be proofread and corrected:
  - Manually correct them directly in `T++`.
  - Tag the text that needs to be corrected with a `aqua` tag, and then put it back into the input folder for translation. The translator will only translate this part of the text.

## Common Issues
- How to identify the engine used by the game:
  - You can refer to the video [[Identification of Several Game Engines (Part 1)](https://www.bilibili.com/video/BV1gx42127SX)].
- Does the game need `LinguaGacha` or other translation tools to run after embedding text?
  - No, embedded translation directly modifies the original files of the game. After the translation is complete, translation tools are no longer needed.
- The game cannot run normally after embedding text.
  - Although `LinguaGacha` can now automatically process most games, it is normal for a small number of games to not be fully automated.
  - This situation is generally caused by the translation of some text that should not be translated. Please find the text that caused the problem and restore it to solve the problem.
  - Finding problems mainly relies on experience and intuition, and there is no universal rule, but there is a roughly universal method:
    - Bisection method, that is, export only half of the files at a time. If the problem is solved, then the problematic text is in the other half, and so on, until the specific problem point is found.

## Tutorials in the Same Series
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLF-‐-EN)
- [Best Practices for High-Quality Translation of RPGMaker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker-‐-EN)