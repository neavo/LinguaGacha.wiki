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
[Standard Core]Changes the performance tendency of Soul Forge Gear.
\C[9]↑↑Attack・Agility\CR / \C[18]↓Defense\CR
```

- In such cases, this feature can be used to protect these text segments and prevent them from being translated.

## Operating Modes

The text preservation feature provides three operating modes:

| Mode | Description |
|------|-------------|
| **Off** | Do not use any text preservation rules |
| **Smart** | Automatically determine text format and game engine based on content, and intelligently select appropriate preservation rules (**Default**) |
| **Custom** | Use user-defined rules for matching. The UI also provides preset rules for various common game engines |

## Smart Rules

- When `Smart` mode is selected, the system automatically loads corresponding preset rules based on text type and language
- Preset rule file location: `resource/preset/text_preserve/{language}/{text_type}.json`
- Supported text types include: General, KAG engine, RenPy engine, RPGMaker, WOLF engine, etc.

## Custom Rules

- When `Custom` mode is selected, the system directly uses rules added by the user in the UI for matching
- Custom rules use `Python standard regular expression` syntax
- Multiple rules can be used simultaneously, and multiple rules will be automatically joined with `|`

### Matching Logic

- Each rule will be applied sequentially to the `original text` to find `target text segments`
- If a match is found, different preservation methods will be applied depending on the position of the `target text segment` within the text:
  - For `target text segments` at the beginning or end of each line in the `original text`, they will be directly removed before translation and reinserted after translation
  - For other `target text segments`, corresponding prompt combinations will be constructed to instruct the model to preserve them as is during translation
  - When multiple rules match consecutively, the matched `target text segments` will be merged and processed together

### Preset Rules

In custom mode, the UI provides the following preset rules for common engines:

- **General**: `\[.+?\]`, `<.+?>` and other common code formats
- **RPGMaker**: Color codes, variables, control characters, etc.
- **WOLF**: WOLF engine-specific code formats
- **RenPy**: RenPy engine tags and codes
- **KAG**: KAG engine code formats

## Protection Mechanisms

The text preservation feature ensures protected content is not translated through the following mechanisms:

1. **Prefix/Suffix Processing**: Automatically removes text segments matching preservation rules at line start/end, and reinserts them after translation
2. **Prompt Guidance**: Provides examples of protected codes in translation prompts, requiring the model to preserve them as is
3. **Result Checking**: Checks after translation whether protected content has been modified
4. **Code Repair**: Automatically repairs extra or missing protected code segments in the translated text

## Configuration Options

The following configurations can be adjusted in `Expert Settings`:

- **Auto-process prefix/suffix preserved text** (`auto_process_prefix_suffix_preserved_text`)
  - Default: `Enabled`
  - Description: Whether to automatically remove text segments matching preservation rules at line start/end, and reinsert them after translation

## Frequently Asked Questions

- `Smart` mode performs well with most text formats and game engines. If there are no special requirements, custom rules are generally not needed
- If the game uses special code formats, it is recommended to use `Custom` mode to add corresponding rules
- When adding rules, it is recommended to test on a small amount of text first to ensure the rule does not accidentally affect normal text

