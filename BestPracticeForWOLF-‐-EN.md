## Preface
- Before reading the advanced tutorial series,
- Please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] and actually run through the translation process.

## Overview
- In the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)], we introduced the process of using [[MTool](https://mtool.app)] for fool-proof game localization.
- However, when [[MTool](https://mtool.app)] exports text, it splits sentences into several clauses or phrases, for example:
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```
- If you directly translate these fragmented phrases, you will often get incorrect results and lower translation quality because of the missing subjects and other linguistic elements.
- This tutorial will introduce another "in-context localization" method that can achieve better translation quality and does not require relying on `MTool` to run the game.

## Download Translator
- Download the latest version of `LinguaGacha` from the [[Release Page]](https://github.com/neavo/LinguaGacha/releases), and refer to the introduction in the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] for settings.

## Data Unpacking
- If there are files with the `.wolf` extension in the game's `root directory` or `.\data (and its subfolders)`, you need to unpack the data first. If not, you can skip this step.
- Download [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)], and extract `UberWolf.exe` and `WolfDec.exe` to the same folder as the `.wolf` files.
  - First, open `UberWolf.exe`, drag the `.wolf` file onto the button at the top. If unpacking is successful, a folder with the same name containing many small files will be generated.
  - If it fails, drag the `.wolf` file onto the icon of `WolfDec.exe`. This usually solves the unpacking issue.
  - You can select and drag multiple `.wolf` files at once for batch unpacking.
  - If both methods fail to unpack, please explore other methods yourself. This tutorial will not elaborate on them.
- After unpacking, delete or move these `.wolf` files to another directory.
- Ensure that the game folder (including subfolders) does not contain any `.wolf` files.

## Engine Upgrade
- Download [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)], and extract the two files in `WOLF_RPG_Editor.zip` to the game directory, overwriting the files with the same name.
- Open `Editor.exe` and observe whether a window pops up prompting for encoding conversion.
  - If a window pops up, click the `Execute button` to perform encoding conversion. After the conversion is complete,
  - Please delete or move the automatically generated backup folder "Backup_Before_Ver3".
  - If no window pops up, just close the editor.

![QQ截图20250324002203](https://github.com/user-attachments/assets/5c11ca2f-7175-4d0f-91dc-ddb58fa325e6)

## Text Extraction
- For games made with the `WOLF` series engine, we choose [[Translator++](https://dreamsavior.net/translator-plusplus)] (hereinafter referred to as `T++`) to extract text.
- Download `T++` from the [[Download Page]](https://github.com/neavo/LinguaGachaAssets/releases/tag/Translator%2B%2B), extract it to any directory, and double-click `Translator++.exe` to run the application.
- In the start interface, select `Create New Project` - `Wolf RPG`, locate the game directory to be translated, and click `Create Project`.
- Depending on the amount of game content, it will take some time to read the game content. After the progress bar is finished, click the `Close` button.
- Press the shortcut key `Ctrl + S` or click the save button in the upper left corner of the interface to name the project file. Here, we assume your project file is named `TPP.trans`.

## Create Glossary
- Please refer to the instructions in [[Glossary](https://github.com/neavo/LinguaGacha/wiki/Glossary)] to create a glossary.
- In `LinguaGacha` - `Glossary` page, import the created glossary file.

## Start Translation
- Copy the `TPP.trans` file to the input folder of `LinguaGacha`.
- Start translation and wait for the translation to complete. The translated `TPP.trans` will be saved in the output folder.

## Embed Text
- Use `T++` to open the translated `TPP.trans`.
- Click the `Export Project` button on the toolbar in the upper left corner, select `Export to Folder`, and locate the game root directory.
- In `Export Settings`, change `Maximum number of line in message box` to 0.
- Click the `Export Files` button and wait for the progress bar to finish.

## Modify Font
- Open 'Editor.exe', `Game Settings` - `Game Preferences`, and set all four fonts in the `Use Font` area to `SimSun` (宋体).
 - Alternatively, download `LGBaseFont.zip` from [[WOLF Toolset](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)], and then extract `LGBaseFont.ttf` to the game root directory.
 - Then set all font settings to `LGBaseFont` to get a better display effect.
- Click OK, and the game information will be saved.
- Enter the game to see if the localization is complete and if it can run normally.
- Most games made with the `WOLF` series engine can run directly after translation. There may be a small amount of untranslated UI text, but it is generally harmless.
- If you have higher requirements for translation quality, please continue reading below.

## Text Proofreading and Translation Correction
- If you have higher requirements for translation quality, you can use `T++` to proofread and correct the text.
- The targets of proofreading mainly include the following categories:
  - Translation errors:
    - Literal meaning
  - Code errors:
    - The biggest peculiarity of game text is that some style or control codes like `\c[1]` `\n[2]` are mixed in the text.
    - These codes need to be preserved as they are in the translation in most cases. If there are errors, it may cause text style errors at least, and the game may not run at worst.
    - The translator has also made many optimizations in this regard, but due to the randomness of AI translation and the diversity of codes, there will be some omissions more or less.
  - Missing translation, roughly divided into two categories:
    - Needs translation but model missed translation
      - Similar to code errors, some text should have been translated, but because of the randomness of AI translation, it was not actually translated.
    - Theoretically does not need translation but actually needs translation
      - In order to avoid the aforementioned code errors, the translator will automatically identify and skip some text entries that theoretically do not need to be translated.
      - However, due to the different coding habits of game developers, sometimes there are also some entries that actually need to be translated mixed in.
      - These entries that are `theoretically do not need to be translated` will be labeled with `red` `blue` `gold` tags.
      - You can focus on finding targets in these tags.
- After finding the targets that need to be proofread and corrected:
  - Manually correct them directly in `T++`.
  - Tag the text that needs to be corrected with a `aqua` tag, and then put it back into the input folder for translation. The translator will only translate this part of the text.

## Common Issues
- How to identify the engine used by the game:
  - You can refer to the video [[Identification of Several Game Engines (Part 1)](https://www.bilibili.com/video/BV1gx42127SX)]
- Does the game need `LinguaGacha` or other translation tools to run after embedding text?
  - No, in-context translation directly modifies the original files of the game. After the translation is completed, translation tools are no longer needed.
- The game cannot run normally after embedding text.
  - Although `LinguaGacha` can now automatically process most games, it is normal that a small number of games cannot be fully automatically processed.
  - This situation is generally caused by the translation of some text that should not be translated. Please find the text that caused the problem and restore it to solve the problem.
  - Finding the problem mainly relies on experience and intuition. There is no universal rule, but there is tentatively a method that can be considered universal:
    - Bisection method, that is, export only half of the files at a time. If the problem is solved, then the problematic text is in the other half, and so on, until the specific problem point is found.