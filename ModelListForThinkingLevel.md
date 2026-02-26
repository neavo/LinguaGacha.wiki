## 概述
- 部分模型同时支持思考模式与普通模式
- 可以在 **接口设置** 中设置 **思考等级** (Thinking Level) 来切换
- 设置不同的思考等级（无/低/中/高）会影响模型的思考行为、响应时间以及 Token 消耗

## 接口设置
在 **模型管理 -> 基础设置** 中，可以找到 `思考等级` 配置项
- **无 (OFF)**: 关闭思考功能，使用标准回复模式
- **低 (LOW)**: 开启思考，分配较少的 Token 预算（如 1024 Tokens），适用于简单逻辑或节省消耗
- **中 (MEDIUM)**: 分配中等 Token 预算（如 1536 Tokens），平衡翻译质量与速度
- **高 (HIGH)**: 分配最大 Token 预算（如 2048 Tokens 或更高），适用于复杂语义理解及生僻题材

## 支持的模型
- 仅支持思考开关的模型
  - GLM 系列
    - `低` `中` `高` - 开
    - `无` - 关
  - Kimi 系列
    - `低` `中` `高` - 开
    - `无` - 关
  - DeepSeek 系列
    - `低` `中` `高` - 开
    - `无` - 关
- 仅支持思考等级的模型
  - Gemini 2.5 Pro / Gemini 3 Pro / Gemini 3.1 Pro
    - `高` - 正常生效
    - `无` `低` `中` - 等同于 `低`
- 完全支持思考开关与思考等级的模型
  - doubao-seed-1.6 / doubao-seed-1.8 / doubao-seed-2.0 系列
  - Gemini 2.5 Flash / Gemini 3 Flash
  - Claude Sonnet 3.7 / Claude Haiku 4.x / Claude Sonnet 4.x / Claude Opus 4.x