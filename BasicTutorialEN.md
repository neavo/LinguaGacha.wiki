## 🎯 What This Guide Covers

Complete a full translation in five steps: configure a model → create a project and drop files in → let `AGENT` run the workflow → collect deliverables → review and refine.

---

## 🛠️ 1. Configure a Model

On first launch, `LinguaGacha` preinstalls **`DeepSeek`** (default model `deepseek-flash`) as the default **`Main model`**:

1. Open **`Model management`** from the left sidebar
2. Choose and configure a provider (for a quick start, see [DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN); for other cloud providers, account sign-in, or local models, see [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN))
3. Enter your **`API key`**, then click **`Edit`** → **`Test model`** on a model row and confirm the test succeeds

> 💡 You can later assign separate models for batch translation, audio/video re-checks, and web search using the top usage slots in **`Model management`** or **`Submodels`** in the `AGENT` composer bar.

---

## 📦 2. Create a Project & Drop Files In

On startup, the app opens an **`Untitled`** temporary project automatically. To start a new project anytime, click **`Create project`** next to **`Projects`** in the sidebar, choose **`Source language`** and **`Target language`** in the dialog, and enter the new **`Untitled`** project:

1. On the **`Untitled`** project's `AGENT` page, drag the **files or folder** you want to translate directly into the input box
2. Check the project language button at the bottom of the composer (e.g., `ALL->ZH`) to verify **`Source language`** (defaults to `ALL`; set a specific language only to pre-filter imports) and **`Target language`**
3. The input box automatically pre-fills a complete workflow draft (identify and import translatable content → extract terminology → translate full text → review translation → export translations)
4. Press Enter to send—the **`Untitled`** project is automatically saved as a formal `.lg` project and starts running (default save rules can be changed in [Function Settings](https://github.com/neavo/LinguaGacha/wiki/SettingsEN))

> 💡 Multiple projects can stay open and run in parallel. Use the sidebar to switch projects, rename them, or drag an existing `.lg` file to reopen it.
>
> 💡 Not sure how your file format is handled? Check [File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN).
>
> 💡 For specialized formats, see the dedicated guides: [Manga & Images](https://github.com/neavo/LinguaGacha/wiki/ImageEN) · [Audio & Video](https://github.com/neavo/LinguaGacha/wiki/MediaEN) · [Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN) · [RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN) · [Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN) · [WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN) · [RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN).

---

## 🤖 3. Let `AGENT` Run the Workflow

Once sent, `AGENT` runs inspection, glossary extraction, translation, review, and export in order—without interrupting you for per-batch project write approvals:

- **Pauses only at key decisions**: When facing genuine ambiguity, backup confirmation before modifying a game directory, archive priority choices, or paid audio/video re-checks, a **question card** appears (with a 5-minute countdown that submits the default option if unattended)
- **Safe background execution**: On Windows and macOS, closing the main window lets you **`Minimize`** to the system tray while tasks keep running; desktop notifications and alert sounds trigger whenever any unfocused project needs input, finishes, or errors
- **Steer anytime**: Messages sent while `AGENT` is busy queue automatically, or click **`Send now`** to interrupt the current turn and redirect immediately

> 💡 For chat controls, starting a fresh conversation with **`New task`**, per-project model binding, and skill management, see the [AGENT Guide](https://github.com/neavo/LinguaGacha/wiki/AgentEN).

---

## 📤 4. Collect Deliverables

The pre-filled workflow exports automatically once review passes. To export again after later edits:

- Click **`Instructions`** → **`Export translations`** in the `AGENT` composer bar (or simply ask `AGENT` to export translations)

By default, outputs are written next to the `.lg` project file (configurable in [Function Settings](https://github.com/neavo/LinguaGacha/wiki/SettingsEN)):

| Output Folder | Contents & Generation Rule |
| :--- | :--- |
| **`{project name}_Translated`** | Final single-language deliverables (documents, subtitles, translated images, game writeback files, etc.) |
| **`{project name}_Translated_Bilingual`** | **Created only when needed**—generated when bilingual outputs exist (e.g., novel/reading `.txt`, `.epub`, subtitles & lyrics, side-by-side comic comparisons, bilingual `.ass`, and audio bilingual `.mp4`); game text or non-reading `.txt` files will not create an empty folder |

---

## 🔎 5. Review & Next Steps

- **Spot-check and polish**: Open **`Workbench`** → **`Proofreading`** to inspect warnings, filter lines, and make targeted edits; ask `AGENT` for broad fixes, then export again. See [Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)
- **Lock names and style**: Put proper nouns in [Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN) and tone, address, or punctuation rules in [Custom Prompts](https://github.com/neavo/LinguaGacha/wiki/CustomPromptEN)
- **Updated source or game version**: Use `AGENT`'s **`Update files`** instruction inside the original project to preserve existing translations and translate only changes. See [FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN#-can-i-keep-existing-translations-when-a-game-or-file-updates)
- **Translate without `AGENT`**: Built-in direct formats can also be batch-translated from **`Workbench`** or CLI. See [FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN#-can-i-translate-without-agent)
