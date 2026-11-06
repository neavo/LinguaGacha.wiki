## 🤖 What It Is

`AGENT` is the intelligent assistant in `LinguaGacha`. You tell it what to do in a chat, and it does the work.

- Import of files and games, terminology extraction, translation, review, and translation generation
- Maintenance of the glossary, text preserve, text replacement, and other rules
- Troubleshooting problems in games
- For formats that the app cannot process directly, AGENT writes its own programs to extract and write back the text

> 💡 AGENT can read the source text, translations, and rules of the current project, but it always asks for your approval before it changes the project

## 🚀 Get Started

1. Open `AGENT`. The app starts on this page
2. When no project is open, you can:
   - Drag the files, folder, or game to translate onto the page. Confirm the languages and the save location, and the project is created
   - Click `Create Project` or `Open Project`, or click a recent project
3. Select the `AGENT Model` in the bottom action bar. We recommend a flagship model that supports thinking
4. Click a suggested instruction, or type the task

| Suggested instruction | Purpose |
|:---|:---|
| `Help me extract terminology` | Extracts names, places, and other proper nouns and makes a glossary |
| `Help me translate the full text` | Translates the text that is not translated yet |
| `Help me review and correct the translation` | Finds and corrects errors, missing translations, code problems, and terminology mismatches |
| `Introduce your capabilities` | Shows what AGENT can do |
| `Start roleplay` | Talk with a character from the work |

> 💡 After you create a project by dragging files, the input box already contains the import paths and three steps: `Extract terminology`, `Translate the full text`, and `Review the translation`. Press Enter
>
> 💡 The language button in the bottom action bar, for example `JA->ZH`, changes the source and target languages of the project at any time
>
> ⚠️ When model thinking is off, AGENT becomes much less capable. The app warns you before it continues

## ✍️ How to Get the Best Results

- **Give the background first**: the type of work, character settings, and the style you want
- **Make the scope specific**: `Review only chapter 3`, `Check only the items with glossary terms that are not applied`
- **Follow the sequence**: extract terminology, then translate the full text, then review

## 📎 Send Files and Screenshots

- Click `Files`, or drag files and images into the input box
- Type `@` to select:

| Group | Content |
|:---|:---|
| `Files` | Files in the project workspace, or files that you uploaded |
| `Skills` | Tell AGENT to use a specified skill |
| `Instructions` | See `Instructions` below |

## ⚡ Instructions

Click `Instructions` below the input box, or type `@` - `Instructions`:

