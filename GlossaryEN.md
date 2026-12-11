## 📖 What It Is

The glossary tells the AI: **always translate this name this way**. It is the most basic way to keep translation quality.

Without a glossary, the same character can change across the story:

| | アレイ | アレイさん |
|:---|:---|:---|
| ❌ Chapter 1 | Arei (female) | Ms. Arei |
| ❌ Chapter 5 | Alei (male) | Mr. Alei |
| ✅ With glossary `アレイ -> Arei #Female name` | Arei | Ms. Arei |

## 🚀 How to Make One

**Recommended: let AGENT do it**

On an empty `AGENT` conversation page, click **`Help me extract terminology`**, or simply message `AGENT` to extract terms.

- AGENT extracts names, places, and other proper nouns from the source text, and adds descriptions such as gender
- It asks for approval before it writes, so you can check the result first

**Other ways**

- Ask AGENT to clean up an existing glossary: `Check the glossary for entries that should not be in it`
- Import a glossary file. See `Import and Export` below
- Add terms manually from the source text

## 🔍 How to Review

After AGENT extracts the terms, check the character names and genders first. If something is wrong, tell AGENT:

```text
アレイ is male, update the glossary and review the related translations again
```

**Good entries**

| Original | Translation | Description |
|:--------:|:-----------:|:-----------:|
| ダリヤ | Dahlia | Female name |
| コリウス | Corvus | Name |
| エルギア国 | Ergian Kingdom | Location |

**Entries to change**

| Original | Translation | Problem |
|:--------:|:-----------:|:-------:|
| 春 | Spring | Too common, not a proper noun |
| アルテさん | Ms. Arté | Do not control honorifics with the glossary unless necessary |
| 闇の神のマント | Cloak of Dark God | Compound term, split it |
| そこは、怪我しないように、でしょ | "You should say 'Be careful not to get hurt'" | Do not control full sentences with the glossary |

## 📌 What You Need to Know

- The switch on the page controls whether the glossary is used during translation
- You can set each term to `Case-sensitive`
- The `Hits` column shows how many items contain the term
  - `Query source`: see which items
  - `Query subset relations`: find terms that contain each other, such as `アレイ` and `アレイさん`

## ✅ Check the Result

- After translation, items that did not use the glossary translation are marked `Glossary Not Applied` on the [Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN) page
- Tell AGENT `Help me review and correct the translation` to correct them together

## 💾 Presets

Save frequently used terms as a preset, so that new projects can use them directly.

| Operation | Description |
|:---|:---|
| `Save Preset` | Save the current glossary as a preset |
| `Import` | Add a preset to the current project |
| `Set as Default Preset` | Load it automatically when you create a project |

Built-in presets: `Example`, `Common Menu Text`.

> 💡 User presets are saved in `userdata/glossary/` in the app folder

## 📤 Import and Export

- `.json` and `.xlsx` are supported. You can also drag a file onto the page
- Export creates both `.json` and `.xlsx` files
- If duplicate rules are found during import, you can select how to handle them

`.json` supports two formats:

```json
[{ "src": "アレイ", "dst": "Arei", "info": "Female name" }]
```

```json
{ "アレイ": "Arei" }
```
