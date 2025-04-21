## Foreword
- Before reading the Advanced Tutorials series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and actually run through the translation process.

## Overview
- Inspect the data in the files generated upon translation completion to perform batch correction of potential translation errors.
- This function allows you to avoid manual find and replace operations in different files, thereby achieving the purpose of quickly correcting translation results.

## Usage Flow
- Copy the translated files and result inspection files to the `Input Folder`.
  - Please ensure that the original file structure of the translated files is maintained.
  - If the filenames of the translated files contain language suffixes such as `.zh`, please manually remove them to ensure filename matching with the correction data.
- Execute `Step 1 - Generate Correction Data`, and the `batch_correction.xlsx` file will be generated in the `Output Folder`.
- Open `批量修正.xlsx`, and based on the `Original Text Column` and `Translated Text Column` data within, correct the text in the `Correction Column`.

> ![01](https://github.com/user-attachments/assets/c3acdce1-ed2e-46ec-991f-7c5484b8edef)

- After completing the corrections, close the `batch_correction.xlsx` file and execute `Step 2 - Inject Correction Data`.
- If executed successfully, the corrected translated files will be generated in the `Output Folder`.

## Precautions
- When performing `Batch Correction` on files such as `Subtitles` and `E-books`, corrected `Bilingual Translated Files` will not be generated.
  - However, you can directly inject the correction data into the `Bilingual Translated Files` by using the `Bilingual Translated Files` as the injection target.