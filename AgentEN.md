## 🤖 What AGENT Is

`AGENT` is the task hub of LinguaGacha: describe what you want in natural language, and it coordinates project files, glossaries, local tools, and batch translation tasks for you.

- Covers image & comic translation (lettering removal, typesetting, and visual QA), audio (ASMR) & video subtitle creation, native game engine extraction & translation, document/PDF/EPUB processing, content updates, and screenshot-based bug/missing-text troubleshooting.
- `AGENT` pauses and asks for your confirmation before high-risk writes, decisions, or paid re-checks; when the app is in the background, pending confirmations and completed runs automatically trigger desktop attention alerts.

---

## 🧩 Interface & Controls

### Top Composer Bar

- **Main Model Selector**: Picks the primary model used for reasoning, tool calls, and chat
- **`Submodels` Dialog**: Assign specialized models per role (defaults to **`Follow main model`**):

| Role | Responsibility |
| :--- | :--- |
| **`Main model`** | Task orchestration, tool execution, proofreading, and conversation (a strong vision model like `Gemini` is recommended for images/comics and screenshot troubleshooting) |
| **`Translation model`** | Batch translation throughput/cost optimization (invoked by the main model when appropriate) |
| **`Media model`** | Paid re-checks on difficult audio/video segments (**`gemini`** or **`doubao-seed-lite`** recommended; most models cannot process media input) |

### Bottom Buttons & `@` Menu

| Control | Purpose |
| :--- | :--- |
| **`Files`** (`@Files`) | Attach workspace files or uploads; you can also drag files or folders straight from your computer into the input box |
| **`Skills`** (`@Skills`) | Insert user-facing workflow skills; engine, document, and media skills load automatically based on your task |
| **`Instructions`** (`@Instructions`) | Insert quick task actions listed below |
| **`Help`** | Opens this Wiki home page |

### Five Built-in `Instructions`

| Instruction | Purpose |
| :--- | :--- |
| **`Close`** | Closes the current project session and returns to project entry |
| **`Export translations`** | Generates translated and bilingual deliverables from the project's current translations |
| **`Compact context`** | Summarizes long conversation history to free up context space |
| **`Update files`** | Updates project sources while carrying over existing translations; see [[FAQ](https://github.com/neavo/LinguaGacha/wiki/FAQEN)] |
| **`Change game font`** | Replaces the game font for better language coverage (defaults to the app font and current project game when left blank) |

> 💡 **Handy Interactions**:
> - **Approval Mode**: Switch between **`Manual approval`** and **`Automatic approval`** in the composer toolbar to control whether project writes ask for confirmation each time
> - **Message Queue & Interrupt**: Send follow-up messages while `AGENT` is running to queue them; edit, delete, or click **`Send now`** to interrupt the current turn and steer immediately
> - **Annotations & Link Menu**: Select spans in replies or previews to attach inline **Annotations**; right-click links to open, copy the link, or copy selected text

---

## 📚 Knowledge & Skills

Manage user-visible skills, persona, and project memory on the **`Knowledge`** page:

### Four User-Visible Built-in Skills

| Skill | Purpose |
| :--- | :--- |
| `roleplay` | Roleplay, casual chat, and tone testing |
| `translation` | Standard full-text translation, term extraction, proofreading, and style alignment |
| `glossary` | Extract, audit, and clean up glossary entries |
| `text-preserve` | Create or inspect regex rules for code/placeholder protection |

> 💡 Engine skills (`renpy`, `godot`, `tyrano`, `wolfrpg`, `rpgmaker`, etc.), `image` (images/comics), `media` (audio/video), `pdf`, `epub`, and `project-operation` are internal execution skills loaded automatically by `AGENT`—no manual `@Skills` selection needed

### Project Knowledge & Persona

- `AGENT` records discovered paths and project conventions automatically; you can also say `Please record this as project knowledge: ...` or edit entries directly on `Knowledge`
- Customize or reset `AGENT`'s speaking style under **`Personality`** on `Knowledge`
- Install external skills via `Please install this skill for me: <link or path>`, or ask `AGENT` to save an established workflow as your own `SKILL.md`

> ⚠️ Store character names and genders in [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)] and narrative style rules in [[Custom Prompts](https://github.com/neavo/LinguaGacha/wiki/CustomPromptEN)], rather than in Project Knowledge

---

## 📤 Export & Troubleshooting Tips

- If proofreading warnings remain on export, `AGENT` can review and fix them first
- Assets that require `AGENT` writeback (such as `.image` comics/images, `.media` audio/video, or custom generic extractions) are skipped by direct export—ask `AGENT` `Help me export translations` to render and export them completely
- Send page numbers, screenshots of comic/game issues, or timestamps from media outputs directly to `AGENT` to locate and fix the exact entry
