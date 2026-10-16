## Preface
- Before you read this page, read [[AGENT](https://github.com/neavo/LinguaGacha/wiki/AgentEN)]

## Overview
- Skills are domain knowledge and work methods that AGENT loads when necessary, for example translation and review workflows, terminology rules, and the text structure of game engines
- AGENT selects skills automatically for each task. You can also specify a skill with `@` - `Skills` in the input box
- On the `Skills` page, you can view, edit, install, and delete skills

## Built-in Skills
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

## Personality
- The personality settings on the `Skills` page set the speaking style and character of AGENT
- You can edit them directly, or reset them to the default at any time

## User Skills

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
