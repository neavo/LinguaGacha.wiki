## Preface
- Before you read the advanced tutorials, read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and complete one translation

## Overview
- `LinguaGacha` supports `RPG Maker XP`, `VX`, `VX Ace`, `MV`, and `MZ` games natively. You do not need `MTool` or `Translator++` to extract the text
- After translation, the app generates game files. Copy them over the game folder to get an embedded translation. The game does not need a translation tool to run
- With the built-in `rpgmaker` skill, `AGENT` can process control codes, name boxes, choice branches, plugin parameters, and other game-specific text

```mermaid
flowchart LR
  A(["Prepare a clean game"]) --> B("Create a project from the game folder")
  B --> C("AGENT extracts terminology")
  C --> D("AGENT translates and reviews")
  D --> E("Generate Translation")
  E --> F(["Copy over the game folder"])
```

## Prepare the Game
- Use a clean copy of the game. Games that `MTool` has injected into, or that are already translated, cannot be used
- We recommend that you make a full copy of the game folder and work on the copy
- These game forms are supported without manual unpacking:
  - `MV`, `MZ`: an unpacked `data` folder (including `www/data`), or a `Game.exe` packed with `Enigma Virtual Box`
  - `XP`, `VX`, `VX Ace`: an unpacked `Data` folder, or `.rgssad`, `.rgss2a`, or `.rgss3a` archives

## Create a Project
- In `Project Home` - `Create Project`, select the game folder. You can also select the game's `Game.exe`
  - If the folder has more than one packed entry, select the `.exe` that you want to translate
- When the project is created, the app:
  - Creates a `backup_lg` folder in the game folder and keeps the original game files in it
  - Unpacks packed data when necessary, so that the game can run with the translated data
- Keep the `backup_lg` folder. It is the source baseline for later imports
  - If new source files are added to a game folder that was already imported, create the project again from a new game folder

## Make a Glossary
- In `AGENT`, click `Help me extract terminology`. AGENT extracts proper nouns from actors, maps, items, and other data
- You can also make or import a glossary manually. See [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)]
- After extraction, check the actor names and genders

## Translate
- In `AGENT`, click `Help me translate the full text`, then click `Help me review and correct the translation`
- AGENT loads the `rpgmaker` skill automatically and processes text by the engine rules:
  - Translated by default: dialog, scrolling text, choices, database names and descriptions, system terms, map display names, and more
  - Skipped by default: database `note` fields, event comments, plugin parameters, and strings in scripts
- Items that are skipped by default can also contain text that the player sees, for example UI text that a plugin draws
  - You can ask AGENT to check them: `Check the plugin parameters for UI text that needs translation`
  - You can also filter items with the `Rule Skipped` status on the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page and process them manually
  - Before you release such text for translation, make sure that the program does not use it for comparisons or lookups. If it does, the game can fail

## Generate and Embed the Translation
- Click `Generate Translation`. The translation is saved in the `{project name}_Translated/{game folder name}/` folder
- Copy all contents of that folder into the game folder and overwrite files with the same names
- Start the game and check that the translation shows and that the game runs correctly

## Font Problems
- The default font of some games has no characters for the target language. Translated text then shows as boxes or blank
- Drag a screenshot of the display problem into the `AGENT` input box and let AGENT explain how to replace the font. The method depends on the engine and plugins
- You can use [[LGBaseFont](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] as the replacement font

## FAQ
- How do I identify the game engine?
  - See the video [[Identifying Several Game Engines (Part 1)](https://www.bilibili.com/video/BV1gx42127SX)]
- Does the game need `LinguaGacha` or another translation tool to run?
  - No. The embedded translation changes the game data files directly. After translation, you do not need a translation tool
- The game does not run correctly after I embed the translation
  - Usually, text that the program uses was translated, for example an actor name that a conditional branch compares, or a parameter that a plugin reads
  - Drag a screenshot of the error or the abnormal screen into the `AGENT` input box: `The game shows an error, here is the screenshot, help me find the translations that cause it`
  - With the `rpgmaker` skill, AGENT checks text that the program uses, such as name dependencies, conditional branch comparisons, and plugin parameters, and suggests corrections
  - To restore the original game, copy the files from `backup_lg` over the game folder
- I still use the old `Translator++` workflow
  - `LinguaGacha` still supports `Translator++` project files (`.trans`), but for `RPG Maker` games we recommend the native import

## Related Tutorials
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFEN)
- [Best Practices for High-Quality Translation of RenPy Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)
- [Best Practices for High-Quality Translation of RPGMaker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)
