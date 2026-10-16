## Preface
- Before you read the advanced tutorials, read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and complete one translation

## Overview
- `AGENT` is the intelligent assistant in `LinguaGacha`. It does terminology extraction, translation, review, rule maintenance, and other tasks through conversation
- AGENT can read the source text, translations, glossary, text preserve rules, and text replacement rules of the current project. It writes to the project after you approve
- AGENT loads [[Skills](https://github.com/neavo/LinguaGacha/wiki/SkillsEN)] for each task to get knowledge about translation, terminology, text preserve, game engines, and more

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

## Generate the Translation
- After AGENT completes translation and review, click `Generate Translation` in the bottom action bar. See the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)]

## Recommendations
- Extract terminology first, then translate the full text, then review. This gives the most stable quality
- Tell AGENT the background of the work, the character settings, and the style that you want. AGENT follows them in translation and review
- Make the task scope as specific as possible, for example `Review only chapter 3` or `Check only the items with glossary terms that are not applied`
- For `RPG Maker` and other games, AGENT loads the related engine skill automatically. See [[RPGMaker Best Practices](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)]
