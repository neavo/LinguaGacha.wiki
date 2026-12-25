## 🤖 What `AGENT` Is

`AGENT` is the core task assistant of `LinguaGacha`: describe your goal in natural language, and it coordinates file inspection, terminology, batch translation, quality review, and final export end to end.

- **What it handles**:
  - Manga & image translation, plus audio/video subtitles & visualizations
  - Unpacking, translation, and writeback for native and additional game engines
  - Documents & tables (`PDF` / `EPUB` / `XLSX` / `Translator++`)
  - Version updates that preserve translations, plus screenshot-based troubleshooting for missing lines, errors, or missing glyphs
- **Smooth execution with key checkpoints**: Authorized project reads and writes proceed directly without per-batch approval popups; `AGENT` pauses with a **question card** only for genuine ambiguity, backup confirmation before modifying a game directory, archive priority choices, or optional paid audio/video re-checks.
- **Unattended CLI support**: The same `AGENT` runtime can also run headlessly in scripts and pipelines via [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN).

---

## 🗂️ Multi-Project Workspaces & Subagents

### Project Management & Top Bar Tabs

- **Run multiple projects in parallel**: Keep several projects open at once—switching to another project or view never interrupts background conversations or batch tasks.
- **Ready-to-use `Untitled` projects**:
  - Launching the app prepares a pinned **`Untitled`** temporary project; clicking **`Create project`** in the sidebar first prompts for **`Source language`** (defaults to `ALL`, an optional import pre-filter) and **`Target language`**
  - Sending your first message, importing files in `Workbench`, or renaming promotes it to a `.lg` project
  - Untouched empty projects are cleaned up automatically when closed or switched away
- **Sidebar actions**: Open projects sort by recent activity (`Untitled` stays pinned). Use a project's **`More`** menu to rename, close, **`Show in folder`**, or **`Remove from list`**, or drag an `.lg` file straight onto the sidebar.
- **Top `New task`, `Main agent`, and preview tabs**:
  - The top bar hosts the **`New task`** (`+`) button on the left, the **`Main agent`** tab, and any open file preview tabs
  - Clicking **`New task`** clears the current conversation after confirmation so you can start fresh—**without deleting imported files, translations, or quality rules** (disabled while busy)
  - Clicking a referenced workspace file or image opens it in a top preview tab, readable even while `AGENT` is running

### Three Workspace Panels & Parallel `Subagents`

Each project workspace provides three tool groups—**`Workbench`** (**`Proofreading`** with live progress, plus **`Files`**), **`Quality`**, and **`Subagents`**. On wide windows they dock as cards on the right (click the active item again to return to chat); on narrower windows they collapse into top dropdown menus.

- **Four subagent personas & concurrency cap**:
  - Built-in subagents **`Yuzu`**, **`Serena`**, **`Rin`**, and **`Ruri`** run independent tasks in isolated contexts using the project's **`Main model`**
  - Up to 4 subagents run in parallel per project while respecting the **`Main model`**'s **`Concurrent task limit`** (`0` automatic = up to 4; lower that limit if your API rate-limits strictly, and extra shards queue automatically as slots free up)
- **Built-in & on-demand delegation**:
  - **Manga & images**: Full-book visual QA runs across parallel subagent shards
  - **`PDF` documents**: Post-writeback visual QA runs in parallel via subagents, focusing by default on pages with figures, tables, formulas, backgrounds, or layout warnings while skipping plain-text pages
  - **On-demand research**: More workflows are joining progressively, and you can explicitly ask `AGENT` in chat to delegate independent research sub-tasks to subagents
- **Status & read-only inspection**:
  - Under **`Subagents`**, unassigned personas show **`Dormant`**, while active or finished personas show elapsed time
  - Click any subagent row in the main timeline or select an active persona under **`Subagents`** to inspect its full timeline, tool outputs, context window usage, and token speed
  - If the main conversation asks a question while you are viewing a subagent, the top **`Main agent`** tab highlights so you can switch back and answer

---

## 🧩 Composer Controls & Models

From left to right, the toolbar below the input box provides: **`Files`**, **Main model**, **`Submodels`**, **Project language**, **`Instructions`**, **`Help`**, plus Send / Stop on the right.

### Four Model Roles & Per-Project Binding

