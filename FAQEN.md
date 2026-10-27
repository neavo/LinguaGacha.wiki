## ❓ How to Update a File and Keep Its Translations

A game or novel got an update. You want the new file, but not to lose existing translations.

### Steps

1. Open the existing project
2. On the `Workbench`, click `Add` and choose the new file
3. When `N files with the same name were detected` appears, choose `Replace`
4. When `Use completed translations to fill the imported files` appears, choose `Fill`
5. Click `Start Translation` to translate the entries that were not filled

> 💡 The old and new files must have the same name to be replaced (case-insensitive)

### How Filling Works

| Rule | When | Result |
|:---|:---|:---|
| Context match | The line and the lines around it are unchanged | Reuse this line's old translation |
| Text match | The context does not match | Reuse an old translation of the same source text |

- Source text comparison includes the speaker name
- If the same text has several translations, the most common one wins
- Only completed translations are used, not untranslated or failed ones
- A line with even one changed character counts as new

### Notes

- Replacing deletes every entry of the old file
- Old translations that are not filled are lost, so back up the `.lg` project file first
- `Skip` in step 3: keeps the old file and does not import the new one
- `Do Not Fill` in step 4: translates the whole new file from scratch
