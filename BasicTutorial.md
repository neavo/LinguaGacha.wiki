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

支持两种入口，按习惯任选其一：

- **直接拖入 `AGENT` 输入框（推荐，尤其适合图片 / 漫画、音视频、PDF 等）**：在未打开工程的 `AGENT` 页，把目标文件或文件夹直接拖进输入框 → 确认 **`原文语言` / `译文语言`** 与 `.lg` 保存位置 → 应用自动建好工程并填好完整流程草稿
- **点击 `创建工程` 弹窗创建**：在 `AGENT` 点击 **`创建工程`**，拖入要翻译的文件或游戏文件夹（或留空先建空工程），确认语言与保存位置后完成创建

> 💡 不确定当前文件能否直接支持？先看 [[文件格式支持](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormat)]
>
> 💡 翻译 **图片 / 漫画** 见 [[图片（漫画）最佳实践](https://github.com/neavo/LinguaGacha/wiki/Image)]；翻译 **音频 / 视频 / 动态漫画** 见 [[音视频最佳实践](https://github.com/neavo/LinguaGacha/wiki/Media)]；翻译原生游戏工程请对照首页 **最佳实践** 中的对应引擎专页（`Godot` / `RenPy` / `Tyrano` / `WOLFRPG` / `RPGMAKER`）

---

## 🤖 三、交给 AGENT 翻译

创建完成后会自动进入 `AGENT` 对话区：

1. 输入框已预填好标准步骤草稿（含 **提取术语 → 翻译全文 → 审校译文 → 导出翻译成果**），直接按下回车即可按序推进；也可改写为你自己的具体指令
2. 遇到 **需要确认的操作**（如写入规则、改写文件、付费音视频补查）或任务完成时，若窗口不在前台应用会自动发出提醒
3. 运行过程中可以随时发送补充要求进入排队，或点击排队消息的 **`立即发送`** 中断当前轮次立即插队调整方向

> 💡 想系统了解上下文压缩、审批模式、指令按钮、`@` 触发方式和知识库管理，见 [[AGENT 使用指南](https://github.com/neavo/LinguaGacha/wiki/Agent)]

---

## 📤 四、导出翻译成果

默认预填草稿会在审校完成后自动执行导出；若你在校对或微调后需要重新导出，有两种常用方式：

1. 在 `AGENT` 输入框点击 **`指令`** → **`导出翻译成果`**
2. 或直接对 `AGENT` 说 `帮我导出翻译成果`

导出默认生成在工程所在目录（可在 [[功能设置](https://github.com/neavo/LinguaGacha/wiki/Settings)] 中更改）：

- `{工程名}_译文`：最终译文文件（如译文文档、译文图片、译文 `.ass`、回写游戏文件等）
- `{工程名}_译文_双语对照`：原文与译文并排的双语文件（如左原右译双拼图、双语 `.ass`、纯音频烧录双语字幕 `.mp4` 等）

---

## 🔎 五、抽查与进阶

- 若在 [[校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading)] 中发现剩余告警或个别译文不满意，直接发给 `AGENT` 让它批量修正，改完后再次 **`导出翻译成果`** 即可
- 想给特定角色/世界观定死译名，见 [[术语表](https://github.com/neavo/LinguaGacha/wiki/Glossary)]
- 想自动处理版本更新并保留旧译文，见 [[常见问题](https://github.com/neavo/LinguaGacha/wiki/FAQ)]
