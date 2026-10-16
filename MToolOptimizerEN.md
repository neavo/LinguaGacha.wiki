## Foreword

- Before reading the Advanced Tutorials series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and actually run through the translation process.

## Feature Description

When exporting text, [[MTool](https://mtool.app)] will split sentences into several clauses or phrases, for example:

```json
{
    "名前も姿ももう知られちゃってる……。\nうう、恥ずかしい……。": "……",
    "名前も姿ももう知られちゃってる……。": "……",
    "うう、恥ずかしい……。": "……",
}
```

- If these fragmented phrases are translated directly, the translation quality will be low due to the lack of subjects and other morphemes, often leading to incorrect results.
- This feature identifies and skips duplicate phrases before translation, translating only complete long sentences.
- Then, after translation is complete, it restores these phrases using the complete translated sentences.
- In this way, the quality of the translation is guaranteed.
- At the same time, because repeated translation of content is avoided, it can significantly reduce `translation time` and `Token consumption`, up to 40%.

## How to Enable

- Go to the `Laboratory` page
- Enable the `MTool Optimizer` toggle
- Once enabled, the system will automatically perform optimization at the following times:
  - When creating a new project
  - When loading a project (if configuration has changed)
  - After resetting translation

## How It Works

### Pre-processing Stage

1. Identify JSON files exported by MTool (KVJSON type)
2. Find multi-line text containing line breaks (complete long sentences)
3. Split multi-line text by lines to create "sub-clauses"
4. If an entry's original text equals a sub-clause, mark it as skipped and exclude it from translation

### Post-processing Stage

1. After translation is complete, find all complete translations of multi-line text
2. Split complete translations by lines to correspond with original text
3. Create new entries for each line, filling in the corresponding translation
4. Final output includes complete translations and restored short phrase translations

## Optimization Effects

- **Improved Translation Quality**: Avoids translation errors in fragmented phrases
- **Time and Cost Savings**: Can reduce translation time and Token consumption by up to 40%

## Limitations and Notes

- **Only applicable to JSON files exported by MTool**: Does not work on other formats
- **Restoration may be misaligned**: When Japanese and translated text word order do not correspond, restored short phrases may be unevenly distributed

### Misalignment Example

``` json
{
    "名前も姿ももう知られちゃってる……。": "名字和样子都被知道了……呜呜，好羞耻……",
    "うう、恥ずかしい……。": "　",
}
```

- These two short sentences are split from a complete sentence.
- After translation, it becomes a complete sentence, and the translation is all mapped to the first line, with no content in the second line.
- In most cases, these two short sentences are also displayed together, so the actual display effect will not be wrong.
- If a small number of display misalignment problems do occur, edit the translation of the related full sentence on the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page, or send a screenshot of the problem to AGENT.

## Warning

- Enabling this feature may cause original text to remain or sentences to be incoherent
- If translation results are abnormal, try disabling this feature and re-translating

