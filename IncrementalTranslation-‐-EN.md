## Preface
- Before reading the Advanced Tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial-‐-EN)] and ensure you have successfully run through the translation process.

## Overview
- Skips data entries that do not require translation when re-translating an already translated file.
- Primarily used for scenarios like supplementary translation when text content is updated.
- Supported File Formats
  - [Ren'Py](https://www.renpy.org) exported game text (.rpy)
  - [MTool](https://mtool.app) exported game text (.json)
  - [Translator++](https://dreamsavior.net/translator-plusplus) project files (.trans)
  - [Translator++](https://dreamsavior.net/translator-plusplus) exported game text (.xlsx)
  - [WOLF Official Translation Tool](https://silversecond.booth.pm/items/5151747) exported game text (.xlsx)

## Usage Flow
- For `.rpy`, `.xlsx`, `.json` files:
  - When a data entry does not contain translated text - Translate
  - When a data entry contains translated text, but the translated text is identical to the original text - Translate
  - When a data entry contains translated text, and the translated text differs from the original text - Skip, do not translate

- For `.trans` files:
  - When a data entry is tagged with the `aqua` label - Translate
  - When a data entry does not contain translated text and is not tagged with `red` or `blue` labels - Translate
  - Other cases - Skip, do not translate