| Role | Responsibility & Recommendation | Default |
| :--- | :--- | :--- |
| **`Main model`** | Planning, tool calls, review, chat, and **`Subagents`**<br>• **`GPT` / `Gemini` series** or other strong vision models are recommended for comics, `PDF`s, or screenshot troubleshooting | Required |
| **`Translation model`** | Bulk text translation, plus concurrent comic/image and `PDF` visual recognition & pre-translation<br>• Automatically falls back to **`Main model`** for comic and `PDF` visual recognition if set to `SakuraLLM` / `Hy-MT3` / `Index-Translate`<br>• If you pick another separate model for comics or `PDF`s, make sure it supports image input | **`Follow main model`** |
| **`Media model`** | Optional re-checks on difficult audio/video segments<br>• **`Google Gemini` series** recommended; see [Audio & Video Best Practices](https://github.com/neavo/LinguaGacha/wiki/MediaEN) | **`Follow main model`** |
| **`Search model`** | Web lookups when needed<br>• Configure a valid API key and select a provider in [Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN) first | **`Not set`** |

- **Per-project main model once chat starts**: Projects without chat history follow the global **`Main model`**. Once the first message is sent, the project locks in its own main model and thinking level—later changes in that project affect **only that project**, leaving the global default and other projects untouched.
- **Confirmation before disabling thinking**: Setting **`Main model`** thinking to **`Off`** asks for confirmation first, as it noticeably reduces task reasoning quality.

### Unified `@` Menu & Four Built-In `Instructions`

Drag files or folders straight into chat to reference them, or type `@` / click **`Files`** or **`Instructions`** to insert local/workspace files, uploaded images (hover to preview thumbnails), visible skills, or built-in instructions:

| Instruction | Purpose |
| :--- | :--- |
| **`Compact context`** | Summarizes long message history to free up context window space (also triggers automatically near limits) |
| **`Update files`** | Updates project files with a newer release while keeping existing translations; see [FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN#-can-i-keep-existing-translations-after-a-game-or-file-update) |
| **`Change game font`** | Replaces a game's display font (defaults to the built-in multilingual app font and the current project's game) |
| **`Export translations`** | Generates translated deliverables and on-demand bilingual folders from existing project translations |

### Everyday Chat Controls

- **Question cards (5-minute countdown)**: Submits the first recommended option automatically on timeout (mirrored by a countdown ring in the sidebar); choosing **`Custom`** pauses the timer while you type.
- **Queue & interrupt**: Send messages while `AGENT` is running to queue them; edit, delete, or click **`Send now`** to interrupt the current turn immediately.
- **Edit, fork & jump**: Click **`Edit`** on past messages or replies, or **`Fork`** any reply into a new branch; once a chat reaches 2+ rounds, a left dot rail lets you preview summaries and jump to any round.
- **Inline annotations**: Select any text in a reply to **`Add annotation`** for targeted corrections.

---

## 🐾 Pixel Mascot & Background Alerts

- **Pixel mascot (Lingua-chan)**:
  - Lives at the bottom of the chat view with strolling, reading, writing, tea-drinking, yawning, napping, and celebration animations synced to idle, working, waiting, and error states
  - Occasionally mutters to herself while idle or working, and reacts to head pats (poke repeatedly at your own risk!) and drags
  - Offers quick setup tips after sending a message if **`Search model`** or **`Media model`** hasn't been configured yet
- **System tray & notifications**: On Windows and macOS, closing the window lets you **`Minimize`** to the tray so background projects keep running, with desktop notifications and alert sounds whenever an unfocused project needs input, finishes, or errors.

---

## 📚 Skills, Custom Instructions & Project Knowledge

### Global Sidebar: `Skills`

Changes autosave and **apply globally across all projects** (including [CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN)):

| Group / Entry | Purpose & Management |
| :--- | :--- |
| **`personality`** | Pinned at the top of **`User skills`** to customize `AGENT`'s persona and speaking tone; click **`Reset`** to restore the built-in persona |
| **`instruction`** | Pinned at the top of **`User skills`** for cross-project custom instructions and standing preferences (e.g., reporting style or default workflow rules); empty by default, taking precedence over built-in defaults while yielding to direct requests in the current chat |
| **`User skills`** | Ask `AGENT` to install skills from a URL or local path, or let it automatically save and maintain verified cross-project lessons as `lg-*` skills (other manually installed skills are never modified unless you ask); supports toggling and drag reordering |
| **`Built-in skills`** (Read-only) | Exposes `roleplay`, `translation`, `glossary`, and `text-preserve` with individual toggles; format and game-engine skills load automatically based on your files |

### Where to Put Each Type of Rule

Inside a project, **`Quality`** → **`Project knowledge`** stores project-specific source paths, engine notes, and troubleshooting findings (editable or resettable anytime). Keeping each rule in its dedicated place gives the best results:

| What You Want to Customize | Where to Put It | Scope |
| :--- | :--- | :--- |
| `AGENT`'s persona and speaking style | Left sidebar **`Skills`** → **`personality`** | Global across projects (main chat) |
| Standing workflow habits & rules for `AGENT` | Left sidebar **`Skills`** → **`instruction`** | Global across projects (main chat) |
| Translation tone, genre context, honorifics & punctuation | Project **`Quality`** → [Custom Prompts](https://github.com/neavo/LinguaGacha/wiki/CustomPromptEN) | Current project batch translation (supports default preset) |
| Proper nouns, character names & genders | Project **`Quality`** → [Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN) | Current project batch translation (supports default preset) |
| Source paths, structure notes & troubleshooting findings | Project **`Quality`** → **`Project knowledge`** | Current project `AGENT` context (not injected into batch translation) |

---

## 📤 Export & Troubleshooting Tips

- If proofreading warnings remain when exporting, the app prompts you to let `AGENT` review them first
- Comics/images, audio/video, `PDF`, `XLSX`, `Translator++`, and additional game engines must be exported via `AGENT` (**`Export translations`**)—direct Workbench export skips them
- For local comic or `PDF` layout tweaks, missing in-game lines, or media timestamp fixes, send the page number, screenshot, or timestamp directly to `AGENT` and re-export
