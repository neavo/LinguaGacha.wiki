## Preface
- Before reading the advanced tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] and actually run through the translation process.

## Overview
- In the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)], we introduced the process of using [[MTool](https://mtool.app)] for a straightforward game localization.
- However, when exporting text, [[MTool](https://mtool.app)] splits sentences into several clauses or phrases, for example:
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```
- If these fragmented phrases are translated directly, the translation quality will be low due to the lack of subjects and other morphemes, often leading to incorrect results.
- This tutorial will introduce another method that can achieve better translation quality and does not require `MTool` to run the game: `Embedded Localization`.

## Extracting Text
- For games made with the `RPGMaker` series engine, we choose [Translator++](https://dreamsavior.net/translator-plusplus) to extract the text.
- Download `Translator++` (hereinafter referred to as `T++`), the free version is sufficient. Unzip it to any directory and double-click `Translator++.exe` to run the application.
- On the start screen, select `Create New Project` - `RPGMaker Parser v2`, navigate to the directory of the game to be translated, and click `Create Project`.
- Depending on the amount of game content, it takes some time to read the game content. After the progress bar is complete, click the `Close` button.
- If a prompt box pops up asking `Do you also want to load JavaScript files?`, click the right button `I Know the risk, Proceed!`.
- Press `Ctrl + S` or click the save button in the upper left corner of the interface to give the project file a name. Here we assume your project file is called `TPP.trans`.

## Creating a Glossary
- Please refer to the instructions in [Advanced Tutorial - Glossary](https://github.com/neavo/LinguaGacha/wiki/%E6%9C%AF%E8%AF%AD%E8%A1%A8) to create a glossary.
- On the `LinguaGacha` - `Glossary` page, import the completed glossary file.

## Importing Character Name Restoration Data
- If the target game is not `RPGMaker MV/MZ` engine, you can skip this step.
- Please refer to the instructions in [Advanced Tutorial - Text Replacement](https://github.com/neavo/LinguaGacha/wiki/%E6%96%87%E6%9C%AC%E6%9B%BF%E6%8D%A2) to find `Actors.json`.
- On the `LinguaGacha` - `Pre-translation Replacement` page, import the `Actors.json` file.

## Start Translation
- Copy the `TPP.trans` file to the input folder of `LinguaGacha`.
- Start the translation and wait for it to complete. The translated `TPP.trans` will be saved in the output folder.

## Embedding Text
- Open the translated `TPP.trans` with `T++`.
- Click the `Export Project` button on the toolbar in the upper left corner, select `Export to Folder`, and navigate to the export path.
  - If there is a subfolder named `www` in the `Game Folder`, select `www` as the export target.
  - If there is no subfolder named `www` in the `Game Folder`, select the `Game Folder` directly as the export target.
- Click the `Export Files` button and wait for the progress bar to finish.
- Enter the game to see if the localization is complete and if it can run normally.
- Most games made with the `RPGMaker` series engine can run directly after translation. There may be a small amount of UI text that is not translated, but it generally does not affect the overall experience.
- If you have higher requirements for translation quality, please continue reading.

## Text Proofreading and Translation Correction
- If you have higher requirements for translation quality, you can use `T++` to proofread and correct the text.
- The main targets of proofreading include the following categories:
  - Translation errors: literal meaning.
  - Code errors:
    - The biggest peculiarity of game text is that it is mixed with styles or control codes such as `\c[1]` and `\n[2]`.
    - In most cases, these codes need to be retained as they are in the translation. If there are errors, the text style may be incorrect at best, and the game may not run at worst.
    - The translator has also made many optimizations in this regard, but due to the randomness of AI translation and the diversity of codes, there will be more or less some omissions.
  - Untranslated text, divided into two categories:
    - Text that should be translated but was missed by the model.
      - Similar to code errors, some text should have been translated, but due to the randomness of AI translation, it was not actually translated.
    - Text that theoretically does not need to be translated but actually needs to be translated.
      - To avoid the aforementioned code errors, the translator automatically recognizes and skips some text entries that theoretically do not need to be translated.
      - However, due to the different coding habits of game developers, sometimes some entries that actually need to be translated are also mixed in.
      - These entries that `theoretically do not need to be translated` are tagged with `red`, `blue`, or `gold`.
      - You can focus on finding the target in these tags.
- Find the target that needs proofreading and correction:
  - You can choose to manually correct it directly in `T++`.
  - You can also tag the text that needs to be corrected with `aqua` and put it back into the input folder for translation. The translator will only translate this part of the text.

## Frequently Asked Questions
- How to identify the engine used by the game:
  - You can refer to the video [[Identifying Several Game Engines (Part 1)](https://www.bilibili.com/video/BV1gx42127SX)].
- Does the game need `T++` to run?
  - No, embedded translation directly modifies the original files of the game. Once the translation is complete, the translation tool is no longer needed.
- After embedding the text, the game does not run normally.
  - Although `LinguaGacha` can now automatically handle most games, it is normal that a small number of games cannot be fully automatically processed.
  - This situation is generally caused by some text that should not be translated being translated. Please find the text that caused the problem, restore it, and the problem can be solved.
  - Finding the problem mainly depends on experience and intuition. There is no general rule, but there is a general method:
    - The bisection method, that is, export only half of the files at a time. If the problem is solved, then the problematic text is in the other half, and so on, until the specific problem point is found.