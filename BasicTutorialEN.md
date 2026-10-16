## Overview
- Estimated time: about ten minutes. We assume that you know basic computer operations.
- This tutorial helps you complete an AI translation from start to end as quickly as possible.
- The recommended workflow is: let `AGENT` do `terminology extraction`, `full-text translation`, and `review`, then generate the translation.

```mermaid
flowchart LR
  A(["Download the app"]) --> B("Set up a model")
  B --> C("Create a project")
  C --> D("AGENT extracts terminology")
  D --> E("AGENT translates the full text")
  E --> F("AGENT reviews the translation")
  F --> G(["Generate Translation"])
```

## Download the App
- Download the latest version of `LinguaGacha` from the [[Releases page](https://github.com/neavo/LinguaGacha/releases)]
  - Windows: download `*_Windows_x64.zip` or `*_Windows_arm64.zip` for your CPU, extract it, and double-click `app.exe`
  - macOS: download the `*.dmg` and drag the app to Applications. Before the first start, run `sudo xattr -rd com.apple.quarantine /Applications/LinguaGacha.app` in Terminal
  - Linux: download the `*.AppImage`, run `chmod +x LinguaGacha*.AppImage`, then start it

## Set Up a Model
- Open the `Model Management` page, select a preset model, and enter the `API Key`
  - For beginners, we recommend `DeepSeek`: it is fast, gives good results, and needs no GPU. See [[DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN)]
  - For other models, see [[Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN)]
- Click `Test` to make sure that the API works
- You only need to do these steps one time

## Prepare the Text
- `Subtitles`, `e-books`, and `Markdown documents` usually need no preparation
- For `RPG Maker` games (XP, VX, VX Ace, MV, MZ), you can select the game folder directly. See [[RPGMaker Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)]
- For other games, export the text with a tool first, for example [[MTool](https://mtool.app)], [[SExtractor](https://github.com/satan53x/SExtractor)], or [[Translator++](https://dreamsavior.net/translator-plusplus)]
- For all supported formats, see [[File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN)]

## Create a Project
- Open `Project Home`. In the `Create Project` area, click or drag in the files or folder to translate
- Select where to save the project file (`.lg`), then click `Create Project`
  - You can change the default behavior in `Basic Settings` - `Project Save Location`
- After the project is created, you no longer need the source files. The `.lg` file keeps all source text, translations, and rules
- Later, you can continue your work from the `Open Project` area of `Project Home`

## Set the Languages
- Open the `Basic Settings` page and set the `Source Language` and `Target Language`. The default is from `Japanese` to `Chinese`

## Translate with AGENT
- Open the `AGENT` page and select the `AGENT Model` in the bottom action bar
- Click the suggested instructions one by one, or describe the task in your own words:
  - `Help me extract terminology`　`👈👈 Optional but recommended, important for quality`
  - `Help me translate the full text`
  - `Help me review and correct the translation`　`👈👈 Optional but recommended, important for quality`
- AGENT asks for approval before it writes project data. You can approve each write, or switch to `Automatic approval`
- For more information, see [[AGENT](https://github.com/neavo/LinguaGacha/wiki/AgentEN)]

> If you do not want to use AGENT, you can also click `Translation` - `Start Translation` on the `Workbench` page for batch translation. In this case, the quality depends on rules that you maintain yourself, such as the [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)]

## Generate the Translation
- Click `Generate Translation` in the AGENT bottom action bar or on the `Workbench`
  - If proofreading warnings remain, the app recommends an AGENT review first. You can also continue
- The translation is saved in the folder of the project file (`.lg`):
  - `{project name}_Translated`: translated files
  - `{project name}_Translated_Bilingual`: bilingual files for subtitles and e-books
  - If the folder already exists, a timestamp suffix is added so that earlier results are not overwritten
- For game text, import the result back into the game with the tool that you used for extraction, for example:
  - `MTool`: copy the translated `ManualTransFile.json` to the game folder, then click `Load Translation File` on the `Translation` tab of `MTool`
  - `RPG Maker`: copy the game files from the output folder over the game folder. See [[RPGMaker Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)]

## Next Steps
- To check and edit translations manually, see [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)]
- To improve quality further, see [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)], [[Text Preserve](https://github.com/neavo/LinguaGacha/wiki/TextPreserveEN)], and [[Text Replacement](https://github.com/neavo/LinguaGacha/wiki/ReplacementEN)]
