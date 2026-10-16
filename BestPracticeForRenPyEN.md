## Preface
- Before you read the advanced tutorials, read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and complete one translation

## Overview
- Exporting text with [[MTool](https://mtool.app)] is the easiest way to translate a game
- But when [[MTool](https://mtool.app)] exports text, it splits sentences into clauses or phrases, for example:
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```
- When these broken phrases are translated directly, the missing subject and other parts often cause wrong results and low quality
- This tutorial shows an `embedded translation` method that gives better quality and does not need `MTool` to run the game

## Download the Translator
- Download the latest version of `LinguaGacha` from the [[Releases page](https://github.com/neavo/LinguaGacha/releases)] and set it up as described in the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)]

## Video Tutorial
[AI Translation of RenPy Engine Games (Chinese)](https://space.bilibili.com/631729629/lists/4832968)

## FAQ
- How do I identify the game engine?
  - Give AGENT a screenshot of the game folder: `This is the game folder, tell me which engine it uses and which tutorial to read`
- Does the game need `LinguaGacha` or another translation tool to run?
  - No. The embedded translation changes the original game files directly. After translation, you do not need a translation tool

## Related Tutorials
- [Best Practices for High-Quality Translation of WOLF Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFEN)
- [Best Practices for High-Quality Translation of RenPy Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN)
- [Best Practices for High-Quality Translation of RPGMaker Series Engine Games](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN)
