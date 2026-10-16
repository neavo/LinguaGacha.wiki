## Preface
- Before you read the advanced tutorials, read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and complete one translation

## Overview
- `AGENT` is the intelligent assistant in `LinguaGacha`. It does terminology extraction, translation, review, rule maintenance, and other tasks through conversation
- AGENT can read the source text, translations, glossary, text preserve rules, and text replacement rules of the current project. It writes to the project after you approve
- AGENT loads [Skills](#skills) for each task to get knowledge about translation, terminology, text preserve, game engines, and more

## Get Started
- Open a project, then go to the `AGENT` page
- Select the `AGENT Model` in the bottom action bar. We recommend a flagship model that supports thinking
  - When model thinking is off, AGENT becomes much less capable. The app warns you before it continues
- Describe the task in the input box, or click a suggested instruction in an empty conversation:

| Suggested instruction | Purpose |
|:---|:---|
| `Introduce your capabilities` | Learn what AGENT can do |
| `Help me extract terminology` | Extract names, places, and other proper nouns from the source text and make a glossary |
| `Help me translate the full text` | Translate the text in the project that is not translated yet |
| `Help me review and correct the translation` | Find and correct errors, missing translations, code problems, and terminology mismatches |
| `Start roleplay` | Talk with a character from the work |

## Common Operations

### Mention Files and Skills
- Type `@` in the input box to select:
  - `Files`: files in the project workspace, or files that you uploaded
  - `Skills`: tell AGENT to use a specified skill
  - `Instructions`: for example `Compact context`
- Use the `Add files` button or drag and drop to send files and images to AGENT

### Write Approval
- Before AGENT changes project data, it shows a summary of the write, for example the number of items or glossary rules
- You can switch the approval mode in the bottom action bar:
  - `Manual approval`: you click `Allow this write` or `Reject` for each write
  - `Automatic approval`: AGENT writes directly. Use this for long batch tasks that run without supervision
- You cannot stop the task while project changes are being applied. This keeps the data complete

### Batch Translation Model
- When AGENT translates the full text, it calls the batch translation tool. You can set a different model for this tool
- The default is `Use the AGENT model`. You can also select a faster, cheaper model for batch translation, and keep the AGENT model for planning and review

### Answer Questions
- When AGENT needs a decision from you, it shows options and starts a countdown
- Select an option, enter a `Custom` answer, or cancel the question

### Edit, Fork, and Annotate
- `Edit`: edit your message or the model's reply, then continue from that point
- `Fork`: create a new conversation from a reply, with the earlier context
- `Annotation`: select text in a reply and add a comment. AGENT responds to that text

### Message Queue
- You can send messages while AGENT runs. The messages go into a queue and are processed in sequence
- You can drag to reorder, edit, or delete queued messages, or click `Send now`

### Context Compaction
- When the conversation becomes too long, AGENT compacts the context automatically. The app shows `Context will be compacted soon` before this
- You can also compact manually with `@` - `Instructions` - `Compact context`
- The bottom bar shows input and output usage, cache hit rate, and context window usage

### New Task
- Click `New Task` to start a new conversation. Do this when you change to a task that is not related to the earlier one

## Skills

- Skills are domain knowledge and work methods that AGENT loads when necessary, for example translation and review workflows, terminology rules, and the text structure of game engines
- AGENT selects skills automatically for each task. You can also specify a skill with `@` - `Skills` in the input box
- On the `Skills` page, you can view, edit, install, and delete skills

### Built-in Skills
- Built-in skills are updated with the app and are marked `Read-only` on the `Skills` page
- Frequently used built-in skills include:
  - `translation`: translation, completion, retranslation, and review
  - `glossary`: terminology extraction, judgment, and maintenance
  - `text-preserve`: judgment and maintenance of text preserve rules for control codes, tags, and similar content
  - `rpgmaker`: engine knowledge for `RPG Maker` games
  - `epub`, `pdf`, `xlsx`: reading and processing of these file formats
  - `writing-guide`: writing guidelines for creation, polishing, and name selection
  - `skill-creator`: writing and installing skills
- The `Skills` page in the app shows the current list of built-in skills

### Personality
- The personality settings on the `Skills` page set the speaking style and character of AGENT
- You can edit them directly, or reset them to the default at any time

### Install a Skill
- In the `Installation guide` on the `Skills` page, enter the skill link and send the generated message to AGENT
- Or tell AGENT directly: `Please install this skill for me: <skill link>`
- GitHub addresses, skill packages, and local files are supported

### Write a Skill
- Tell AGENT what skill you want, for example `Turn the review workflow we just used into a skill`. AGENT uses the `skill-creator` skill to write it
- You can also create and edit skill files directly on the `Skills` page
- A skill has at least one `SKILL.md` file:
  - The `name` at the start is the skill name: up to 64 lowercase letters, digits, and single hyphens
  - The `description` at the start is a one-line description. AGENT uses it to decide when to use the skill
  - The body is the content of the skill
- The skill folder can also contain reference material, scripts, and other related files

### Manage Skills
- In the skill editor, you can create, rename, and delete files and folders
- If a file is changed outside the app, the editor shows a version conflict. You can reload the file or overwrite it

## Generate the Translation
- After AGENT completes translation and review, click `Generate Translation` in the bottom action bar. See the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)]

## Troubleshooting
- For any problem that you find in the translation or in the game, such as untranslated text, errors, garbled text or boxes, or misaligned text, take a screenshot and give it to AGENT
- Drag the screenshot into the input box and describe the problem in a few words, for example:
  - `This text is not translated, here is the screenshot, find it and translate it`
  - `The game shows an error, here is the screenshot, help me find the translations that cause it`
  - `This is the game folder, tell me which engine it uses and which tutorial to read`
- After AGENT corrects the problem, `Generate Translation` again
- For engine-specific notes, see the related best practice tutorial

## Recommendations
- Extract terminology first, then translate the full text, then review. This gives the most stable quality
- Tell AGENT the background of the work, the character settings, and the style that you want. AGENT follows them in translation and review
- Make the task scope as specific as possible, for example `Review only chapter 3` or `Check only the items with glossary terms that are not applied`
- For `RPG Maker` and other games, AGENT loads the related engine skill automatically. See [[RPGMaker Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)]
