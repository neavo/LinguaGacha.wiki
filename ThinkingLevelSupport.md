## 概述
- 部分模型同时支持思考模式与普通模式
- 可以在 **接口设置** 中设置 **思考等级** (Thinking Level) 来切换
- 设置不同的思考等级（无/低/中/高）会影响模型的思考行为、响应时间以及 Token 消耗

## 接口设置
- 在 **模型管理 -> 基础设置** 中，可以找到 `思考等级` 配置项
  - **无 (OFF)**: 关闭思考功能，使用标准回复模式
  - **低 (LOW)**: 开启思考，分配较少的 Token 预算，适用于简单逻辑或节省消耗
  - **中 (MEDIUM)**: 分配中等 Token 预算，平衡翻译质量与速度
  - **高 (HIGH)**: 分配更高 Token 预算，适用于复杂语义理解及生僻题材
- 必须正确的设置 **模型标识** 思考等级配置项才能生效

## 支持的模型

| 模型 | `无 (OFF)` | `低 (LOW)` | `中 (MEDIUM)` | `高 (HIGH)` |
| --- | --- | --- | --- | --- |
| GLM 系列 | 关 | 开 | 开 | 开 |
| Kimi K3 | low | low | low | high |
| Kimi 其他模型 | 关 | 开 | 开 | 开 |
| DeepSeek v4 Flash 0731 | 关 | low | low | high |
| DeepSeek 其他模型 | 关 | 开 | 开 | 开 |
| Mimo-v2 系列 | 关 | 开 | 开 | 开 |
| Qwen-3.5 系列 | 关 | 开 | 开 | 开 |
| GPT-5 系列 | none | low | medium | high |
| 豆包系列 | minimal | low | medium | high |
| Gemini 2.5 Pro | 128 Tokens | 384 Tokens | 768 Tokens | 1024 Tokens |
| Gemini 2.5 Flash | 0 Tokens | 384 Tokens | 768 Tokens | 1024 Tokens |
| Gemini 2.5 Flash Lite | 0 Tokens | 512 Tokens | 768 Tokens | 1024 Tokens |
| Gemini 3 Pro | 低 | 低 | 低 | 高 |
| Gemini 3.1 Pro | 低 | 低 | 中 | 高 |
| Gemini 3 Flash / Gemini 3.1 Flash | minimal | low | medium | high |
| Claude Sonnet 3.7 / Claude Haiku 4.x / Claude Sonnet 4.x / Claude Opus 4.x | 关 | 1024 Tokens | 1536 Tokens | 2048 Tokens |
