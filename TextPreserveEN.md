## 🛡️ What It Is

**`Text Preserve`** lives under **`Quality`** in the project workspace. Game and script text often contains color tags, variables, and control codes that must stay intact; text preserve tells the translation pipeline **leave matched code tokens untouched**.

| Case | Text |
| :--- | :--- |
| Source | `\C[9]↑↑攻撃・敏捷\CR / \C[18]↓防御\CR` |
| ✅ Correct | `\C[9]↑↑Attack・Agility\CR / \C[18]↓Defense\CR` |
| ❌ Wrong | `\C[nine]↑↑Attack・Agility / C[18]↓Defense` |

> ⚠️ Corrupted control codes or variables can break layout or crash the game.

---

## 🎛️ Three Modes

Choose **`Text Preserve Mode`** at the top of the **`Text Preserve`** page:

| Mode | Behavior | Best For |
| :--- | :--- | :--- |
| **`Smart`** | Automatically applies built-in rules matching the file format or game engine | Almost all projects (**default**) |
| **`Custom`** | Uses only the regular-expression rules configured on this page | Games with custom or unusual control codes |
| **`Off`** | Applies no regex rules and lets the model handle text directly | Plain text with no control codes |

> 💡 Built-in presets cover common base codes plus `Godot`, `RenPy`, `WOLFRPG`, `RPGMAKER`, and `KAG`. Whitespace and line breaks remain protected in all modes.

---

## 🧑‍💻 Setting Up Custom Rules

### Recommended: Let `AGENT` Handle It

Ask `AGENT` directly to inspect your project and write the rules:

```text
Check which control codes in this game must be preserved and set up custom text preserve rules for them.
```

- `AGENT` inspects code patterns in the source text, switches to **`Custom`** mode, and writes verified regex rules directly into the project
- Review the **`Hits`** column afterward, or ask `AGENT` to audit them: `Check whether these text preserve rules match normal text by mistake`

### Manual Setup

1. Switch **`Text Preserve Mode`** to **`Custom`**
2. Optionally click **`Preset`** to import a close engine preset as a starting point, then adjust rules as needed
3. Rules use case-insensitive regular expressions; **`Remarks`** are for your own reference only

---

## 📌 Key Notes & Verification

- **Code-only lines are skipped**: Items made entirely of protected tokens are skipped automatically and not sent to the model
- **Audit match scope**: Check the **`Hits`** column to inspect which items a rule matches and catch overly broad regexes early
- **Refresh timing**: After changing modes or rules, proofreading statistics take a moment to refresh
- **Proofreading integration**: Lines where protected tokens were altered are flagged as **`Text preserve failed`** under [Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN); tell `AGENT` `Help me review and correct the translation` to repair them in bulk
