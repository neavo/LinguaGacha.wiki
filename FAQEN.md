## ❓ How to Update a File and Keep Its Translations

When a game or novel gets an update, source text may be added or changed. To swap in the new file without losing the translations you already have:

1. Open the existing project, click `Add` on the `Workbench`, and choose the new file
2. When `N files with the same name were detected` appears, choose `Replace`
3. When `Use completed translations to fill the imported files` appears, choose `Fill`
4. After the import finishes, click `Start Translation`. Only the entries that could not be filled are translated

> 💡 The new file must have the same name as the old file in the project (case-insensitive) to go through the replace flow

Filling follows these rules:

| Rule | Description |
|:---|:---|
| Context match | Within the same file, if a line and the lines before and after it all have the same source text (including the speaker name) as in the old version, the old translation is reused |
| Text match | When the context does not match, the project's completed translations are searched for an entry with exactly the same source text (including the speaker name). If there are several different translations, the most common one is used |

- Only completed translations are used. Untranslated entries and failed entries are ignored
- A line with even one changed character counts as a new line and is translated again
- Replacing deletes every entry of the old file and rebuilds it from the new file. Old translations that are not filled in are lost, so back up the project file (`.lg`) first
- Choosing `Skip` in step 2 keeps the old file and does not import the same-name new file
- Choosing `Do Not Fill` in step 3 translates the whole new file from scratch
