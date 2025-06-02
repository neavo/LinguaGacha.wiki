## Foreword
- Before reading the Advanced Tutorials series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and actually run through the translation process.

## Overview
- An operation mode that runs directly in the terminal, without requiring GUI support.
- As a part of a workflow, it can be integrated with third-party workflows such as Web services, automation scripts, etc.

## Important Notice
- If you plan to provide services to others by integrating [LinguaGacha](https://github.com/neavo/LinguaGacha), please adhere to the same principles as for general use, namely:
  - For services involving any commercial activities or revenue, please contact the author first to obtain authorization!
  - For services not involving any commercial activities or revenue, please provide attribution in a prominent location on the service page!

## Basic Usage
- Format
```
app.exe --cli [Optional Parameters]
```

- Example
```
app.exe --cli
```
```
app.exe --cli --config .\config.json --input_folder .\input_new --output_folder .\output_new --source_language JA --target_language EN
```

## Optional Parameters
- `--input_folder`
  - Input folder path
  - If not specified, the path from the configuration file will be used.

- `--output_folder`
  - Output folder path
  - If not specified, the path from the configuration file will be used.

- `--source_language`
  - Input language
  - If not specified, the setting from the configuration file will be used.
  - For the valid range of set values, please refer to [BaseLanguage.py#L5](https://github.com/neavo/LinguaGacha/blob/7bbc934d608109692b800a4dea4b81b9adaf8b39/base/BaseLanguage.py#L5)

- `--target_language`
  - Output language
  - If not specified, the setting from the configuration file will be used.
  - For the valid range of set values, please refer to [BaseLanguage.py#L5](https://github.com/neavo/LinguaGacha/blob/7bbc934d608109692b800a4dea4b81b9adaf8b39/base/BaseLanguage.py#L5)

- `--config`
  - Configuration file path
  - If not specified, or if the path is invalid, the default configuration file (i.e., `.\resource\config.json` file) will be used.
  - Please avoid manually writing or modifying the configuration file. Completing the settings and generating the configuration file via the `GUI` is a more robust option.

## Information Interaction
- The progress of the current task will be printed in real-time.
- More accurate progress information can also be obtained by reading the `.\cache\project.json` file in the output folder.