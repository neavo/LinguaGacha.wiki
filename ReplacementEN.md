## 🔁 What It Is

Text replacement changes specified text automatically before or after translation.

| Type | When it runs | Typical use |
|:---|:---|:---|
| `Pre-translation` | Before translation, on the source text | Remove garbled text, correct spelling, change content that the AI handles badly into an emoji |
| `Post-translation` | After translation, on the translation | Make forms of address consistent, correct punctuation |

> 💡 You can use both together: change content into an emoji before translation, then change it back after translation

## 🚀 How to Add Rules

**Recommended: let AGENT do it**

Describe the result that you want, and AGENT writes the rules:

```text
Change every "Senpai" in the translation to "Senior", and add a post-translation rule for it
```

```text
Each line of the translation starts with an extra space, write a post-translation rule to remove it
```

- For complex matching, AGENT writes regular expressions for you. You do not need to learn them
- It asks for approval before it writes

**You can also add rules manually**

On the `Pre-translation` or `Post-translation` page, add a rule and enter the source text and the replacement.

## 📌 What You Need to Know

- Rules run from top to bottom. Drag them to change the sequence
- You can set each rule to `Case-sensitive`
- The `Hits` column shows which items a rule matches. Check it after you add a rule

## 🧪 Regex Mode

Turn on the `Regular Expression` option of a rule for more flexible replacements. The notes below are a reference for manual editing:

| Syntax | Effect |
|:---|:---|
| `\1` `\2` | Use match groups in the replacement |
| `^` `$` | Match the start and end of the full text |
| `^(.)` -> `[Tom]\1` | Add `[Tom]` at the start of the text |
| `\s{2,}` -> ` ` | Change runs of whitespace to one space |

> 💡 If a rule is not valid, the page shows `Invalid regular expression`

## 🈁 Ruby Text

Some games contain ruby codes such as `\r[漢字,かんじ]` or `[ruby text="かんじ"]`.

- The app does not remove ruby text automatically. It goes to the model together with the base text
- When AGENT translates, it checks what the ruby does: ruby that only shows the reading stays as is, and ruby with a special meaning is translated or merged into the base text
- To remove a kind of ruby before translation, add a regex pre-translation replacement, for example `\\r\[([^,\]]*),[^\]]*\]` -> `\1`

## 💾 Presets

| Operation | Description |
|:---|:---|
| `Save Preset` | Save the current rules as a preset |
| `Import` | Add a preset to the current project |
| `Set as Default Preset` | Load it automatically when you create a project |

Built-in presets:

| Preset | Content |
|:---|:---|
| Pre-translation - `Example` | An example of how to write rules |
| Post-translation - `Common` | Common punctuation and form-of-address corrections |
| Post-translation - `Convert Leading/Trailing Half-Width Quotes to Corner Brackets` | Changes `"` at the start and end of each line to `「」` |

> ⚠️ Some games use half-width quotes `"` in code. Changing them can cause game errors

> 💡 User presets are saved in `userdata/pre_translation_replacement/` and `userdata/post_translation_replacement/` in the app folder

## 📤 Import and Export

- `.json` and `.xlsx` are supported. You can also drag a file onto the page
- Export creates both `.json` and `.xlsx` files
- If duplicate rules are found during import, you can select how to handle them

`.json` supports two formats:

```json
[{ "src": "Senpai", "dst": "Senior", "regex": false, "case_sensitive": false }]
```

```json
{ "Senpai": "Senior" }
```
