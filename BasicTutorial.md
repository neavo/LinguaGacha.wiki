## 🎯 这一篇做什么

五步带你跑通一次完整翻译：配置模型 → 创建工程 → 拖入文件 → 交给 AGENT 翻译 → 导出翻译成果。

---

## 🛠️ 一、配置模型

1. 启动 `LinguaGacha`，在左侧栏打开 **`模型管理`**
2. 挑选并配置你使用的服务商（不会选的话可以先看 [[DeepSeek 速配](https://github.com/neavo/LinguaGacha/wiki/DeepSeek)] 或 [[模型管理](https://github.com/neavo/LinguaGacha/wiki/ModelManagement)]）
3. 填入你的 API Key，点击 **`测试模型`** 确认测试通过

> 💡 之后若遇到限流或希望将思考/翻译/音视频能力拆开分配，可在 `AGENT` 输入框顶部点击 **`子模型`** 单独指定

---

## 📦 二、创建工程并导入文件

1. 切换到 **`AGENT`**，点击 **`创建工程`**
2. 设置工程名与 **`原文语言` / `译文语言`**
3. 导入源文件支持两种方式：
   - **选文件建工程**：直接把要翻译的文件或游戏文件夹拖进弹窗后点击 **`创建工程`**
   - **空工程后拖入（推荐音视频、PDF 或多素材混合任务）**：不选任何文件，直接点击 **`创建工程`**；建好后把需要翻译的文件拖入 **`AGENT` 输入框** 即可

> 💡 不确定当前文件能否直接支持？先看 [[文件格式支持](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormat)]
>
> 💡 翻译 **音频 / 视频 / 动态漫画** 或 **完整游戏工程** 时，建议继续对照 [[音频与视频翻译](https://github.com/neavo/LinguaGacha/wiki/Media)] 与 [[游戏翻译通用流程](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGames)]

---

## 🤖 三、交给 AGENT 翻译

创建完成后会自动进入 `AGENT` 对话区：

1. 直接输入你想做的事（例如 `提取术语并翻译全文`、`帮我识别并翻译这段音频`），或按输入框预填建议直接发送
2. 遇到 **需要确认的操作**（如改写文件、清理内容、付费音视频补查）时，`AGENT` 会暂停并等你批准
3. 翻译过程中也可随时打字插话调整风格、人称或术语

> 💡 想系统了解上下文压缩、指令按钮、`@` 触发方式和知识库管理，见 [[AGENT 使用指南](https://github.com/neavo/LinguaGacha/wiki/Agent)]

---

## 📤 四、导出翻译成果

翻译完成后，有两种最常用的导出方式：

1. 在 `AGENT` 输入框点击 **`指令`** → **`导出翻译成果`**
2. 或直接对 `AGENT` 说 `帮我导出翻译成果`

导出默认生成在工程所在目录（可在 [[功能设置](https://github.com/neavo/LinguaGacha/wiki/Settings)] 中更改）：

- `{工程名}_译文`：最终译文文件（如译文文档、译文 `.ass`、回写游戏文件等）
- `{工程名}_译文_双语对照`：原文与译文并排的双语文件（如双语 `.ass`、纯音频烧录双语字幕 `.mp4` 等）

---

## 🔎 五、抽查与进阶

- 若在 [[校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading)] 中发现剩余告警或个别译文不满意，直接发给 `AGENT` 让它批量修正，改完后再次 **`导出翻译成果`** 即可
- 想给特定角色/世界观定死译名，见 [[术语表](https://github.com/neavo/LinguaGacha/wiki/Glossary)]
- 想自动处理版本更新并保留旧译文，见 [[常见问题](https://github.com/neavo/LinguaGacha/wiki/FAQ)]
