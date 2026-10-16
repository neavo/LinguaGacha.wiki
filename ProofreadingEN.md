## Preface
- Before you read the advanced tutorials, read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and complete one translation

## Overview
- The `Proofreading` page shows all items of the project in a table. Use it to check, search, and edit translations
- The app checks each translation automatically and marks warnings in the table
- For large amounts of corrections, we recommend AGENT: `Help me review and correct the translation`. The proofreading page is best for spot checks and manual edits

## Automatic Checks
After translation, the app does these checks on the translations:

| Warning | Description |
|:---|:---|
| `Foreign Character Residue` | The translation still contains characters of the source language |
| `Text Preserve Failed` | Preserved code segments are missing or changed in the translation. See [[Text Preserve](https://github.com/neavo/LinguaGacha/wiki/TextPreserveEN)] |
| `Glossary Not Applied` | A glossary term in the source text does not use the glossary translation. See [[Glossary](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN)] |
| `High Similarity` | The translation is too similar to the source text and is possibly not translated |
| `Punctuation Structure Mismatch` | The punctuation structure of the translation is different from the source text |
| `Line Count Mismatch` | The number of lines in the translation is different from the source text |

- Glossary check results are `Glossary Applied`, `Glossary Partially Applied`, or `Glossary Not Applied`
- If warnings remain when you generate the translation, the app recommends an AGENT review first

## Filters
- `Files`: show only the items of specified files
- `Filter`: filter by translation status and warning type
  - Three status groups: `Translated`, `Not Complete`, and `Not Required`
  - `Not Required` includes statuses such as `Excluded`, `Rule Skipped`, `Non-target language`, and `Duplicate Text`
  - You can filter by warning type, or by glossary terms that are not applied
- The search box supports `Regex` mode, and you can set the search scope

## Edit Translations
- Use `Edit this item` in the context menu to edit a translation. Saving changes also updates the translation status
- `Replace All`: replace text in all search results
- Other operations in the context menu, with multiple selection:
  - `Retranslate`: translate the selected items again with the current model
  - `Clear Translation`: select `Clear and Keep Status` or `Clear and Reset Status`
  - `Set Translation Status`: change the status of the selected items manually, for example to translate `Rule Skipped` items
- `Context`: show the item in its source context
- `Raw Data`: show the original content of the item in the source file

## PDF Preview
- For `PDF` files, use `Open preview` on the proofreading page to check the laid-out translation page by page against the original pages
