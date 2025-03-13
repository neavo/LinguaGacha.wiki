## Preface
- Before reading the advanced tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] and actually run through the translation process.

## Overview
- `Pre-translation Replacement` refers to replacing target words in the original text before translation begins.
- `Post-translation Replacement` refers to replacing target words in the translated text after translation is complete.

## Functional Description
- The main purpose of `Pre-translation Replacement` and `Post-translation Replacement` is to pre-process and post-process the text to improve translation quality.
- For example:
  - In `Pre-translation Replacement`, replace some text that is not suitable for translation or that AI does not handle well with emojis, and then restore them in `Post-translation Replacement`.
  - Remove or modify meaningless garbled characters or incorrect spellings in `Pre-translation Replacement`.
  - Correct incorrect titles or punctuation marks in `Post-translation Replacement` (e.g., `学长` -> `前辈`).

## Advanced Usage
- In addition to the basic usage mentioned above, an important use case is `Character Code Restoration` when translating games made with the `RPGMaker MV/MZ` engine.
- In `RPGMaker MV/MZ` games, character names often do not use plain text directly, but use character codes like `\n[1]` or `\nn[1]`, for example:

```python
あれは、\NN[1]さん……    ->   あれは、小夜月さん……
```

- Restoring character codes to plain text can `significantly improve the quality of translation and code preservation`. Please do not skip this step.
- `Actors.json` is usually located in the `data` or `www\data` folder of the `RPGMaker MV/MZ` game directory.
- Once you've found `Actors.json`, you can import it directly on the `Pre-translation Replacement` page.  After successful import, it should look like the image below:

> ![QQ Screenshot 20250211173027](https://github.com/user-attachments/assets/c2e95209-356e-4fc4-902e-357a6742bb12)

- The plugin will only use the following data fields from `Actors.json`. You can also manually create a file to provide this data:
```json
[
  {
    "id": 1,
    "name": "Shizuha", // Used to restore \n[1]
    "nickname": "Sayotsuki", // Used to restore \nn[1]
  },
]