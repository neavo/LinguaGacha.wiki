## Preface
- Before reading the advanced tutorial series, please carefully read [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial-‐-EN)] and actually run through the translation process.

## Usage Instructions
- After launching the application for the first time, the `resource\expert_config.json` file will be generated.
- Open it with any text editor, modify the parameter values, and restart the application for the changes to take effect.
- Expert Settings are generally used for application development and debugging. Please modify them with caution. Deleting the configuration file will restore the default settings.

## Parameter Descriptions
- `preceding_lines_threshold`
  - Contextual Reference Line Count Threshold
  - The maximum number of preceding lines that can be included as context for each translation task.
  - Default value is `3`, range is `non-negative integer`.

- `preceding_lines_threshold`
  - Contextual Reference Line Count Threshold
  - The maximum number of preceding lines that can be included as context for each translation task.
  - Default value is `3`, range is `non-negative integer`.

- `preceding_disable_on_local`
  - Disable Contextual Reference on Local Interface
  - Local models have relatively poor performance, and the Contextual Reference feature often has negative effects, so it is disabled by default.
  - Default value is `true`, range is `true` `false`.

- `result_checker_retry_count_threshold`
  - Result Check - Retry Count Reached Threshold
  - Whether to output a list of items where the `Retry Count Reached Threshold` in the result check report.
    - During the translation result check, if a certain number of retries still fail the check, the result from the last attempt will be used.
    - This check report allows you to individually verify if the final value taken is actually correct.
  - Default value is `false`, range is `true` `false`.