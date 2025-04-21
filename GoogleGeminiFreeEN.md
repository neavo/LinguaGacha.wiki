## Foreword
- Before reading the Advanced Tutorials series, please carefully read the [[Basic Tutorial](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN)] and actually run through the translation process.

## Overview
- Google provides stable and free AI interfaces through the [AI Studio](https://aistudio.google.com) channel, requiring no credit card binding and no additional conditions.
- The primary model, `Gemini 2.0 Flash`, can be used for free 1000 times per day, capable of translating approximately 500,000 to 1,000,000 characters.
- The translation quality is also significantly stronger than local models, sufficient for light usage.

## Steps
- Open the [AI Studio](https://aistudio.google.com) page and log in with your Google account.
- Open the [API Keys](https://aistudio.google.com/apikey) page, click `Create API Key` in the top right corner, and record the key.
- Open the `LinguaGacha\resource\expert_config.json` file and change the value of `rpm_threshold` to `10`.
- Open the `LinguaGacha` application, and in `API Management`, set the `Key` and `Model Name`.
- Open the `LinguaGacha` application, and in `Basic Settings`, set the task length threshold to `512`.
- You can now use it normally.