## Foreword
- Before reading the advanced tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and ensure you have successfully run through the translation workflow.

## Feature Description
- In translation tasks, there are often text segments that need to remain unchanged in the translated text and do not require translation.
- For example, in the following text, `\C[9]` and `\C[18]` are color codes and should not be translated.

```js
[フォーマルコア]ソウルフォージ・ギアの性能の傾向を変動させる。
\C[9]↑↑攻撃・敏捷\CR / \C[18]↓防御\CR
```

```js
[标准核心]改变灵魂熔炉装备的性能倾向。
\C[9]↑↑攻撃・敏捷\CR / \C[18]↓防御\CR
```

- In such cases, this feature can be used to protect these text segments to prevent them from being translated.

## Workflow
- When `Custom Text Protection Rules` is disabled, the system will automatically determine the text format and game engine based on the content, and intelligently select appropriate protection rules.
- When `Custom Text Protection Rules` is enabled, it will directly use `Custom Rules` for matching. The UI also provides preset rules for various common game engines.
- These rules not only affect the feature itself but are also used by other functions such as `Code Fix` and `Result Check`.

## Matching Logic
- Each rule will be applied sequentially to the `Source Text` to find `Target Text Segments`.
- If a match is found, different protection methods will be applied based on the position of the `Target Text Segment` within the text:
  - For `Target Text Segments` at the beginning or end of each line in the `Source Text`, they will be removed before translation and reinserted afterward.
  - For other `Target Text Segments`, corresponding prompt combinations will be constructed to instruct the model to preserve them as-is during translation.
  - When multiple rules match consecutively, the matched `Target Text Segments` will be merged and processed together.
- `Custom Rules` use `Python Standard Regex` syntax but do not support the `alternation operator |`.

## Matching Example
- Suppose we have the following rules:
  - `\[a-z]\[\d+?\]`
  - `<.+?:.+?>`
  - `\s`
- Then, for the text `\C[9] <sg_code:1>↑↑攻撃・敏捷\CR / \C[18]↓防御\CR`, the following `Target Text Segments` will be matched:
  - Start/End - `\C[9]` ` ` `<sg_code:1>`
  - Others - `\C[18]`

## FAQ
- `Smart Rules` perform well with most text formats and game engines. If there are no special requirements, custom rules are generally not needed.