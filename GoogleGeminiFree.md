## 前言
- 在阅读进阶教程系列之前，请认真阅读 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]，并实际跑通过翻译流程

## 综述
- Google 在 [AI Studio](https://aistudio.google.com) 渠道提供稳定免费的 AI 接口，无需绑卡，无任何额外条件
- 其中作为主力的 `Gemini 2.0 Flash` 模型每天可以免费使用 1000 次，大约可以翻译 50-100 万字的文本
- 翻译质量也显著强于本地模型，足以应付轻度使用

## 步骤
- 打开 [AI Studio](https://aistudio.google.com) 页面，登录 Google 账号
- 打开 [API Keys](https://aistudio.google.com/apikey) 页面，点击右上角的 `创建 API 密钥`，并记录下密钥
- 打开 `LinguaGacha\resource\expert_config.json` 文件，将 `rpm_threshold` 的值修改为 `10`
- 打开 `LinguaGacha` 应用，在 `接口管理` 中设置 `密钥` 和 `模型名称`
- 打开 `LinguaGacha` 应用，在 `基础设置` 中设置设置任务长度阈值为 `512`
- 正常使用即可