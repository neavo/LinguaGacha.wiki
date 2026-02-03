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

- Manually compile terms from source material
- Use [KeywordGacha](https://github.com/neavo/KeywordGacha) - `AI-powered next-generation tool for generating glossaries` 👈👈
- **Critical Note**: Even AI-generated glossaries from KeywordGacha require rigorous manual verification

## Auto Glossary (Laboratory Feature)

- **Location**: `Laboratory` -> `Auto Glossary` toggle
- **Description**: Automatically extracts character names not in the glossary during translation and adds them to the glossary
- **Limitations**:
  - Only applicable to non-Sakura models
  - Only adds entries containing gender information (male/female)
- **Recommendation**: Use with manual review to ensure accuracy of automatically extracted terms

## Preset Rules

You can save commonly used glossary data as presets for quick loading in new projects.

### Preset File Locations

- Chinese presets: `resource/preset/glossary/zh/`
- English presets: `resource/preset/glossary/en/`
- User custom presets: `resource/preset/glossary/user/`

### Built-in Presets

- `01_example.json` - Simple example of glossary formatting
- `02_common_menu_text.json` - Text for commonly used menu items in games

### Custom Presets

- Export your commonly used glossary as a `.json` file
- Place it in the corresponding language preset folder
- It will be automatically loaded when creating new projects (if default preset is configured)

## Import and Export

- **Supported formats**: JSON (`.json`) and Excel (`.xlsx`)
- **Import supports three formats**:
  - Standard dictionary list: `[{"src": "...", "dst": "...", "info": "..."}, ...]`
  - Actors.json (RPG Maker): `[{"id": 1, "name": "...", "nickname": "..."}, ...]`
  - Key-value dictionary: `{"src": "dst", ...}`
- **Export generates both** `.xlsx` and `.json` formats

## Glossary Effectiveness Check

- After translation, the system automatically checks if glossary terms were correctly applied in the translated text
- If glossary terms are not properly translated, a warning will be shown in the result check

