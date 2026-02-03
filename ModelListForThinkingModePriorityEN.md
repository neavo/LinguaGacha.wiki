## Overview
- Some models support both Thinking Mode and Standard Mode simultaneously. You can switch between them by enabling the **Thinking Level** in the **Interface Settings**.
- Setting different thinking levels (OFF/LOW/MEDIUM/HIGH) will affect the model's reasoning behavior, response time, and token consumption.

## Interface Settings
The `Thinking Level` configuration item can be found under **Model Management -> Basic Settings**.
- **OFF**: Disables the thinking feature and uses the standard response mode.
- **LOW**: Enables thinking with a smaller token budget (e.g., 1024 Tokens), suitable for simple logic or saving consumption.
- **MEDIUM**: Assigns a medium token budget (e.g., 1536 Tokens) to balance translation quality and speed.
- **HIGH**: Assigns the maximum token budget (e.g., 2048 Tokens or higher), suitable for complex semantic understanding and rare subjects.

## Supported Models
- Models that only support toggling Thinking Mode:
  - Kimi K2.5 Series
    - `LOW`, `MEDIUM`, `HIGH` - ON
    - `OFF` - OFF
  - GLM 4.5/4.6/4.7 Series
    - `LOW`, `MEDIUM`, `HIGH` - ON
    - `OFF` - OFF
  - DeepSeek v3.1/v3.2 Series
    - `LOW`, `MEDIUM`, `HIGH` - ON
    - `OFF` - OFF
- Models that only support specific thinking levels:
  - Gemini 2.5 Pro / Gemini 3 Pro
    - `LOW`, `MEDIUM`, `HIGH` - Valid
    - `OFF` - Invalid
- Fully supported models:
  - Doubao 1.6 / Doubao 1.8 Series
  - Gemini 2.5 Flash / Gemini 3 Flash
  - Claude Sonnet 3.7 / Claude Haiku 4.x / Claude Sonnet 4.x / Claude Opus 4.x

> [!TIP]
> After enabling Thinking Mode, models typically disable adjustments to generation parameters such as `temperature` automatically to ensure the stability of the reasoning process.