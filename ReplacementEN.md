## 🔁 What It Is

**`Pre-translation`** and **`Post-translation`** replacement live under **`Quality`** in the project workspace (both enabled by default). They rewrite source text before translation or translated text afterward to clean up quirks or enforce consistent wording.

| Type | When It Runs | Typical Use |
| :--- | :--- | :--- |
| **`Pre-translation`** | On source text before translation | Remove garbled characters, fix typos, or temporarily mask tricky tokens |
| **`Post-translation`** | On translations after translation | Unify forms of address (`Senpai` → `Senior`), normalize punctuation, or trim extra spaces |

> 💡 You can pair both together: swap a special token into a safe placeholder before translation, then swap it back afterward.

---

## 🚀 How to Add Rules

### Recommended: Let `AGENT` Handle It

Describe the replacement you want, and `AGENT` writes literal or regex rules directly into the project:

```text
Change every "Senpai" in the translation to "Senior", and add a post-translation rule for it.
```

```text
Each line of the translation starts with an extra space—add a post-translation rule to strip it.
```

- For complex patterns, `AGENT` builds and verifies the regular expression for you—no regex syntax required

### Manual Editing

Add rules directly on the **`Pre-translation`** or **`Post-translation`** page with source and replacement text, and drag rows to adjust execution order.

---

## 📌 Key Notes & Regex Mode

- **Execution order**: Rules run from top to bottom; drag rows to reorder them
- **Per-rule options**: Each rule can toggle **`Case-sensitive`** and **`Regular Expression`** individually
- **Audit hits**: Check the **`Hits`** column after adding a rule to make sure it matches only intended lines

### Regex Quick Reference (Manual Editing)

When **`Regular Expression`** is enabled on a rule (invalid syntax shows **`Invalid regular expression`**):

| Pattern | Effect |
| :--- | :--- |
| `\1` `\2` | Reference capture groups in the replacement |
| `^` `$` | Match the start and end of the full text |
| `^(.)` → `[Tom]\1` | Prepend `[Tom]` to the start of the text |
| `\s{2,}` → ` ` | Collapse consecutive whitespace into a single space |

---

## 🈁 Ruby Text Handling

Some games embed furigana/ruby tags such as `\r[漢字,かんじ]` or `[ruby text="かんじ"]`:

- The app does not strip ruby automatically—ruby goes to the model alongside base text
- When `AGENT` translates, it checks the ruby's purpose: plain reading guides stay intact, while meaningful or pun-bearing ruby is translated or woven into the line
- To strip a specific ruby tag before translation, add a regex **`Pre-translation`** rule such as `\\r\[([^,\]]*),[^\]]*\]` → `\1`

---

## 💾 Presets & Import / Export

### Preset Management

| Action | Description |
| :--- | :--- |
| **`Save Preset`** | Saves the current rule list as a preset |
| **`Import`** | Adds a saved preset to the current project |
| **`Set as Default Preset`** | Automatically loads this preset in newly created projects |

Built-in presets:

| Preset | Contents |
| :--- | :--- |
| Pre-translation - `Example` | Sample rule patterns |
| Post-translation - `Common` | Common punctuation and address normalizations |
| Post-translation - `Convert Leading/Trailing Half-Width Quotes to Corner Brackets` | Replaces leading/trailing `"` on each line with `「」` |

> ⚠️ Half-width quotes `"` can be syntax delimiters in some games—replacing them blindly may break scripts.
>
> 💡 User presets are stored in `userdata/pre_translation_replacement/` and `userdata/post_translation_replacement/` inside the app directory.

### Import & Export

- Supports `.json` and `.xlsx` files (drag-and-drop supported); duplicate rules prompt for how to handle them
- Exporting generates both `.json` and `.xlsx` files together

`.json` supports two formats:

```json
[{ "src": "Senpai", "dst": "Senior", "regex": false, "case_sensitive": false }]
```

```json
{ "Senpai": "Senior" }
```
