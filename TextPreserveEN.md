## 🛡️ What It Is

Game text often contains color codes, variables, and control codes that must stay unchanged. Text preserve tells the translator: **do not touch these parts**.

| | Text |
|:---|:---|
| Source | `\C[9]↑↑攻撃・敏捷\CR / \C[18]↓防御\CR` |
| ✅ Correct | `\C[9]↑↑Attack・Agility\CR / \C[18]↓Defense\CR` |
| ❌ Wrong | `\C[nine]↑↑Attack・Agility / C[18]↓Defense` |

> ⚠️ A broken code can cause wrong display, or even a game error

## 🎛️ Three Modes

On the `Text Preserve` page, select the `Text Preserve Mode`:

| Mode | Effect | Use it when |
|:---|:---|:---|
| `Smart` | Uses built-in rules automatically for the file format and game engine | Almost always (**default**) |
| `Custom` | Uses only the rules that you set on this page | The game uses special code formats |
| `Off` | Uses no rules. The AI decides | Plain text with no code |

> 💡 Built-in presets cover base rules as well as `Godot`, `RenPy`, `WOLFRPG`, `RPGMAKER`, and `KAG`. Whitespace and line breaks are preserved in all modes

## 🧑‍💻 Set Up Custom Rules

**Recommended: let AGENT do it**

1. Switch to `Custom` mode
2. Tell AGENT:

```text
Check which control codes in this game must be preserved, and make text preserve rules for them
```

3. Check the rules from AGENT, then approve the write

**You can also add rules manually**

- Click `Preset` to import the built-in rules of an engine, then change them as necessary
- Rules use regular expressions. Matching is not case-sensitive
- `Remarks` are only reminders for you and have no effect

## 📌 What You Need to Know

- Content that a rule matches stays unchanged and is not translated
- Text that is only code is skipped and not sent to the AI
- The `Hits` column shows which items a rule matches. Use it to check that a rule does not match normal text
- After you change the mode, the proofreading results need a short time to refresh

## 🔍 Check the Result

- After translation, items that did not keep the preserved content are marked `Text Preserve Failed` on the [Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN) page
- Tell AGENT `Help me review and correct the translation` to correct them together
- If you think a rule matches too much, ask AGENT: `Check whether these text preserve rules match normal text by mistake`
