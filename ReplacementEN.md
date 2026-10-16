## Foreword

- Before you read the advanced tutorials, read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and complete one translation

## Overview

- `Text Replacement` has two pages: `Pre-translation` and `Post-translation`
- `Pre-translation` replacement changes target words in the source text before translation
- `Post-translation` replacement changes target words in the translation after translation

## Feature Description

- Use `Pre-translation` and `Post-translation` replacement to pre-process and post-process text for better translation quality
- For example:
  - In `Pre-translation`, replace text that should not be translated, or that the AI processes badly, with an emoji. Then change it back in `Post-translation`
  - In `Pre-translation`, remove or correct meaningless garbled text or spelling errors
  - In `Post-translation`, correct wrong forms of address or punctuation
- Rules run in list sequence. You can drag rules to change the sequence
- You can set each rule to `Case-sensitive`

## Make Rules with AGENT

- We recommend that you describe the replacement that you want to AGENT in your own words, and let AGENT write the rules, for example:
  - `Change every "Senpai" in the translation to "Senior", and add a post-translation rule for it`
  - `Each line of the translation starts with an extra space, write a post-translation rule to remove it`
- For complex patterns, AGENT writes regular expression rules for you. You do not need to learn regular expressions
- AGENT asks for approval before it writes rules. After the write, use the match column to see which items a rule matches

## Regex Mode

- Turn on the `Regular Expression` option of a rule for more powerful replacements. The syntax notes below are a reference for manual rule editing
- Rules use `JavaScript regular expression` syntax. In the replacement, use `\1`, `\2` for match groups
- A rule applies to the full text of an item. `^` and `$` match the start and end of the full text, for example:
  - `^(.)` -> `[Tom]\1` adds `[Tom]` at the start of the text
  - `\s{2,}` -> ` ` changes runs of whitespace to one space
- If a rule is not valid, the page shows `Invalid regular expression`

## Ruby Text Cleaning (Global Setting)

- In `WOLF` and `GalGame` games, there are sometimes ruby codes such as `\r[漢字,かんじ]` or `[ruby text="かんじ"]`
- Usually, the ruby part is not necessary for translation
- This is not done with replacement presets. It is a global feature that the `Expert Settings` - `Clean Ruby Text` switch controls
- When it is on, ruby codes are removed during pre-processing, and the base text for translation stays

## Presets

- On the page, click `Preset` to `Import` a preset, `Save Preset`, rename it, or delete it
- After you `Set as Default Preset`, it is loaded automatically when you create a new project

### Pre-translation Presets

- `Example` - a simple example of how to write replacement rules

### Post-translation Presets

- `Common` - corrections for common errors, such as punctuation and forms of address
- `Convert Leading/Trailing Half-Width Quotes to Corner Brackets` - changes the half-width quotes `"` at the start and end of each line to corner brackets `「」`
  - Use it to correct quotes that do not match Chinese conventions, when `the source is English` or when `punctuation is used irregularly`
  - Note: some games use half-width quotes `"` in code. Changing them can cause game errors

### Preset File Locations

- Built-in presets: `builtin/pre_translation_replacement/preset/` and `builtin/post_translation_replacement/preset/` in the app folder
- User presets: `userdata/pre_translation_replacement/` and `userdata/post_translation_replacement/`

## Import and Export

- Supported formats: JSON (`.json`) and Excel (`.xlsx`). You can also drag a file onto the page to import it
- Two formats are supported for import:
  - Standard list: `[{"src": "...", "dst": "...", "regex": false, "case_sensitive": false}, ...]`
  - Key-value dictionary: `{"src": "dst", ...}`
- If duplicate rules are found during import, you can select how to handle them
- Export creates both `.xlsx` and `.json` files
