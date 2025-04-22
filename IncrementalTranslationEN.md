## Foreword
- Before reading the Advanced Tutorials series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and actually run through the translation process.

## Overview
- When performing a second translation on files that have already been translated, skip data entries that do not require translation.
- Primarily used for scenarios like supplementary translation when text content is updated.
- Supported file formats:
  - [RenPy](https://www.renpy.org) exported game text (.rpy)
  - [MTool](https://mtool.app) exported game text (.json)
  - [Translator++](https://dreamsavior.net/translator-plusplus) project files (.trans)
  - [Translator++](https://dreamsavior.net/translator-plusplus) exported game text (.xlsx)
  - [WOLF Official Translation Tool](https://silversecond.booth.pm/items/5151747) exported game text (.xlsx)

## Usage Flow
- For `.rpy`, `.xlsx`, `.json` files:
  - When a data entry does not contain `Translated Text` - Translate
  - When a data entry contains `Translated Text`:
    - But the `Translated Text` matches the `Original Text` - Translate
    - But the `Translated Text` does not match the `Original Text` - Skip, do not translate

- For `.trans` files:
  - When a data entry is tagged with `Aqua` - Translate
  - When a data entry does not contain `Translated Text` and is not tagged with `Red` or `Blue` - Translate
  - Other cases - Skip, do not translate