## Foreword
- Before reading the Advanced Tutorials series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and actually run through the translation process.

## Feature Description
- However, when exporting text, [[MTool](https://mtool.app)] will split sentences into several clauses or phrases, for example:
```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```
- If these fragmented phrases are translated directly, the translation quality will be low due to the lack of subjects and other morphemes, often leading to incorrect results.
- If these fragmented phrases are translated directly, the translation quality will be low due to the lack of subjects and other morphemes.
- This feature will remove duplicate phrases before translation and then restore these phrases using the complete translated sentences after translation.
- In this way, the quality of the translation is guaranteed.
- At the same time, because repeated translation of content is avoided, it can significantly reduce `translation time` and `Token consumption`, up to 40%.

## Frequently Asked Questions
- Because the original text and Japanese sentence order do not always correspond one-to-one, sometimes the restoration of short sentences is not one-to-one, for example:
``` json
{
    "名前も姿ももう知られちゃってる……。": "名字和样子都被知道了……呜呜，好羞耻……",
    "うう、恥ずかしい……。": "　",
}
```
- These two short sentences are split from a complete sentence.
- After translation, it becomes a complete sentence, and the translation is all mapped to the first line, with no content in the second line.
- In most cases, these two short sentences are also displayed together, so the actual display effect will not be wrong.
- If a small number of display misalignment problems do occur, you can manually correct the text.