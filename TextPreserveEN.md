## Foreword
- Before reading the Advanced Tutorial Series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and ensure you have successfully run through the translation process.

## Feature Description
- This is an expert feature. Please enable `Expert Mode` first.
- In translation tasks, there are often text segments that need to remain unchanged in the translated text, without requiring translation.
- For example, in the following text, `\C[9]` and `\C[18]` are color codes and should not be translated.

```js
[フォーマルコア]ソウルフォージ・ギアの性能の傾向を変動させる。
\C[9]↑↑攻撃・敏捷\CR / \C[18]↓防御\CR
```

```js
[标准核心]改变灵魂熔炉装备的性能倾向。
\C[9]↑↑攻撃・敏捷\CR / \C[18]↓防御\CR
```

- In such cases, this feature can be used to protect these text segments and prevent them from being translated.

## Workflow
- When `Custom Text Preserve Rules` are disabled, the system will automatically determine the text format and game engine based on the content, and intelligently select appropriate preserve rules.
- When `Custom Text Preserve Rules` are enabled, it will directly use the `Custom Rules` for matching. The UI also provides preset rules for various common game engines.
- These rules not only affect the feature itself but are also used by other features like `Code Repair` and `Result Check`.

## Matching Logic
- Each rule will be applied sequentially to the `original text` to find `target text segments`.
- If a match is found, different preserve methods will be applied depending on the position of the `target text segment` within the text:
  - For `target text segments` at the beginning or end of each line in the `original text`, they will be directly removed before translation and reinserted after translation.
  - For other `target text segments`, corresponding prompt combinations will be constructed to instruct the model to preserve them as is during translation.
  - When multiple rules match consecutively, the matched `target text segments` will be merged and processed together.
- `Custom Rules` use `Python standard regular expression` syntax but do not support the `alternation operator |`.

## Matching Example
- Assume the following rules:
  - `\[a-z]\[\d+?\]`
  - `<.+?:.+?>`
  - `\s`
- Then for the text `\C[9] <sg_code:1>↑↑攻撃・敏捷\CR / \C[18]↓防御\CR`, the following `target text segments` will be matched:
  - Start/End - `\C[9]` ` ` `<sg_code:1>`
  - Other - `\C[18]`

## Frequently Asked Questions
- `Smart Rules` perform well with most text formats and game engines. If there are no special requirements, custom rules are generally not needed.