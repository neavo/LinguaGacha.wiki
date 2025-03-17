## Introduction
- Before reading the advanced tutorial series, please read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] carefully and actually run through the translation process.

## Overview
- RenPy and some GalGame games have independent character name fields in the text.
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

- Considering the translation quality, these texts are currently not translated in the `LinguaGacha` translation process.
- We can use the `Character Name Injection` feature to process this part of the text separately before or after translation.

## Usage Flow
- Put the game text to be processed into the `Input Folder`. Note that only the above two file formats are currently supported.
- Execute `Step 1 - Extract and Translate`. After the translation is complete, the result file will be generated in the `Output Folder`.
- Open the result file, and you will see data similar to the following:

![QQ截图20250317153726](https://github.com/user-attachments/assets/789e5a8a-36c2-40ac-9cd4-5f2740e470eb)

- Note the text in the 【】:
  - The text in the 【】 on the left is the `Original` character name, and the text in the 【】 on the right is the `Translation` of the character name.
  - In the subsequent steps, based on the `Original` -> `Translation` combination in the data, the `Original` in all name fields in the game text will be replaced with the `Translation`.
  - Please check the translation results and correct them manually if there are any errors.
  - Text other than 【】 does not need to be processed and has no practical effect.
- After completing the correction, execute `Step 2 - Format and Inject`. If the execution is successful, the injected game text will be saved in the `Output Folder`.

## Precautions
- Because the replacement range is all read files,
- Do not process multiple different game projects at one time to avoid data contamination.
