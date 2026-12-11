## 🎯 What This Guide Covers

Complete a full translation in five steps: configure a model → drop files in → let AGENT translate → collect deliverables → review and refine.

---

## 🛠️ 1. Configure a Model

On first launch, `LinguaGacha` preinstalls **`DeepSeek`** (`deepseek-flash`) as the default **`Main model`**:

1. Open **`Model management`** from the left sidebar
2. Choose and configure a provider (for a 1-minute setup, see [DeepSeek Quick Start](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN); for other cloud or local providers, see [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN))
3. Enter your **`API key`**, then click **`Edit`** → **`Test model`** on a model row to verify connectivity

> 💡 You can later assign separate models for planning, batch translation, audio/video recognition, and web search using the top usage slots in **`Model management`** or **`Submodels`** in the `AGENT` composer bar.

---

## 📦 2. Drop Files to Start a Project

On startup (or whenever you click **`Create project`** next to **`Projects`** in the sidebar), the app opens an **`Untitled`** temporary project—no multi-step wizard needed:

1. On the **`Untitled`** project's `AGENT` page, drag the **files or folder** you want to translate straight into the input box
2. Check the project language button at the bottom of the composer (e.g., `JA->EN`) to verify **`Source language`** and **`Target language`**
3. The input box automatically pre-fills a full workflow draft (identify and import translatable content → extract terminology → translate full text → review translation → export translations)
4. When you press Enter to send, the **`Untitled`** project is automatically promoted and saved as a formal `.lg` project (you can change the default save rule in [Function Settings](https://github.com/neavo/LinguaGacha/wiki/SettingsEN))

> 💡 Multiple projects can stay open and run in parallel. Use the sidebar to switch projects, rename them, or drag an existing `.lg` file to reopen it.
>
> 💡 Not sure whether your format is supported? Check [File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN).
>
> 💡 For specialized formats, see the dedicated guides: [Manga & Images](https://github.com/neavo/LinguaGacha/wiki/ImageEN) · [Audio & Video](https://github.com/neavo/LinguaGacha/wiki/MediaEN) · [Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN) · [RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN) · [Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN) · [WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN) · [RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN).

---

## 🤖 3. Let AGENT Run the Workflow

After you send the prompt, `AGENT` runs inspection, glossary extraction, translation, review, and export in order:

- **Pauses before key decisions**: Before project writes, ambiguous choices, or paid audio/video re-checks, a decision card appears for confirmation (with a 5-minute countdown that submits the default option if left unattended)
- **Safe background execution**: On Windows and macOS, closing the main window lets you **`Minimize`** to the system tray while tasks keep running; desktop notifications and alert sounds trigger whenever attention is needed or a run finishes
- **Steer anytime**: Messages sent while `AGENT` is busy are queued automatically, or click **`Send now`** to interrupt the current turn and redirect immediately

> 💡 For multi-project workspaces, per-project model binding, round navigation, approval modes, and skill management, see the [AGENT Guide](https://github.com/neavo/LinguaGacha/wiki/AgentEN).

---

## 📤 4. Collect Deliverables

The pre-filled draft exports automatically once review finishes. To export again after later edits:

- Click **`Instructions`** → **`Export translations`** in the `AGENT` composer (or simply tell `AGENT` `Help me export translations`)

By default, outputs are written next to the `.lg` project file (configurable in [Function Settings](https://github.com/neavo/LinguaGacha/wiki/SettingsEN)):

| Output Folder | Contents |
| :--- | :--- |
| **`{project name}_Translated`** | Final translated files (documents, subtitles, translated images, game writeback files, etc.) |
| **`{project name}_Translated_Bilingual`** | **Created only when needed**—generated when bilingual outputs exist (e.g., reading/novel `.txt`, `.epub`, subtitles, side-by-side comic comparisons, bilingual `.ass`, and audio bilingual `.mp4`); single-language game projects or non-reading `.txt` files will not create an empty folder |

---

## 🔎 5. Review & Next Steps

- **Spot-check and polish**: Open **`Workbench`** → **`Proofreading`** to inspect warnings and edit lines, or ask `AGENT` to fix issues in bulk and export again. See [Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)
- **Lock names and tone**: Put proper nouns in [Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN) and style guidance in [Custom Prompts](https://github.com/neavo/LinguaGacha/wiki/CustomPromptEN)
- **Updated game or source version**: Use `AGENT`'s **`Update files`** instruction inside the original project to preserve completed translations and translate only changes. See [FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN)
- **Translate without `AGENT`**: Built-in formats can also be batch-translated from **`Workbench`** or CLI. See [FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN#-can-i-translate-without-agent)
