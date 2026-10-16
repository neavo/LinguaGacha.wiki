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
- Skipped content can contain text that the player sees, such as UI text that a plugin draws. If you find untranslated text after embedding, see `Troubleshooting` below

## Generate and Embed the Translation
- Click `Generate Translation`. The translation is saved in the `{project name}_Translated/{game folder name}/` folder
- Copy all contents of that folder into the game folder and overwrite files with the same names
- Start the game and check that the translation shows and that the game runs correctly

## Troubleshooting
- For any problem that you find in the game, such as untranslated text, errors, garbled text or boxes, or misaligned text, take a screenshot and give it to AGENT:
  - Drag the screenshot into the `AGENT` input box and describe the problem in a few words
  - `This UI text is not translated, here is the screenshot, find it and translate it`
  - `The game shows an error, here is the screenshot, help me find the translations that cause it`
  - `The text in the game shows as boxes, here is the screenshot, how do I fix it`
- With the `rpgmaker` skill, AGENT finds the related items, for example UI text in plugin parameters, or names that conditional branches compare or plugins read, and suggests corrections
- After AGENT corrects them, `Generate Translation` again and copy it over the game folder
- Notes:
  - Text that shows as boxes or blank usually means that the default font of the game has no characters for the target language. Replace the font, for example with [[LGBaseFont](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)]
  - To restore the original game, copy the files from `backup_lg` over the game folder

## FAQ
- How do I identify the game engine?
  - Drag the game folder into `Create Project`. If it is an `RPG Maker` game, the app identifies it automatically
  - You can also give AGENT a screenshot of the game folder: `This is the game folder, tell me which engine it uses and which tutorial to read`
- Does the game need `LinguaGacha` or another translation tool to run?
  - No. The embedded translation changes the game data files directly. After translation, you do not need a translation tool
- I still use the old `Translator++` workflow
  - `LinguaGacha` still supports `Translator++` project files (`.trans`), but for `RPG Maker` games we recommend the native import

## Related Tutorials
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFEN)
- [Best Practices for High-Quality Translation of RenPy Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)
- [Best Practices for High-Quality Translation of RPGMaker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)
