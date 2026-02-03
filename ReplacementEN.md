## Foreword

- Before reading the Advanced Tutorials series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and actually run through the translation process.

## Overview

- `Pre-Translation Replacement` refers to replacing target words in the original text *before* translation begins.
- `Post-Translation Replacement` refers to replacing target words in the translated text *after* translation is complete.

## Feature Description

- The main purpose of `Pre-Translation Replacement` and `Post-Translation Replacement` is to pre-process and post-process text to improve translation quality.
- For example:
  - In `Pre-Translation Replacement`, replace text unsuitable for translation or that AI handles poorly with emoji, then restore it in `Post-Translation Replacement`.
  - In `Pre-Translation Replacement`, remove or modify meaningless garbled text or incorrect spellings.
  - In `Post-Translation Replacement`, correct incorrect forms of address or punctuation, e.g., `学长` -> `前辈`.

## Character Code Restoration

- Besides the basic uses mentioned earlier, a crucial application is `Character Code Restoration` when translating `RPGMaker MV/MZ` engine games.
- In `RPGMaker MV/MZ` games, character names are often not represented directly in plain text but use character codes like `\nn[1]`. For example:

```python
あれは、\NN[1]さん……    ->   あれは、小夜月さん……
```

- Restoring character codes to plain text can `significantly improve the effectiveness of both translation and code preservation`. Please do not skip this step.
- `Actors.json` is typically found in the `data` or `www\data` folder within the `RPGMaker MV/MZ` game directory.
- Once you find `Actors.json`, you can directly import it on the `Pre-Translation Replacement` page. A successful import will look like the image below:

> ![QQ截图20250211173027](https://github.com/user-attachments/assets/c2e95209-356e-4fc4-902e-357a6742bb12)

- Importing `Actors.json` will generate the following replacement rules:

| Field | Generated Code | Description |
|-------|---------------|-------------|
| `name` | `\n[ID]` and `\N[ID]` | Used to restore character name |
| `nickname` | `\nn[ID]` and `\NN[ID]` | Used to restore character nickname |

- The plugin only uses the following data fields from `Actors.json`. You can also manually create a file to provide this data:

``` json
[
  {
    "id": 1,
    "name": "静叶", // Used to restore \n[1]
    "nickname": "小夜月", // Used to restore \nn[1]
  },
]
```

### Special Handling for Nameable Characters

- If the game includes characters whose names can be set by the player, handle them specially to avoid breaking the naming feature.
- Compare `in-game information` with `Actors.json` to find the ID of the nameable character(s).
- Suppose you find through comparison that the character with `ID = 1` is the one whose name can be set by the player in the game.
- Then, you need to delete the replacement entries for `\n[1]`, `\nn[1]`, `\N[1]`, and `\NN[1]` (corresponding to that ID) *before* translating to avoid interfering with the naming function.

## Regex Mode

- After selecting the target item(s) (multi-select is possible), you can toggle `Regex Mode` on or off via the right-click context menu.
- Using `Regex Mode` allows for more powerful replacements, for example:
  - `^(.)` -> `\1【Tom】` can insert the extra text `【Tom】` at the beginning of each line.
  - `\s*?` -> `\s` can remove redundant whitespace characters.
- You can systematically learn about regular expressions through the following resources:
  - [[Regular Expression 30-Minute Tutorial](https://deerchao.cn/tutorials/regex/regex.htm)]
  - Or you can ask an AI for help.
- During execution, the expression you enter in the UI is passed `verbatim` to the engine and applied `line by line` for matching and replacement.
  - Please ensure you follow `Python`'s regex syntax, for example, using `\1` to represent capture group 1.

## Ruby Text Cleaning (Global Setting)

- In `WOLF` and `GalGame` games, you sometimes encounter ruby text codes like `\r[漢字,かんじ]` or `[ruby text="かんじ"]`.
- During translation, the ruby text (phonetic annotation) part is often not needed.
- This is not implemented via replacement presets, but through a global feature controlled by the `Expert Settings` -> `Clean Ruby` toggle.
- When enabled, ruby text codes will be automatically removed during the pre-processing stage, keeping only the Kanji/main characters that need translation.

## Preset Rules

### Glossary Presets

- `Example` - Simple example of how to format a glossary
- `Common Menu Text` - Text for commonly used menu items in games

### Pre-Translation Replacement Presets

- `Example` - Simple example of how to format replacement rules

### Post-Translation Replacement Presets

- `Common` - This preset contains fixes for some common errors, such as punctuation and address corrections
- `Convert Leading/Trailing Half-Width Quotes to Corner Brackets` - This preset can convert half-width quotes (`"`) at the beginning and end of each line of text to corner brackets (`「」`)
  - Generally used to correct quotes resulting from `English source text` or `non-standard punctuation usage` to conform to East Asian typographical conventions
  - Please note: Some games use half-width quotes (`"`) for code purposes. Incorrectly converting these may cause game errors.

### Preset File Locations

- Glossary presets: `resource/preset/glossary/{en|zh}/`
- Pre-Translation Replacement presets: `resource/preset/pre_translation_replacement/{en|zh}/`
- Post-Translation Replacement presets: `resource/preset/post_translation_replacement/{en|zh}/`

### Custom Presets

- You can also add your own frequently used data to the presets.
- Simply place the exported `.json` file into the corresponding folder mentioned above.

## Import and Export

- **Supported formats**: JSON (`.json`) and Excel (`.xlsx`)
- **Import supports three formats**:
  - Standard dictionary list: `[{"src": "...", "dst": "...", "info": "...", "regex": false}, ...]`
  - Actors.json (RPG Maker): Automatically converted to character code format
  - Key-value dictionary: `{"src": "dst", ...}`
- **Export generates both** `.xlsx` and `.json` formats