| Instruction | Purpose |
|:---|:---|
| `Close` | Closes the current project |
| `Generate Translation` | Generates the translated files. See [Generate the Translation](#-generate-the-translation) below |
| `Update files` | After a game or novel update, updates the project with the new files and keeps the existing translations |
| `Compact context` | Compacts the conversation context manually |

## ✅ Write Approval

Before AGENT changes the project, it shows a summary of what it will write. Select the approval mode in the bottom action bar:

| Mode | Use it when |
|:---|:---|
| `Manual approval` | You want to confirm each write with `Allow this write` or `Reject` |
| `Automatic approval` | A long batch task runs and you do not want to watch it |

> 💡 You cannot stop the task while it writes to the project. This keeps the data complete
>
> 💡 Updates to [project knowledge](#project-knowledge) only do not need approval

## 🚚 Batch Translation Model

- `Help me translate the full text` calls the batch translation tool. You can set a different model for it
- The default is `Use the AGENT model`
- To save money and time, select a cheaper model for batch translation, and keep the AGENT model for planning and review

## 💬 Conversation Operations

| Operation | Purpose |
|:---|:---|
| `Edit` | Edit your message or the model's reply, and continue from there |
| `Fork` | Start a new conversation from a reply, with the earlier context |
| `Annotation` | Select text in a reply and add a comment. AGENT responds to that text |
| `New Task` | Start a new conversation that is not related to the earlier one |

- **Answer questions**: when AGENT needs a decision, it shows options and a countdown. Select an option, enter a `Custom` answer, or cancel the question
- **Message queue**: you can send messages while AGENT works. They wait in a queue. You can drag to reorder, edit, delete, or `Send now`
- **Context compaction**: long conversations are compacted automatically. You can also use `Instructions` - `Compact context`. The bottom bar shows usage, cache hit rate, and context usage

## 🧠 Knowledge

The `Knowledge` page manages the knowledge that AGENT uses:

| Group | Content |
|:---|:---|
| `Built-in skills` | Skills that are updated with the app, and the AGENT personality |
| `User skills` | Skills that you installed, and skills that AGENT wrote from its own experience |
| `Project knowledge` | Settings, conventions and progress saved with the project |

### Skills

Skills are expert knowledge that AGENT loads when necessary, for example translation workflows, terminology rules, and the text structure of game engines.

- AGENT selects skills automatically for each task
- You can also specify one with `@` - `Skills`
- On the `Knowledge` page, you can view, edit, install, and delete skills

Built-in skills are updated with the app and are marked `Read-only`. Frequently used ones:

| Skill | Purpose |
|:---|:---|
| `translation` | Translation, completion, retranslation, and review |
| `glossary` | Terminology extraction, judgment, and maintenance |
| `text-preserve` | Text preserve rules for control codes, tags, and similar content |
| `project-operation` | Import of files, update of files, and generation and delivery of translations |
| `generic-data` | Extraction and write-back of data that the app cannot process directly |
| `godot` `renpy` `tyrano` `wolfrpg` `rpgmaker` `kirikiri` `unity` `bakin` `reallive` `escude` | Knowledge of these game engines |
| `epub` `pdf` `xlsx` | Processing of these file formats |
| `writing-guide` | Writing guidelines for creation, polishing, and name selection |
| `knowledge` | Installing and writing skills, and maintaining project knowledge |

> 💡 The `Knowledge` page in the app shows the current list

### Self-Learning

After AGENT processes a new format and verifies the write-back, it saves the general experience as a `User skill`: how to identify the format, the file structure, and how to extract and write back the text. The next time it sees a similar game or file, it uses this skill again, and it gets better with use.

### Project Knowledge

Project knowledge is one document saved with the project. It records the facts that later tasks in this project still need, so that you do not have to confirm the same things or fix the same problems again.

| Section | What it records |
|:---|:---|
| `User decisions` | Choices that you made and that later tasks must follow, for example files that are never processed or a fixed delivery location |
| `Materials and formats` | Facts that the project data does not show, for example materials that are not in the project, or how a special format is written back |
| `Local paths` | The paths of the original files and games. The app records them automatically |

- AGENT maintains the project knowledge automatically. You do not have to do anything
- To make AGENT remember something, tell it: `Please record this as project knowledge: <what to record>`. The `Recording guide` on the `Knowledge` page can make this message for you
- You can also edit it directly on the `Knowledge` page

> 💡 Names go into the glossary, and translation style and forms of address go into the prompt, not into the project knowledge

### Personality

- The personality settings on the `Knowledge` page set the speaking style and character of AGENT
- You can edit them directly, or reset them at any time

### Install a Skill

Send the skill link to AGENT:

```text
Please install this skill for me: <skill link>
```

- GitHub addresses, skill packages, and local files are supported
- The `Installation guide` on the `Knowledge` page can make this message for you

### Write a Skill

Tell AGENT what you want. It uses the `knowledge` skill to write it:

```text
Turn the review workflow we just used into a skill
```

To write one yourself, a skill has at least one `SKILL.md`:

| Part | Requirement |
|:---|:---|
| `name` | The skill name: up to 64 lowercase letters, digits, and single hyphens |
| `description` | One line. AGENT uses it to decide when to use the skill |
| Body | The content of the skill |

- The skill folder can also contain reference material, scripts, and other files
- Do not use the name of a built-in skill. A user skill with the same name replaces the built-in skill
- If a file is changed outside the app, the editor shows a conflict. You can reload the file or overwrite it

## 📦 Generate the Translation

After translation and review, click `Instructions` - `Generate Translation`. See the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)].

- If proofreading warnings remain, you can select `Handle with AGENT`. AGENT reviews first, then generates all translations
- If the project contains data that AGENT extracted itself, AGENT must generate the translation. Tell it `Help me generate all translations`

## 🔧 Troubleshooting

For any problem that you see in the translation or in a game, give AGENT a screenshot and describe it:

| Problem | What to say |
|:---|:---|
| Text is not translated | `This text is not translated, here is the screenshot, find it and translate it` |
| The game shows an error | `The game shows an error, here is the screenshot, help me find the translations that cause it` |
| Unknown game engine | `This is the game folder, tell me which engine it uses and which tutorial to read` |

After AGENT corrects the problem, `Generate Translation` again. For engine-specific notes, see the related best practice tutorial.
