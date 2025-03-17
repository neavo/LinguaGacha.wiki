## Introduction
- Before reading the advanced tutorial series, please read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] carefully and actually run through the translation process.

## Overview
- Skips data entries that do not need to be translated when performing a secondary translation of a completed translated file.
- Mainly used for supplementary translation in scenarios such as text content updates.
- Supported file formats
  - `.rpy`
  - `.xlsx`
  - `.trans`
  - `Message-JSON`

## Usage Flow
- For `.rpy` `.xlsx` `Message-JSON` files
  - When the data entry does not contain translated text - Translate
  - When the data entry contains translated text, but the translated text is the same as the original text - Translate
  - When the data entry contains translated text, but the translated text is different from the original text - Skip, do not translate

- For `.trans` files
  - When the data entry is labeled with `aqua` - Translate
  - When the data entry does not contain translated text and is not labeled with `red` `blue` `gold` - Translate
  - Other cases - Skip, do not translate
