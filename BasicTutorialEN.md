## 🎯 What You Will Do

Translate a text completely with AI. The first setup takes about ten minutes.

```mermaid
flowchart LR
  A(["Download the app"]) --> B("Set up a model")
  B --> C("Create a project")
  C --> D("Translate with AGENT")
  D --> E(["Generate Translation"])
```

## 🧭 Select the Correct Tutorial

| What you translate | Where to go |
|:---|:---|
| Subtitles, e-books, PDF, Markdown, or exported game text | Continue below 👇 |
| Other games or formats, for example `Unity` `Kirikiri` `Bakin` | Continue below 👇. AGENT identifies and processes them automatically |
| Godot games | [[Godot Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN)] |
| RenPy games | [[RenPy Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)] |
| Tyrano games | [[Tyrano Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN)] |
| WOLFRPG games | [[WOLFRPG Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN)] |
| RPGMAKER games | [[RPGMAKER Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)] |

## 🧰 Before You Start

- An API key for an AI model. For beginners, we recommend [[DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN)]
- The files to translate. For supported formats, see [[File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN)]

## 🚀 Steps

### 1. Download and Start the App

Download the version for your system from the [[Releases page](https://github.com/neavo/LinguaGacha/releases)]:

| System | Download | Start |
|:---|:---|:---|
| Windows | `*_Windows_x64.zip` or `*_Windows_arm64.zip` | Extract, then double-click `app.exe` |
| macOS | `*.dmg` | Drag to `Applications`, then double-click it |
| Linux | `*.AppImage` | Run `chmod +x LinguaGacha*.AppImage`, then start it |

> 🍎 Before the first start on macOS, run this command in Terminal:

```bash
sudo xattr -rd com.apple.quarantine /Applications/LinguaGacha.app
```

### 2. Set Up a Model

1. Open `Model Management`
2. Select a preset model, for example `DeepSeek`
3. Enter the `API Key` in `Basic Settings`
4. Click `Test`

> ✅ Result: the test succeeds. You do not need to do this step again

### 3. Create a Project

1. Open `AGENT`. The app starts on this page
2. Drag the files or folder onto the page
3. In `Project Languages`, confirm the `Source Language` and `Target Language`. The default is Japanese to Chinese
4. Select where to save the `.lg` project file

> ✅ Result: the app opens the project, and the AGENT input box already contains the import paths and the translation steps
>
> 💡 The `.lg` file keeps the source text, translations, and all rules. You do not need the source files after this
>
> 💡 If another project is open, first click `Instructions` - `Close` below the input box
>
> 💡 To change the languages later, click the language button in the bottom action bar, for example `JA->ZH`. To change the save locations, see [[Function Settings](https://github.com/neavo/LinguaGacha/wiki/SettingsEN)]

### 4. Translate with AGENT

1. Select the `AGENT Model` in the bottom action bar. We recommend a flagship model that supports thinking
2. Press Enter. AGENT does these steps in sequence:

| Step | Instruction | Purpose |
|:---:|:---|:---|
| ① | Import the files | Finds the translatable content and adds it to the project |
| ② | `Extract terminology` | Keeps names and places consistent |
| ③ | `Translate the full text` | Translates all text |
| ④ | `Review the translation` | Finds and corrects errors |

> 💡 AGENT asks for approval before it writes data. To skip this, switch to `Automatic approval` in the bottom action bar

### 5. Generate the Translation

1. Click `Instructions` - `Generate Translation`, or click `Generate Translation` on the `Workbench`
2. Open the folder of the `.lg` file to see the result:

| Folder | Content |
|:---|:---|
| `{project name}_Translated` | Translated files |
| `{project name}_Translated_Bilingual` | Bilingual versions of subtitles and e-books |

> ✅ Result: the translated files contain the translation
>
> 💡 Exported game text must also go back into the game. Use the tool that exported it
>
> 💡 For formats that the app cannot process directly, AGENT writes its own programs to extract and write back the text. For these projects, tell AGENT `Help me generate all translations`

## 🔧 Troubleshooting

Give AGENT a screenshot and describe the problem in a few words:

```text
This text is not translated, here is the screenshot, find it and translate it
```

## 📚 Next

- Check translations manually: [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)]
- Learn more about AGENT: [[AGENT](https://github.com/neavo/LinguaGacha/wiki/AgentEN)]
- Translate without AGENT: on the `Workbench`, click `Translation` - `Start Translation`, then select `Translate Directly`. The quality then depends on rules that you maintain, such as the [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)]
