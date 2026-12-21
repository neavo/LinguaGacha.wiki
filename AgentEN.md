## 🤖 What `AGENT` Is

`AGENT` is the core task assistant of `LinguaGacha`: describe your goal in natural language, and it coordinates file inspection, terminology, batch translation, quality review, and final export end to end.

- **What it handles**: Manga & image translation, audio/video subtitles & visualizations, native and additional game engines, documents & tables (`PDF` / `EPUB` / `XLSX` / `Translator++`), version updates that preserve translations, and screenshot-based troubleshooting for missing text, errors, or missing glyphs.
- **Smooth execution with key checkpoints**: Authorized project reads and writes proceed directly without per-batch approval popups; `AGENT` pauses with a **question card** only for genuine ambiguity, backup confirmation before modifying a game directory, archive priority choices, or optional paid audio/video re-checks.

---

## 🗂️ Multi-Project Workspaces & Top Tabs

- **Run multiple projects in parallel**: Keep several projects open at once—switching to another project or view never interrupts background conversations or batch translation.
- **Ready-to-use `Untitled` projects**: Launching the app automatically prepares a pinned **`Untitled`** temporary project. Clicking **`Create project`** in the sidebar first opens a language picker for **`Source language`** (defaults to `ALL`, an optional import pre-filter) and **`Target language`**, then opens a fresh **`Untitled`** project. Dropping files and sending your first message, importing files in `Workbench`, or renaming it automatically saves it as a formal `.lg` project; untouched temporary projects are cleaned up automatically when closed or switched away.
- **Sidebar management**: Open projects sort by most recent activity (`Untitled` stays pinned at the top). Use a project's **`More`** menu to rename it, **`Close conversation`**, show its folder, or remove it from the recent list—or drag an `.lg` file straight onto the sidebar to open it.
- **Top conversation, `New task`, and file preview tabs**:
  - The top bar hosts the **`Conversation`** tab, a standalone **`New task`** (`+`) button, and any open file preview tabs
  - Clicking **`New task`** clears the current chat after confirmation so you can start fresh—**without deleting imported files, translations, or quality rules** (disabled while a task is running)
  - Clicking a referenced workspace file or image opens it in a top preview tab, and previews remain readable even while `AGENT` is running
- **Workbench & Quality menus**: Each project exposes **`Workbench`** (**`Proofreading`** with a live progress pill, plus **`Files`**) and **`Quality`**. On wide windows they stay expanded on the side (click the active item again to return to chat); on narrower windows they collapse into top dropdown menus.

---

## 🧩 Composer Controls & Models

The toolbar below the input box groups everyday controls from left to right: **`Files`**, **Main model**, **`Submodels`**, **Project language**, **`Instructions`**, **`Help`**, plus Send / Stop on the right.

### Four Model Roles & Per-Project Binding

