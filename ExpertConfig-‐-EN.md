## Preface
- Before reading the advanced tutorial series, please carefully read [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)] and actually run through the translation process.

## Usage Instructions
- After the application is launched for the first time, the `resource\expert_config.json` file will be generated.
- Open it with any text editor, modify the parameter values in it, and restart the application for it to take effect.
- Expert settings are generally used for application development and debugging. Please modify them with caution. Deleting the configuration file can restore the default settings.

## Parameter Description
- preceding_lines_threshold
  - Refer to the lines threshold mentioned above
  - Indicates the maximum number of lines of preceding context that each translation task can carry.
  - The default value is `3`, and it needs to be set to a `non-negative integer`.
- deduplication_in_bilingual
  - Deduplication of repeated lines in bilingual output files
  - Indicates whether to deduplicate repeated lines in bilingual output files.
  - The default value is `true`, and it can be set to `true` or `false`.