## Preface
- Before reading the advanced tutorial series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] and actually run through the translation process.

## Usage Instructions
- After the first execution of the translation process, the `resource\expert_config.json` file will be generated.
- Open it with any text editor, modify the parameter values within, and restart the application for the changes to take effect.
- Expert settings are generally used for application development and debugging. Please modify them with caution. Deleting the configuration file will restore the default settings.

## Parameter Description
- preceding_lines_threshold
  - Refer to the preceding lines threshold
  - Refers to the maximum number of preceding lines that each translation task can carry for reference. The default value is `3`, and it must be set to a `non-negative integer`.