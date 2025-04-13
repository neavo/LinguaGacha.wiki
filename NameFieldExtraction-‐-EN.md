## Foreword
- Before reading the advanced tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial-‐-EN)] and actually run through the translation process.

## Overview
- In RenPy and some GalGame games, there are independent character name fields in the text.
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
// sample.json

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

- `LinguaGacha` will automatically handle this part of the text in a special way.
  - Ensure consistency of translated names
  - Serve as translation auxiliary information to improve translation quality

## Name Field Extraction
- Using the `Treasure Chest` - `Name-Field Extraction` function, you can extract this data into a glossary before translation.
- Manually reviewing and supplementing information for these glossary entries can achieve better translation results.