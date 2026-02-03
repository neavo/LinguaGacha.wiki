## Foreword

- Before reading the Advanced Tutorials series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and actually run through the translation process.

## Overview

- RenPy engine games and some GalGame games have independent character name fields in the text.
- These are used to indicate the speaker of the current text, for example:

```python
# sample.rpy

# game/chapter_5.rpy:729
translate schinese ch5_misty4_1ab51742:

    # "Boy" "I'm s-supposed to be that thing?!" with vpunch
    "Boy" "" with vpunch

    # Character("Some guy") "*Snores."
    Character("Some guy") ""

```

```js
// sample.json (SExtractor export format)

[
    {
        "name": "Ｙ",
        "message": "「撮られまくってるべ」"
    },
    {
        "name": "虎鉄",
        "message": "「ありゃ撮られてるんじゃない。撮らせてんだ」"
    },
]
```

- `LinguaGacha` will automatically handle this part of the text in a special way:
  - Ensure consistency of translated names
  - Serve as translation auxiliary information to improve translation quality

## Workflow

The complete workflow of the name field extraction feature is as follows:

1. **Load Project**: Load the translation project (`.lg` file) to be processed in the main interface
2. **Access Feature**: Click `Toolbox` -> `Name-Field Extraction`
3. **Extract Names**: Click the `Extract` button, and the system will extract all name fields from the project
4. **Translate Names** (Optional): Click the `Translate` button, and the system will automatically translate the extracted names
5. **Manual Review**: Check the extraction and translation results, and manually correct inaccurate entries
6. **Import to Glossary**: Click the `Import to Glossary` button to import the reviewed names into the glossary

## Supported Game Types

The name field extraction feature supports the following game types:

| Game Type | File Format | Name Field Source |
|-----------|-------------|-------------------|
| RenPy Engine Games | `.rpy` | `Character("Name")` or `"Name" "Dialogue"` format |
| GalGame (SExtractor Export) | `.json` | `name` or `names` field |

## Extraction Logic

- The system traverses all entries in the project and extracts entries where the `name_src` field is not empty
- For duplicate names, the system selects the longest context as reference
- Extraction results are displayed sorted by original text

## Configuration Options

The following configurations can be adjusted in `Expert Settings`:

- **Write translated name fields to file** (`write_translated_name_fields_to_file`)
  - Default: `Enabled`
  - Description: Controls whether to write translated name fields to the output file
  - Note: In some GalGames, name fields are bound to resources like character portraits and voice files. Translation may cause game errors. In such cases, you can disable this feature.

## Usage Recommendations

- After extraction, it is recommended to manually review the results to ensure the extracted names are accurate
- For unimportant NPC names, you may choose not to import them into the glossary
- After importing to the glossary, it is recommended to use the glossary feature to ensure consistency of name translations

