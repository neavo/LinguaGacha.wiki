## Foreword
- Before reading the advanced tutorial series, please read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] carefully and ensure you have successfully run through the translation process.

## Overview
- In the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial-‐-EN)], we introduced the process of using [[MTool](https://mtool.app)] for a simple, user-friendly game localization workflow.
- However, when exporting text, [[MTool](https://mtool.app)] splits sentences into multiple clauses or phrases, for example:
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "...",
    "名前も姿ももう知られちゃってる……。": "...",
    "うう、恥ずかしい……。": "...",
}
```
- Directly translating these fragmented sentences/phrases often leads to incorrect results and lower translation quality due to the lack of context, such as missing subjects.
- This tutorial introduces an alternative method, `Embedded Localization`, which can achieve better translation quality and does not require running the game with `MTool`.

## Download the Translator
- Download the latest version of `LinguaGacha` from the [[Releases]](https://github.com/neavo/LinguaGacha/releases) page and follow the setup instructions in the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial-‐-EN)].

## Determine Engine Version
- Right-click `Game.exe` or `GamePro.exe`, select `Properties`, switch to the `Details` tab, and check the `File version`.
- Games with engine version >= 3.500 are currently not supported. Please wait for an update to [[Translator++](https://dreamsavior.net/translator-plusplus)].

## Data Unpacking
- Please note: Use a clean game installation. Game files modified (injected) by `MTool` cannot be used.
- If the game's `root directory` or `.\data` (and its subfolders) contain files with the `.wolf` extension, you need to unpack the data first. If not, you can skip this step.
- Download the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF-‐-EN)], extract `UberWolf.exe` and `WolfDec.exe` into the same folder as the `.wolf` files.
  - First, open `UberWolf.exe`. Drag the `.wolf` file(s) onto the button at the top. If successful, a folder with the same name containing many small files will be generated.
  - If that fails, drag the `.wolf` file(s) onto the `WolfDec.exe` icon. This usually works.
  - You can select multiple `.wolf` files and drag them together to unpack them simultaneously.
  - If both methods fail, please explore other methods; this tutorial does not cover them in detail.
- After unpacking, delete the original `.wolf` files or move them to another directory.
- Ensure that the game folder (including subfolders) no longer contains any `.wolf` files.

## Upgrade Engine
- Download the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF-‐-EN)], extract the contents of `WOLF_RPG_Editor.zip` into the game directory.
  - Overwrite any existing files if prompted. Use `GamePro.exe` to launch the game from now on.
- Open `EditorPro.exe`. If a pop-up window appears asking to convert encoding (as shown below):
  - Click the button in the bottom-left corner to perform the encoding conversion.
  - After conversion, delete or move the automatically generated backup folder (e.g., "Backup_Before_Ver3").
  - If no pop-up appears, simply close the editor.

![01 (1)](https://github.com/user-attachments/assets/fb614ca4-eaac-42ba-89a4-f8f3957555bc)

## Extract Text
- For games made with the `WOLF` engine series, we use [[Translator++](https://dreamsavior.net/translator-plusplus)] (hereafter referred to as `T++`) to extract text.
- Currently, only the Patron version of `T++` supports this tutorial. The free version is expected to be updated within the month, at which point it should also support this process.
- Download `T++`, update it to the latest version, extract it to any directory, and run `Translator++.exe`.
- On the start screen, select `Create New Project` -> `Wolf RPG`. Choose `WolfTL`, navigate to the game directory you want to translate, and click `Create Project`.
- Depending on the game's size, it will take some time to read the game content. After the progress bar completes, click the `Close` button.
- Press `Ctrl + S` or click the save icon in the top-left corner to save the project file. Let's assume your project file is named `TPP.trans`.

## Create Glossary
- Please refer to the instructions in the [[Glossary](https://github.com/neavo/LinguaGacha/wiki/Glossary-‐-EN)] to create a glossary.
- In `LinguaGacha`, on the `Glossary` page, import your completed glossary file.

## Start Translation
- Copy the `TPP.trans` file into the `LinguaGacha` input folder.
- Start the translation process and wait for it to complete. The translated `TPP.trans` file will be saved in the output folder.

## Embed Text
- Open the translated `TPP.trans` file using `T++`.
- Click the `Export Project` button in the top-left toolbar, select `Export to folder`, and navigate to the game's root directory.
- Click the `Export File(s)` button and wait for the progress bar to finish.

## Modify Font
- Open `EditorPro.exe`, go to `ゲーム設定` (Game Settings) -> `ゲーム基本設定を開く` (Open Basic Game Settings). In the top-right `使用フォント` (Font Usage) area, enter `SimSun` (or a suitable common English font like Arial) in all four input fields.
  - Alternatively, download `LGBaseFont.zip` from the [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF-‐-EN)]. Extract `LGBaseFont.ttf` to the game's root directory and set the font to `LGBaseFont` for potentially better display results.
- Click OK; a confirmation message indicating game settings have been saved will appear.
- Launch the game to check if the localization is complete and if it runs correctly.
- Most games made with the `WOLF` engine series can be run directly after translation. There might be some untranslated UI text, but it's usually minor.
- If you require higher translation quality, please continue reading below.

## Text Proofreading and Translation Correction
- If you have higher standards for translation quality, you can use `T++` to proofread and correct the text.
- The main targets for proofreading include:
  - Translation errors:
    - Errors in conveying the original meaning.
  - Code errors:
    - The unique challenge of game text is the mix of text with style or control codes like `\c[1]` or `\n[2]`.
    - These codes usually need to be preserved exactly in the translated text. Errors can range from incorrect text styling to the game crashing.
    - The translator includes many optimizations for this, but due to the stochastic nature of AI translation and the variety of code formats, some errors might still occur.
  - Untranslated text (Missed translations), generally falling into two categories:
    - Text that should have been translated but was missed by the model.
      - Similar to code errors, some text intended for translation might be skipped due to the AI's randomness.
    - Text theoretically not requiring translation, but actually needing it.
      - To avoid the aforementioned code errors, the translator automatically identifies and skips certain text entries that theoretically don't need translation.
      - However, due to varying coding practices among game developers, these skipped entries sometimes contain text that *does* need translation.
      - These 'theoretically untranslatable' entries are tagged with labels like `red`, `blue`, `gold`.
      - You can focus your search for missed translations within these tags.
- Once you find text needing correction:
  - Correct it manually directly within `T++`.
  - Tag the text requiring correction with the `aqua` label, then place the `TPP.trans` file back into the input folder for re-translation. The translator will only process the tagged text.

## FAQ / Common Issues
- How to identify the game engine used:
  - You can refer to the video [[Identifying Several Game Engines (Part 1)](https://www.bilibili.com/video/BV1gx42127SX)] (Content likely in Chinese).
- Does running the game require `LinguaGacha` or other translation tools?
  - No. Embedded translation directly modifies the game's original files. Once the translation is done, the translation tools are no longer needed.
- The game doesn't run correctly after embedding the text.
  - While `LinguaGacha` can automatically handle most games, it's normal for a few games to require manual intervention.
  - This usually happens because some text that shouldn't have been translated was translated. Find the problematic text and revert it to fix the issue.
  - Finding the issue relies heavily on experience and intuition; there's no universal method. However, one general approach is:
    - The half-split method (Binary search approach): Try exporting only half of the files at a time. If the problem is resolved, the issue lies in the other half. Repeat this process, narrowing down the scope until you pinpoint the specific problematic entry/file.

## Related Tutorials
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLF-‐-EN)
- [Best Practices for High-Quality Translation of RPG Maker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker-‐-EN)