## Introduction
- Before reading the advanced tutorial series, please read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] carefully and actually run through the translation process.

## Overview
- Retranslates parts of the completed translated text according to the set filtering conditions.
- Mainly used for content updates or error corrections.

## Typical Scenario
- Glossary Error Correction
  - Suppose I have completed the translation of a novel.
  - But when actually reading it, I found that there was an error in the glossary used during translation: `ダリヤ` should actually be `Female` instead of `Male`.
  - Then, I can correct the relevant text through the following steps:
    - Correct the `Glossary`.
    - In the `ReTranslation` function, set the keyword whitelist to `ダリヤ`.
  - The translator will automatically find all texts containing the keyword `ダリヤ` and retranslate them using the new glossary.

## Precautions
- If the file format to be translated is `.md` `.txt` `.ass` `.srt` `.epub` and `KV-JSON`
  - Then you must provide two files, `Original` and `Translated`, and put them in the `src` and `dst` directories of the `Input Folder` respectively.
  - And the two must `strictly correspond one-to-one`, otherwise it will cause `data misalignment` or `failure to perform retranslation`.
- If the file format to be translated is `.rpy` `.xlsx` `.trans` and `Message-JSON`
  - Then you only need to provide the `Translated` file and put it in the `dst` directory of the `Input Folder`.
- The text granularity during partial retranslation is the same as the normal translation process, which is `line`.
  - That is, as long as the current line contains one of the target keywords, it will be retranslated.
