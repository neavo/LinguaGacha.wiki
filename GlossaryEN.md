## Foreword

- Before reading the Advanced Tutorials series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and actually run through the translation process.

## Overview

- Glossary is the fundamental guarantee of translation quality
- AI translations without high-quality glossaries will inevitably produce inferior results

## Feature Description

- A glossary is a user-defined set of term translations that ensures terminological consistency
- Terms refer to recurring proper nouns in stories, typically including personal names, locations, and organizational names
- Due to the probabilistic nature of AI translation, inconsistent rendering of these terms without glossary control will severely degrade reading experience

## Typical Scenario

- Suppose a character is named `アレイ`. Without glossary constraints, free-form AI translation may:
  - Render it as `艾蕾` (feminine name) or `埃雷` (masculine name)
  - Translate `アレイさん` as either `艾蕾小姐` (Ms. Arei) or `埃雷先生` (Mr. Arei)
  - Resulting in a character that ambiguously shifts gender and name across the narrative
  - Such inconsistencies create extremely poor reading experiences and negate translation quality
- Glossary entry: `アレイ` -> `艾蕾` `Female name` enables AI to maintain correct characterization

## Valid Glossary Examples

| Original | Translation | Description |
|:--------:|:-----------:|:-----------:|
| ダリヤ | Dahlia | Female name |
| コリウス | Corvus | Name |
| エルギア国 | Ergian Kingdom | Location |

## Invalid Glossary Examples

| Original | Translation | Flaw Analysis |
|:--------:|:-----------:|:-------------:|
| 春 | Spring | Too common, not a proper noun |
| アルテさん | Ms. Arté | Avoid honorific control via glossary |
| 闇の神のマント | Cloak of Dark God | Compound term requiring contextual splitting |
| そこは、怪我しないように、でしょ | "You should say 'Be careful not to get hurt'" | Never use glossary for full-sentence control |

## Glossary Creation Methods

- We recommend that AGENT makes the glossary: on the `AGENT` page, click `Help me extract terminology`
  - AGENT uses the `glossary` skill to extract proper nouns from the source text and adds descriptions such as gender
  - AGENT asks for approval before it writes to the project, so you can check the result first
- You can also ask AGENT to check and clean up an existing glossary, for example `Check the glossary for entries that should not be in it`
- Command-line users can use the `analyze` command to generate glossaries in batch. See [[CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN)]
- You can also make a glossary manually from the source text
- **Important**: check automatically generated results carefully, especially character names and genders

## Glossary Page

- The switch on the page controls whether the glossary is used during translation
- You can set each term to `Case-sensitive`
- The match column shows the number of items that contain the term. Use `Query source` to find them, or `Query subset relations` to find terms that contain each other

## Presets

You can save frequently used glossary data as presets for quick loading in new projects.

- On the glossary page, click `Preset` to `Import` a preset, `Save Preset`, rename it, or delete it
- After you `Set as Default Preset`, it is loaded automatically when you create a new project
- Built-in presets:
  - `Example` - a simple example of how to write a glossary
  - `Common Menu Text` - common menu text in games
- Built-in presets are in `builtin/glossary/preset/` in the app folder. User presets are saved in `userdata/glossary/`

## Import and Export

- Supported formats: JSON (`.json`) and Excel (`.xlsx`). You can also drag a file onto the page to import it
- Three formats are supported for import:
  - Standard list: `[{"src": "...", "dst": "...", "info": "..."}, ...]`
  - Actors.json (RPG Maker): `[{"id": 1, "name": "...", "nickname": "..."}, ...]`
  - Key-value dictionary: `{"src": "dst", ...}`
- If duplicate rules are found during import, you can select how to handle them
- Export creates both `.xlsx` and `.json` files

## Glossary Check

- After translation, the app checks automatically whether the glossary is applied in the translation
- Terms that are not applied are marked `Glossary Not Applied` on the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page, where you can filter them
- We recommend `Help me review and correct the translation` in AGENT to correct them together
