## Foreword
- Before reading the advanced tutorial series, please carefully read [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial-‐-EN)] and successfully run through the translation process.

## Usage Instructions
- After the first launch of the application, the `resource\expert_config.json` file will be generated.
- Open it with any text editor, modify the parameter values, and the changes will take effect after restarting the application.
- Expert settings are generally used for application development and debugging. Please modify with caution. Deleting the configuration file will restore the default settings.

## Parameter Description
- `rpm_threshold`
  - Requests per minute threshold
  - The maximum number of requests that can be sent to the API per minute.
  - Primarily used with certain rate-limited APIs, such as [Google Gemini Free Interface](https://github.com/neavo/LinguaGacha/wiki/GoogleGeminiFree).
  - Default value is `0`, setting range is `non-negative integer`, `0` = disabled.

- `preceding_lines_threshold`
  - Reference preceding lines threshold
  - The maximum number of preceding lines that each translation task can carry as reference.
  - Default value is `3`, setting range is `non-negative integer`.

- `preceding_disable_on_local`
  - Disable preceding reference on local interfaces
  - Local models have poorer performance, and the preceding reference feature often has negative effects, so it is disabled by default.
  - Default value is `true`, setting range is `true` `false`.

- `deduplication_in_bilingual`
  - Deduplicate duplicate lines in bilingual output files
  - Whether to deduplicate duplicate lines in bilingual output files.
  - Default value is `true`, setting range is `true` `false`.

- `result_checker_retry_count_threshold`
  - Result Check - Retry count reached threshold
  - Whether to output a list of entries where `Retry count reached threshold` in the result check report.
    - When performing translation result checks, if the check still fails after a certain number of retries, the result from the last attempt will be used.
    - Through this check report, you can individually confirm whether the final value is actually correct.
  - Default value is `false`, setting range is `true` `false`.