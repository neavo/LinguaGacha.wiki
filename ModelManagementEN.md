## Overview
- Use the `Model Management` page to set up the models for translation and AGENT
- Models are in these categories:

| Category | Description |
|:---|:---|
| `Preset Models` | Preset models that come with the app, for example `DeepSeek`, `OpenAI`, `Anthropic`, `Google`, `ChatGPT`, `SakuraLLM`, and models from other providers |
| `Custom OpenAI Models` | Models compatible with the OpenAI API format |
| `Custom OpenAI Responses Models` | Models compatible with the OpenAI Responses API format |
| `Custom Anthropic Models` | Models compatible with the Anthropic Claude API format |
| `Custom Google Models` | Models compatible with the Google Gemini API format |

- For local models or third-party relay services, use the custom model of the related format

## Quick Setup
- Select a preset model and enter the `API Key` in `Basic Settings`
- In `Model Identifier`, click `Fetch` and select a model from the list
- Click `Test` to make sure that the API works
- For an example, see [[DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN)]

## Sign-in
- Some preset models (for example `ChatGPT`) use an account sign-in instead of an API key
- Click `Click to sign in` and sign in in the default browser. You can also use `Copy link` to open it in another browser

## Basic Settings

| Setting | Description |
|:---|:---|
| `Model Name` | Used only for display in the app |
| `API URL` | Check whether the URL must end with `/v1` |
| `API Key` | You can enter more than one key, one per line. The keys are used in rotation |
| `Model Identifier` | The model that is requested. Click `Fetch` to read the list from the API |
| `Thinking Level` | Sets the thinking behavior of the model. With the default option, no thinking parameter is sent |
| `Speed level` | A fast mode that some providers support. When it is active, it can cost more |

## Task Settings

| Setting | Description |
|:---|:---|
| `Input Token Limit` | The maximum number of input tokens for each translation task |
| `Output Token Limit` | The maximum number of output tokens for each translation task, `0` = automatic |
| `Requests Per Minute Limit (RPM)` | Limits the number of requests per minute for this model, `0` = automatic |
| `Concurrent Task Limit` | Limits the number of tasks that this model runs at the same time, `0` = automatic |

## Advanced Settings

| Setting | Description |
|:---|:---|
| `Context Window` | Applies only to AGENT tasks, `0` = automatic |
| `Maximum Output Length` | Applies only to AGENT tasks, `0` = automatic |
| `top_p` `temperature` | Set with care. Incorrect values can cause bad results or request errors |
| `Custom Request Headers` `Custom Request Body` | JSON format. Set with care |

## Manage Models
- `Duplicate`: copy the current model, for example to compare different settings
- `Reset model`: restore the default settings
- `Delete model`: each category must keep at least one model

## Select a Model
- In the bottom action bar of the `AGENT` page, you can select the `AGENT Model` and the model for batch translation separately. See [[AGENT](https://github.com/neavo/LinguaGacha/wiki/AgentEN)]
