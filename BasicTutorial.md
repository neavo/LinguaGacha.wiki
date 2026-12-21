## 🎯 这一篇做什么

用五步完成一次完整翻译：配置模型 → 创建工程并拖入素材 → 交给 `AGENT` 推进 → 获取翻译成果 → 抽查微调。

---

## 🛠️ 一、配置模型

首次启动 `LinguaGacha` 已预装 **`DeepSeek`**（默认模型 `deepseek-flash`）并设为默认 **`主控模型`**：

1. 打开左侧栏 **`模型管理`**
2. 挑选并配置服务商（新手速配见 [DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeek)，其他服务商、账号登录或本地模型见 [模型管理](https://github.com/neavo/LinguaGacha/wiki/ModelManagement)）
3. 填入 **`接口密钥`**，在模型行点击 **`编辑`** → **`测试模型`**，确认返回测试成功即可

> 💡 后续若想把批量翻译、音视频补查或联网搜索拆给其他模型，可在 **`模型管理`** 顶部用途槽或 `AGENT` 输入底栏的 **`子模型`** 中分别指定。

---

## 📦 二、创建工程并拖入素材

应用首次启动时会自动打开一个 **`未命名`** 临时工程；日常新建工程可点击左侧栏 **`工程`** 旁的 **`创建工程`**，先在弹窗中选好 **`原文语言`** 与 **`译文语言`** 再进入新的 **`未命名`** 工程：

1. 在 **`未命名`** 工程的 `AGENT` 对话页中，将 **待翻译的文件或文件夹** 直接拖入输入框
2. 核对输入框底部的工程语言按钮（如 `全部->中`），确认 **`原文语言`**（默认 `全部`，仅在需要过滤非目标原文时指定）与 **`译文语言`** 无误
3. 输入框已自动预填完整流程草稿（识别并导入可翻译内容 → 提取术语 → 翻译全文 → 审校译文 → 导出翻译成果）
4. 按下回车发送，应用会自动将 **`未命名`** 工程转存为正式 `.lg` 工程并开始执行（默认保存规则可在 [功能设置](https://github.com/neavo/LinguaGacha/wiki/Settings) 中改为固定目录或源文件同目录）

> 💡 应用支持同时打开多个工程并行处理；侧栏可随时切换工程、改名，或直接拖入已有 `.lg` 文件重新打开。
>
> 💡 想确认目标文件如何支持，见 [文件格式支持](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormat)。
>
> 💡 专类素材建议结合对应指南：[漫画与图片](https://github.com/neavo/LinguaGacha/wiki/Image) · [音视频](https://github.com/neavo/LinguaGacha/wiki/Media) · [Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodot) · [RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy) · [Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyrano) · [WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPG) · [RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)。

---

## 🤖 三、交给 `AGENT` 自动推进

消息发出后，`AGENT` 会直接按序推进识别、提取术语、翻译、审校与导出，全程无需你逐批审批工程写入：

- **仅在关键节点停下询问**：遇到方向歧义、改写游戏目录前的备份确认、多包优先级或付费音视频补查等重要决策时，对话区会弹出**提问卡片**等待选择（附带 5 分钟倒计时，未操作时按默认选项继续）
- **放心后台挂机**：Windows 与 macOS 关闭主窗口时可选择 **`最小化`** 到系统托盘继续执行；窗口不在前台时，任一工程需要确认、完成或出错都会发出系统通知与提示音
- **随时插话改向**：运行过程中可继续发送消息排队，或点击 **`立即发送`** 中断当前轮次立刻转向

> 💡 更多对话技巧、顶栏 **`新任务`** 重开会话、工程独立绑模与技能管理，见 [AGENT 使用指南](https://github.com/neavo/LinguaGacha/wiki/Agent)。

---

## 📤 四、获取翻译成果

默认预填流程会在审校通过后自动导出译文；之后在 `校对` 中手动改过译文，随时可以重新导出：

- 在 `AGENT` 输入底栏点击 **`指令`** → **`导出翻译成果`**（或直接说 `导出翻译成果`）

导出目录默认生成在 `.lg` 工程同级目录（可在 [功能设置](https://github.com/neavo/LinguaGacha/wiki/Settings) 更改）：

| 输出目录 | 内容与生成规则 |
| :--- | :--- |
| **`{工程名}_译文`** | 最终单语交付物（文档、字幕、译文图片、可写回的游戏文件等） |
| **`{工程名}_译文_双语对照`** | **按需创建**——仅当本次包含双语成果时生成（如小说/读物 `.txt`、`.epub`、字幕与歌词、漫画左原右译双拼图、双语 `.ass` 与纯音频双语 `.mp4`）；纯游戏文本、说明文档 `.txt` 等单语任务不会生成空目录 |

---

## 🔎 五、抽查与进阶

- **定点检查与微调**：打开工作区 **`工作台`** → **`校对`** 查看警告、按条件筛选或编辑单条译文；大范围纠偏直接交由 `AGENT` 处理，改完重新导出即可，见 [校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading)
- **固定译名与文风**：专有名词写入 [术语表](https://github.com/neavo/LinguaGacha/wiki/Glossary)，文风、称谓与标点要求写入 [自定义提示词](https://github.com/neavo/LinguaGacha/wiki/CustomPrompt)
- **作品或游戏更新了**：在原工程中使用 `AGENT` 的 **`更新文件`** 继承已有译文、只补译新增或变动内容，见 [常见问题](https://github.com/neavo/LinguaGacha/wiki/FAQ#-游戏或文件更新后能保留已有译文吗)
- **不经 `AGENT` 直接批量翻译**：内置直读直写格式也可在 **`工作台`** 或命令行直接完成翻译，见 [常见问题](https://github.com/neavo/LinguaGacha/wiki/FAQ#-可以不使用-agent-翻译吗)
