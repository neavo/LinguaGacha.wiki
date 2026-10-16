## Foreword

- Before you read the advanced tutorials, read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and complete one translation

## Feature Description

- In translation tasks, some text must stay unchanged in the translation
- For example, in the text below, `\C[9]` and `\C[18]` are color codes and must not be translated

```js
[フォーマルコア]ソウルフォージ・ギアの性能の傾向を変動させる。
\C[9]↑↑攻撃・敏捷\CR / \C[18]↓防御\CR
```

```js
[Formal Core] Changes the performance tendency of Soul Forge Gear.
\C[9]↑↑攻撃・敏捷\CR / \C[18]↓防御\CR
```

- Use this feature to preserve such text segments, so that they are not translated

## Modes

On the `Text Preserve` page, select the text preserve mode:

| Mode | Description |
|------|-------------|
| **Off** | No preserve rules are used. The AI decides how to process the text |
| **Smart** | Selects suitable preserve rules automatically for the text format and game engine (**default**) |
| **Custom** | Uses the regular expression rules on this page |

- In all modes, basic content such as whitespace and line breaks is always preserved
- After you change the mode, the app refreshes the proofreading results. After a short time, the new check results show on the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page

## Smart Rules

- In `Smart` mode, the app uses the built-in rules for the file format automatically
- Built-in rules are available for `RPGMaker`, `WOLF`, `RenPy`, `KAG`, and other engines. They are in `builtin/text_preserve/preset/` in the app folder
- `Smart` mode works well for most text formats and game engines. Usually, you do not need custom rules

## Custom Rules

- In `Custom` mode, the rules that you add on this page are used
- Rules use `JavaScript regular expression` syntax. Matching is not case-sensitive
- Each rule can have a note. The note is only a reminder and has no effect
- Use `Preset` to import the built-in rules of an engine and change them as necessary

### Make Rules with AGENT

- We recommend that AGENT makes the rules, for example: `Check which control codes in this game must be preserved, and make text preserve rules for them`
- AGENT uses the `text-preserve` skill to scan the source text and decide what to preserve. It asks for approval before it writes

### Matching Logic

- The app matches all rules against the `source text` to find the `target segments` to preserve
- When matches of different rules overlap, the match that starts first wins. If they start at the same position, the earlier rule wins
- Items that contain only `target segments` are not translated
- Other `target segments` are added to the prompt as examples, and the model is told to keep them unchanged

## Result Check

- After translation, the app checks whether the preserved segments are unchanged in the translation
- Items that fail are marked `Text Preserve Failed` on the [[Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN)] page
- We recommend `Help me review and correct the translation` in AGENT to correct them together

## FAQ

- If a game uses special code formats, switch to `Custom` mode, then ask AGENT to scan the source text and add rules for them
- After you add rules, use the match column to check whether a rule matches normal text by mistake. You can also ask AGENT: `Check whether these text preserve rules match normal text by mistake`
