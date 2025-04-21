## Overview
- At the start of the task, `LG` will read all supported files in the input folder (and its subdirectories), including but not limited to:
  - Subtitles (.srt .ass)
  - E-books (.txt .epub)
  - Markdown (.md)
  - [RenPy](https://www.renpy.org) exported game text (.rpy)
  - [MTool](https://afdian.com/a/AdventCirno) exported game text (.json)
  - [SExtractor](https://github.com/satan53x/SExtractor) exported game text (.txt .json .xlsx)
  - [Translator++](https://dreamsavior.net/translator-plusplus) project files (.trans)
  - [Translator++](https://dreamsavior.net/translator-plusplus) exported game text (.xlsx)

## Details
- Documents and e-books `.md` `.txt` `.epub` will translate all content.
- Translator++ project files `.trans` will translate all untranslated text that is not tagged with `red` or `blue` labels.
- Other formats are processed according to the rules described below: The position marked as <Original Text> is the content that will actually be translated.

### .srt
```js
1
00:00:08,120 --> 00:00:10,460
<Original Text>

2
00:00:14,000 --> 00:00:15,880
<Original Text>

3
00:00:15,880 --> 00:00:17,300
<Original Text>
```

### .ass
```js
[Script Info]
; This is an Advanced Sub Station Alpha v4+ script.
...

[V4+ Styles]
...

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 0,0:00:08.12,0:00:10.46,Default,,0,0,0,,<Original Text>
Dialogue: 0,0:00:14.00,0:00:15.88,Default,,0,0,0,,<Original Text>
Dialogue: 0,0:00:15.88,0:00:17.30,Default,,0,0,0,,<Original Text>
```

### .rpy
```python
# game/script.rpy:95
translate piglatin start_636ae3f5:
    # e "<Original Text>"
    e "<Ignore>"

translate None strings:
    old "<Original Text>"
    new "<Ignore>"
```

### .json
- The first: Use [MTool](https://afdian.com/a/AdventCirno) to export the game text.
- If the Translation is different from the Original Text, the Translation will be kept.
```json
  {
      "<Original Text>": "<Translation>",
      "<Original Text>": "<Translation>",
      "<Original Text>": "<Translation>",
  }
```
- The second: Use [SExtractor](https://github.com/satan53x/SExtractor) to export the game text.
```json
  {
      { "name": "<Ignore>", "message": "<Original Text>" },
      { "name": "<Ignore>", "message": "<Original Text>" },
      { "name": "<Ignore>", "message": "<Original Text>" },      
  }
```

### .xlsx
- Only reads text where the first column has content and the second column is empty.
```js
<Original Text>,<Empty>
<Original Text>,<Ignore>
<Original Text>,<Empty>
```