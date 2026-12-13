## 🤖 What AGENT Is

`AGENT` is the task hub of `LinguaGacha`: describe what you want in natural language, and it coordinates file inspection, glossaries, batch translation, review, and final export end to end.

- **What it handles**: Manga & image translation, audio/video subtitles & visualizations, native and additional game engines, documents & tables (`PDF` / `EPUB` / `XLSX` / `Translator++`), version updates, and screenshot-based troubleshooting for missing text, crashes, or missing glyphs.
- **Always under your control**: Before writing project data, making ambiguous choices, or running optional paid audio/video re-checks, `AGENT` pauses with a decision card for your confirmation.

---

## 🗂️ Multi-Project Workspaces & Untitled Projects

- **Run multiple projects in parallel**: Keep several projects open at once—switching to another project or view does not interrupt background conversations or batch translation.
- **Ready-to-use `Untitled` project**: Launching the app or clicking **`Create project`** in the sidebar prepares a pinned **`Untitled`** temporary project. Sending your first message with dropped files, importing files in `Workbench`, or renaming it automatically saves it as a formal `.lg` project. If left untouched, it is cleaned up automatically when closed or switched away.
- **Sidebar management**: Open projects sort automatically by most recent activity (`Untitled` stays pinned at the top). Use each project's **`More`** menu to rename, **`Close conversation`**, show in folder, or remove from the recent list—or drag an `.lg` file onto the sidebar to open it.
- **Workbench & Quality menus**: Every project exposes **`Workbench`** (**`Proofreading`** with a live progress pill, plus **`Files`**) and **`Quality`**. On wide windows they stay expanded on the side (click the active item again to return to chat); on narrower windows they collapse into top dropdown menus.

---

## 🧩 Composer Controls & Models

The toolbar directly below the input box brings together everyday controls (left to right: **`Files`**, **Main model**, **`Submodels`**, **Approval mode**, **Project language**, **`Instructions`**, **`Help`**, and Send/Stop on the right):

### Model Selection & Per-Project Binding

| Role | Responsibility | Default |
| :--- | :--- | :--- |
| **`Main model`** | Task planning, tool calls, review, and chat (strong vision models recommended for comics, PDFs, or screenshot troubleshooting) | Required |
| **`Translation model`** | Bulk text translation (invoked by the main model when appropriate) | **`Follow main model`** |
| **`Media model`** | Optional re-checks on difficult audio/video segments (**`Google Gemini` series** recommended; see [Audio & Video Best Practices](https://github.com/neavo/LinguaGacha/wiki/MediaEN)) | **`Follow main model`** |
| **`Search model`** | Web lookups for task context (configure a valid key and select a provider in [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN) first) | **`Not set`** |

- **Per-project main model once chat begins**: Projects with no chat history follow the global default main model. Once a conversation starts, that project saves its own main model and thinking level—switching them in that project affects **only that project**, without altering the global default or other projects.
- Setting **`Main model`** thinking to **`Off`** asks for confirmation since it noticeably reduces task reasoning quality.

### File References & `@` Menu

Drag local files or folders straight into the chat view to reference them, or type `@` / click **`Files`** or **`Instructions`** to open the unified mention menu (**`Files`**, **`Skills`**, **`Instructions`**):

| Entry / Group | Purpose |
| :--- | :--- |
| **`Files`** | Insert local files, workspace files, or uploaded images inline; hover image references to preview thumbnails |
| **`Skills`** | Select user-visible behavior skills; engine, image, media, and document capabilities activate automatically without manual selection |
| **`Instructions`** | Insert common built-in actions (see below) |
| **`Help`** | Opens this Wiki home page |

### Four Built-In `Instructions`

| Instruction | Purpose |
| :--- | :--- |
| **`Compact context`** | Summarizes long conversation history to free up context space (also triggers automatically near context limits) |
| **`Update files`** | Updates project sources while keeping existing translations; see [FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN) |
| **`Change game font`** | Replaces the game font for better language coverage (defaults to the built-in app font and current project game) |
| **`Export translations`** | Generates translated deliverables and on-demand bilingual folders from existing translations |

### Everyday Chat Controls

- **Approval mode**: Switch between **`Manual approval`** and **`Automatic approval`** in the toolbar to control whether project writes ask for confirmation each time.
- **Decision cards (5-minute countdown)**: Questions and write approvals include a **5-minute countdown** (submitting the default option if left unattended, mirrored by a countdown ring on the sidebar entry). Typing a custom reply pauses the timer automatically.
- **Queue & interrupt**: Send follow-up messages while `AGENT` is busy to queue them; edit, delete, or click **`Send now`** to interrupt the current turn and steer immediately.
- **Edit & fork**: Edit past user messages or replies, or click **`Fork`** on any reply to branch off and try a different direction.
- **Round quick navigator**: Once a conversation reaches 2 or more rounds, a floating dot rail appears on the left—hover for round summaries and click to jump straight there.
- **Inline annotations & link menu**: Select any span in a reply to **`Add annotation`** for targeted fixes; right-click links to open, copy the link, or copy selected text.

---

## 🐾 Pixel Mascot & Background Alerts

- **Pixel mascot (Lingua-chan)**: Sits along the bottom of the chat view, using varied pixel animations to reflect idle, working, waiting, and error states while staying in sync across projects. She strolls and hops across status cards and reacts to clicks or drags. When **`Search model`** is unset or **`Media model`** still follows the main model, she shows gentle speech-bubble tips that jump straight to settings.
- **Minimize to tray & alerts**: On Windows and macOS, closing the window lets you **`Minimize`** to the system tray so background projects keep running. Whenever any open project needs confirmation, finishes, or errors while unfocused or hidden, desktop notifications and an alert sound fire automatically.

---

## 📚 Skills & Project Knowledge

Reusable global skills and per-project notes live in two separate places:

### Global Sidebar: `Skills`

Manage cross-project skills and persona:

- **`Personality`**: Customize or reset `AGENT`'s speaking style anytime.
- **Four user-visible built-in skills**:

| Skill | Best For |
| :--- | :--- |
| `roleplay` | Roleplay, casual chat, and tone testing |
| `translation` | Standard full-text translation, term extraction, review, and style alignment |
| `glossary` | Extract, audit, and clean up glossary entries |
| `text-preserve` | Create or inspect regex rules for code/placeholder protection |

> 💡 Game engines, manga/images, audio/video, PDF/EPUB, and table workflows load automatically based on your input—see [File Format Support](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN).

- **Custom skills**: Tell `AGENT` `Please install this skill for me: <URL or local path>` or ask it to save an established workflow as a custom skill. User skills can be toggled and reordered by dragging.

### Inside a Project: `Quality` → `Project knowledge`

- `AGENT` automatically notes source paths, conventions, and troubleshooting conclusions under **`Project knowledge`**; you can edit or reset entries anytime.

> ⚠️ **Keep each rule in the right place**: Put character names and genders in [Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN) and style guidance in [Custom Prompts](https://github.com/neavo/LinguaGacha/wiki/CustomPromptEN), rather than piling them into **`Project knowledge`**.

---

## 📤 Export & Troubleshooting Tips

- If proofreading warnings remain on export, the app recommends letting `AGENT` review and fix them first
- Images/comics, audio/video, PDF, XLSX, Translator++, and additional game engines must be exported through `AGENT` (**`Export translations`**)—direct export skips them
- Send page numbers, screenshots of comic/game issues, or media timestamps straight to `AGENT` for targeted fixes
