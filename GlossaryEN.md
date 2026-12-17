## 📖 What It Is

**`Glossary`** lives under **`Quality`** in the project workspace (enabled by default). It tells the model **always translate these proper nouns this way**, keeping character names, locations, and terms consistent across long works.

Without a glossary, the same character name can drift between chapters:

| Case | アレイ | アレイさん |
| :--- | :--- | :--- |
| ❌ No glossary (Chapter 1) | Arei (female) | Ms. Arei |
| ❌ No glossary (Chapter 5) | Alei (male) | Mr. Alei |
| ✅ With glossary `アレイ -> Arei #Female name` | Arei | Ms. Arei |

---

## 🚀 How to Build a Glossary

### Recommended: Let `AGENT` Handle It

Click **`Help me extract terminology`** on a blank `AGENT` chat page, or ask `AGENT` directly to extract and write the glossary:

- `AGENT` scans the project source text for character names, places, and other proper nouns, adds notes such as gender, and writes them directly into the project glossary
- To tidy up an existing glossary, tell `AGENT`: `Check the glossary for entries that should not be in it`

### Manual Editing & File Import

- Add, edit, or delete entries directly on the **`Glossary`** page
- Drag a `.json` or `.xlsx` file onto the page to import, or load an existing list from **`Preset`**

---

## 🔍 How to Review & Curate

After `AGENT` finishes extracting terms, focus first on main character **names** and **genders**. If anything needs changing, tell `AGENT` to update the glossary and re-check affected lines together:

```text
アレイ is male. Update the glossary and review the related translations again.
```

### Good Entries

| Source | Translation | Description |
| :--- | :--- | :--- |
| `ダリヤ` | `Dahlia` | Female name |
| `コリウス` | `Corvus` | Name |
| `エルギア国` | `Ergian Kingdom` | Location |

### Entries to Avoid

| Source | Translation | Problem |
| :--- | :--- | :--- |
| `春` | `Spring` | Common word, not a proper noun |
| `アルテさん` | `Ms. Arté` | Avoid locking honorifics into the glossary unless necessary |
| `闇の神のマント` | `Cloak of Dark God` | Compound phrase—split into core terms |
| `そこは、怪我しないように、でしょ` | `"You should say 'Be careful not to get hurt'"` | Never use the glossary to control full sentences |

---

## 📌 Everyday Use & Verification

- **Enable switch**: Controls whether the glossary applies during translation for the current project (enabled by default)
- **Per-entry options**: Each term can toggle **`Case-sensitive`** individually
- **`Hits` column**: Displays how many source items contain the term, with two inspection actions:
  - **`Query source`**: Shows the matching source items
  - **`Query subset relations`**: Finds overlapping terms (such as `アレイ` and `アレイさん`)
- **Proofreading integration**: After translation, lines missing a matching glossary translation are flagged as **`Glossary not applied`** under [Proofreading](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN); tell `AGENT` `Help me review and correct the translation` to fix them in bulk

---

## 💾 Presets & Import / Export

### Preset Management

Save reusable term lists for future projects (built-in presets: `Example`, `Common Menu Text`):

| Action | Description |
| :--- | :--- |
| **`Save Preset`** | Saves the current project glossary as a preset |
| **`Import`** | Adds a saved preset to the current project |
| **`Set as Default Preset`** | Automatically loads this preset in newly created projects |

> 💡 User presets are stored in `userdata/glossary/` inside the app directory.

### Import & Export

- Supports `.json` and `.xlsx` files (drag-and-drop supported); when duplicate entries are found on import, you can choose how to handle them
- Exporting generates both `.json` and `.xlsx` files together

`.json` supports two formats:

```json
[{ "src": "アレイ", "dst": "Arei", "info": "Female name" }]
```

```json
{ "アレイ": "Arei" }
```