| Role | Responsibility & Recommendation | Default |
| :--- | :--- | :--- |
| **`Main model`** | Planning, tool calls, review, and chat (strong vision models recommended for comics, PDFs, or screenshot troubleshooting) | Required |
| **`Translation model`** | Bulk text translation and comic/image batch recognition (automatically falls back to the main model for recognition if set to a text-only translation model or non-vision channel) | **`Follow main model`** |
| **`Media model`** | Optional re-checks on difficult audio/video segments (**`Google Gemini` series** recommended; see [Audio & Video Best Practices](https://github.com/neavo/LinguaGacha/wiki/MediaEN)) | **`Follow main model`** |
| **`Search model`** | Web lookups when needed (configure an API key and select a provider in [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN) first) | **`Not set`** |

- **Per-project main model once chat starts**: Projects with no chat history follow the global default main model. Once the first message is sent, that project saves its own main model and thinking level—switching them in that project affects **only that project**, leaving the global default and other projects untouched.
- Setting **`Main model`** thinking to **`Off`** prompts for confirmation because it noticeably reduces task reasoning quality.

### File References & Unified `@` Menu

Drag local files or folders straight into the chat view to reference them, or type `@` / click **`Files`** or **`Instructions`** to open the unified mention menu:

| Group / Button | Purpose |
| :--- | :--- |
| **`Files`** | Insert local files, workspace files, or uploaded images inline; hover image references to preview thumbnails |
| **`Skills`** | Select user-visible skills; engine, image, media, and document skills activate automatically without manual selection |
| **`Instructions`** | Insert one of four built-in task instructions (see below) |
| **`Help`** | Opens this Wiki home page |

### Four Built-In `Instructions`

| Instruction | Purpose |
| :--- | :--- |
| **`Compact context`** | Summarizes long conversation history to free up context space (also triggers automatically near context limits) |
| **`Update files`** | Updates project sources with newer versions while keeping existing translations; see [FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN#-can-i-keep-existing-translations-when-a-game-or-file-updates) |
| **`Change game font`** | Replaces the game font for better language coverage (defaults to the built-in multilingual app font and current project game) |
| **`Export translations`** | Generates translated deliverables and on-demand bilingual folders from current translations |

### Everyday Chat Controls

- **Question cards (5-minute countdown)**: When your input is needed, a question card appears with a **5-minute countdown** (submitting the default option on timeout, mirrored by a countdown ring on the sidebar entry). Switching to **`Custom`** to type your own answer pauses the timer automatically.
- **Queue & interrupt**: Send follow-up messages while `AGENT` is busy to queue them; edit, delete, or click **`Send now`** to interrupt the current turn and redirect immediately.
- **Edit & fork**: Click **`Edit`** on past user messages or replies, or click **`Fork`** on any reply to branch off and try another direction.
- **Round quick navigator**: Once a conversation has 2 or more rounds, a floating dot rail appears on the left—hover for summaries and click to jump straight there.
- **Inline annotations & link menu**: Select any span in a reply to **`Add annotation`** for targeted fixes; right-click links to open, copy the link, or copy selected text.

---

## 🐾 Pixel Mascot & Background Alerts

- **Pixel mascot (Lingua-chan)**: Sits at the bottom of the chat view, reflecting idle, working, batch translating, waiting, and error states with pixel animations (strolling, coffee breaks, hops, celebrations, and dizzy reactions) in sync across projects, and responds to clicks and drags. When **`Search model`** is unset or **`Media model`** still follows the main model, she displays gentle speech-bubble tips that jump straight to settings.
- **Minimize to tray & alerts**: On Windows and macOS, closing the window lets you **`Minimize`** to the system tray so background tasks keep running. Whenever any open project needs input, finishes, or errors while unfocused, desktop notifications and an alert sound trigger automatically.

---

## 📚 Skills & Project Knowledge

Reusable global skills and per-project notes live in two separate places:

### Global Sidebar: `Skills`

Manage cross-project skills and speaking style:

- **`Personality`**: Customize or reset `AGENT`'s speaking style anytime.
- **Four user-visible built-in skills**:

| Skill | Best For |
| :--- | :--- |
| `roleplay` | Roleplay, casual chat, and tone testing |
| `translation` | Standard full-text translation, term extraction, review, and style alignment |
| `glossary` | Extract, audit, and clean up glossary entries |
| `text-preserve` | Create or inspect regex rules for code/placeholder protection |

> 💡 Game engines, manga/images, audio/video, PDF/EPUB, and table workflows load automatically based on your input—see [File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN).

- **User skills & reusable lessons**: Tell `AGENT` `Please install this skill for me: <URL or local path>` or ask it to save a proven workflow as a custom skill. `AGENT` can also save and maintain verified cross-project lessons as `lg-*` user skills automatically (other manually installed skills are left untouched unless you ask). All user skills can be toggled and reordered by dragging.

### Inside a Project: `Quality` → `Project knowledge`

- `AGENT` automatically notes source paths, conventions, and troubleshooting conclusions under **`Project knowledge`**; you can edit or reset entries anytime.

> ⚠️ **Keep each rule in the right place**: Put character names and genders in [Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN) and style guidance in [Custom Prompts](https://github.com/neavo/LinguaGacha/wiki/CustomPromptEN), rather than piling them into **`Project knowledge`**.

---

## 📤 Export & Troubleshooting Tips

- If proofreading warnings remain on export, the app recommends letting `AGENT` review and fix them first
- Images/comics, audio/video, PDF, XLSX, Translator++, and additional game engines must be exported through `AGENT` (**`Export translations`**)—direct export skips them
- Send page numbers, screenshots of comic/game issues, or media timestamps straight to `AGENT` for targeted fixes
