## 🎯 What You Will Do

Translate a text completely with AI. This takes about ten minutes.

```mermaid
flowchart LR
  A(["Download the app"]) --> B("Set up a model")
  B --> C("Create a project")
  C --> D("Translate with AGENT")
  D --> E(["Generate Translation"])
```

## 🧰 Before You Start

- A Windows, macOS, or Linux computer
- An API key for an AI model. For beginners, we recommend [[DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN)]
- The files to translate. For supported formats, see [[File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN)]

> 💡 Subtitles, e-books, and Markdown can be used directly. For games, read the related engine tutorial first, for example [[RPGMaker](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)]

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

1. Open `Project Home`
2. Drag the files or folder into `Create Project`
3. Select where to save the `.lg` project file
4. Click `Create Project`

> ✅ Result: the app opens the project, and the files show on the `Workbench`
>
> 💡 The `.lg` file keeps the source text, translations, and all rules. You do not need the source files after this

### 4. Set the Languages

1. Open `Basic Settings`
2. Select the `Source Language` and `Target Language`. The default is Japanese to Chinese

### 5. Translate with AGENT

1. Open `AGENT`
2. Select the `AGENT Model` in the bottom action bar
3. Click the three suggested instructions in sequence:

| Step | Instruction | Purpose |
|:---:|:---|:---|
| ① | `Help me extract terminology` | Keeps names and places consistent. Recommended |
| ② | `Help me translate the full text` | Translates all text |
| ③ | `Help me review and correct the translation` | Finds and corrects errors. Recommended |

> 💡 AGENT asks for approval before it writes data. To skip this, switch to `Automatic approval` in the bottom action bar

### 6. Generate the Translation

1. Click `Generate Translation`
2. Open the folder of the `.lg` file to see the result:

| Folder | Content |
|:---|:---|
| `{project name}_Translated` | Translated files |
| `{project name}_Translated_Bilingual` | Bilingual versions of subtitles and e-books |

> ✅ Result: the translated files contain the translation
>
> 💡 Game text must also go back into the game. See the related engine tutorial

## 🆘 Troubleshooting

Give AGENT a screenshot and describe the problem in a few words:

```text
This text is not translated, here is the screenshot, find it and translate it
```

## 📚 Next

- Check translations manually: [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)]
- Learn more about AGENT: [[AGENT](https://github.com/neavo/LinguaGacha/wiki/AgentEN)]
- Translate without AGENT: on the `Workbench`, click `Translation` - `Start Translation`. The quality then depends on rules that you maintain, such as the [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)]
