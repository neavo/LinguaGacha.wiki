## 🎯 这一篇做什么

五步跑通一次完整翻译：配置模型 → 拖入文件 → 交给 AGENT 翻译 → 获取翻译成果 → 抽查微调。

---

## 🛠️ 一、配置模型

首次启动 `LinguaGacha` 已预装 **`DeepSeek`**（默认模型 `deepseek-flash`）并设为默认 **`主控模型`**：

1. 打开左侧栏 **`模型管理`**
2. 挑选并配置服务商（新手直接看 [DeepSeek 速配](https://github.com/neavo/LinguaGacha/wiki/DeepSeek)，需要其他服务商或本地模型见 [模型管理](https://github.com/neavo/LinguaGacha/wiki/ModelManagement)）
3. 填入 **`接口密钥`**，在模型行点击 **`编辑`** → **`测试模型`** 确认测试通过

> 💡 之后若希望把规划、批量翻译、音视频识别或联网搜索拆给不同模型，可在 **`模型管理`** 顶部用途槽或 `AGENT` 输入底栏的 **`子模型`** 中分别指定。

---

## 📦 二、拖入文件并自动建项

应用启动时（或点击侧栏 **`工程`** 旁的 **`创建工程`**）会自动准备好一个 **`未命名`** 临时工程，无需先走繁琐的建项向导：

1. 在 **`未命名`** 工程的 `AGENT` 对话页中，直接把 **待翻译的文件或文件夹** 拖入输入框
2. 核对输入框底部的工程语言按钮（如 `日->中`），确认 **`原文语言`** 与 **`译文语言`**
3. 输入框已自动预填标准流程草稿（识别并导入可翻译内容 → 提取术语 → 翻译全文 → 审校译文 → 导出翻译成果）
4. 按下回车发送时，应用会自动将 **`未命名`** 工程按默认名称转存为正式 `.lg` 工程（保存位置可在 [功能设置](https://github.com/neavo/LinguaGacha/wiki/Settings) 中改为固定目录或源文件同目录）

> 💡 支持同时打开多个工程并行处理；侧栏可随时切换工程、重命名工程或拖入已有 `.lg` 文件重新打开。
>
> 💡 不确定文件能否直接支持？先看 [文件格式支持](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormat)。
>
> 💡 专类素材建议对照对应最佳实践：[漫画与图片](https://github.com/neavo/LinguaGacha/wiki/Image) · [音视频](https://github.com/neavo/LinguaGacha/wiki/Media) · [Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodot) · [RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy) · [Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyrano) · [WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPG) · [RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)。

---

## 🤖 三、交给 AGENT 自动推进

发送后，`AGENT` 会按顺序推进识别、提取术语、翻译、审校与导出：

- **需要确认时会停下**：涉及写入工程数据、关键选择或付费音视频补查前，对话区会弹出决策卡片等待确认（带 5 分钟倒计时，未操作时按默认选项推进）
- **后台也能放心挂机**：Windows 与 macOS 关闭主窗口可选择 **`最小化`** 到系统托盘继续运行；待确认或任务结束时，窗口不在前台会自动发出系统通知与提示音
- **随时插话调整**：运行过程中发送的新消息会自动排队，也可点击 **`立即发送`** 中断当前轮次立即改向

> 💡 想了解多工程并行、独立模型绑定、回合定位、审批模式与技能管理，见 [AGENT 使用指南](https://github.com/neavo/LinguaGacha/wiki/Agent)。

---

## 📤 四、获取翻译成果

默认预填流程会在审校完成后自动导出。若后续在 `校对` 中微调过译文，可随时重新导出：

- 在 `AGENT` 输入框点击 **`指令`** → **`导出翻译成果`**（或直接说 `帮我导出翻译成果`）

导出目录默认生成在 `.lg` 工程同级目录（可在 [功能设置](https://github.com/neavo/LinguaGacha/wiki/Settings) 中更改）：

| 输出目录 | 内容说明 |
| :--- | :--- |
| **`{工程名}_译文`** | 最终单语译文（文档、字幕、译文图片、回写游戏文件等） |
| **`{工程名}_译文_双语对照`** | **按需创建**——仅当存在双语交付物时生成（如小说/读物类 `.txt`、`.epub`、字幕、漫画左原右译双拼图、双语 `.ass` 与纯音频双语 `.mp4`）；纯游戏文本、说明文档 `.txt` 等单语场景不会生成空目录 |

---

## 🔎 五、抽查与进阶

- **定点检查与微调**：打开工作区 **`工作台`** → **`校对`** 查看警告与条目，大范围修正直接让 `AGENT` 处理，改完重新导出即可，见 [校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading)
- **固定人名与文风**：专有名词写入 [术语表](https://github.com/neavo/LinguaGacha/wiki/Glossary)，语气和文风写入 [自定义提示词](https://github.com/neavo/LinguaGacha/wiki/CustomPrompt)
- **游戏或作品出新版了**：直接在原工程用 `AGENT` 的 **`更新文件`** 保留旧译文并补译新增内容，见 [常见问题](https://github.com/neavo/LinguaGacha/wiki/FAQ)
- **不使用 `AGENT` 直接批量翻译**：内置格式也可在 **`工作台`** 或命令行直接翻译，见 [常见问题](https://github.com/neavo/LinguaGacha/wiki/FAQ#-可以不使用-agent-翻译吗)
