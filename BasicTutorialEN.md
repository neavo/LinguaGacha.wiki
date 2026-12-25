## 🎯 What This Guide Covers

Complete a high-quality translation in five steps: configure a model → create a project and drop files in → let `AGENT` run the workflow → collect deliverables → review and refine.

---

## 🛠️ 1. Configure a Model

On first launch, `LinguaGacha` preinstalls **`DeepSeek`** (`deepseek-flash`) as the default **`Main model`**:

1. Open **`Model management`** in the left sidebar
2. Pick and configure a provider (1-minute setup: [DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN); `OpenAI`, `Gemini`, `ChatGPT` sign-in, or local models: [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN))
3. Enter your **`API key`**, click **`Edit`** → **`Test model`** on the model row, and confirm the test passes

> 💡 For comics/images or `PDF`s, choose a strong vision **`Main model`** from the **`GPT` / `Gemini`** series. You can also assign dedicated submodels for batch translation, audio/video re-checks, and web search in the top slots or `AGENT` **`Submodels`**.

---

## 📦 2. Create a Project & Drop Files In

Launching the app prepares a pinned **`Untitled`** temporary project automatically (or click **`Create project`** in the sidebar anytime to pick languages for a new project):

1. On the `AGENT` page of the **`Untitled`** project, drag the **files or folder** you want to translate into the input box
2. Check the language button in the bottom bar (e.g., `ALL->EN`): leaving **`Source language`** at **`ALL`** works for most inputs (set a specific language only to pre-filter imports), and verify **`Target language`**
3. The composer pre-fills the standard end-to-end request (identify & import → extract terminology → translate full text → review translation → export translations)
4. Press Enter to promote it to a `.lg` project and start (default save locations can be changed in [Function Settings](https://github.com/neavo/LinguaGacha/wiki/SettingsEN))

> 💡 Multiple projects can run in parallel. For format coverage see [File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN), or jump to dedicated guides: [Manga & Images](https://github.com/neavo/LinguaGacha/wiki/ImageEN) · [Audio & Video](https://github.com/neavo/LinguaGacha/wiki/MediaEN) · [Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN) · [RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN) · [Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN) · [WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN) · [RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN).

---

## 🤖 3. Let `AGENT` Run the Workflow

Once sent, `AGENT` (alongside parallel **`Subagents`** where applicable) runs inspection, terminology extraction, translation, review, and export automatically without per-batch approval popups:

- **Pauses only at key decisions**: A **question card** appears only for genuine ambiguity, game-folder backup confirmation, pack priority choices, or paid audio/video re-checks (with a 5-minute countdown that picks the first recommended option if unattended)
- **Runs safely in the background**: On Windows and macOS, closing the window lets you **`Minimize`** to the system tray; desktop notifications and alert sounds trigger whenever an unfocused project needs input, finishes, or errors
- **Queue or steer anytime**: Send follow-up messages to queue them, or click **`Send now`** to interrupt the current turn immediately

> 💡 For composer controls, inspecting **`Subagents`**, starting fresh via **`New task`**, and managing skills, see the [AGENT Guide](https://github.com/neavo/LinguaGacha/wiki/AgentEN).

---

## 📤 4. Collect Deliverables

The standard workflow exports automatically after review. To re-export after manual tweaks, click **`Instructions`** → **`Export translations`** in the `AGENT` composer bar.

By default, deliverables are written next to the `.lg` project file (configurable in [Function Settings](https://github.com/neavo/LinguaGacha/wiki/SettingsEN)):

| Output Folder | Contents & Rule |
| :--- | :--- |
| **`{project name}_Translated`** | Final single-language deliverables (documents, subtitles, translated images, game writeback files, etc.) |
| **`{project name}_Translated_Bilingual`** | **Created on demand**—generated only when bilingual outputs exist (reading/novel `.txt`, `.epub`, subtitles & lyrics, side-by-side comic comparisons, bilingual `.ass`, and audio `.mp4`); games and non-reading `.txt` files never create an empty folder |

---

## 🔎 5. Review & Next Steps

- **Spot-check & refine**: Open **`Workbench`** → [Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN) to filter warnings or edit individual lines; ask `AGENT` for broader fixes or local layout adjustments and re-export
- **Lock names, tone & global habits**: Put proper nouns in [Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN) and translation tone, honorifics, or punctuation rules in [Custom Prompts](https://github.com/neavo/LinguaGacha/wiki/CustomPromptEN); configure cross-project `AGENT` persona and custom instructions under **`Skills`** → **`personality`** / **`instruction`** in the left sidebar
- **Update without losing translations**: Use **`Instructions`** → **`Update files`** in `AGENT` to inherit existing translations and translate only new or changed content; see [FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN#-can-i-keep-existing-translations-after-a-game-or-file-update)
- **Headless CLI & direct Workbench runs**: For scripted unattended runs see [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN); to batch-translate built-in direct formats without `AGENT`, see [FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN#-can-i-translate-without-agent)
