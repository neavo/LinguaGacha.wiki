## Foreword
- Before reading the advanced tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial-‐-EN)] and actually run through the translation process.

## Overview
- In RenPy and some GalGame games' text, there will be independent character name fields.
- Used to indicate the speaker of the current text, for example:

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

- `LinguaGacha` will automatically perform special processing on this part of the text.
  - Ensure consistency of translated names.
  - As translation auxiliary information, to improve translation quality.