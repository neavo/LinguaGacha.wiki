## 🎯 这一篇做什么

用五步跑通一次高质量翻译：配置模型 → 创建工程并拖入素材 → 交给 `AGENT` 自动推进 → 获取交付成果 → 抽查微调。

---

## 🛠️ 一、配置模型

首次启动已预装 **`DeepSeek`**（默认模型 `deepseek-flash`）作为默认 **`主控模型`**：

1. 打开左侧栏 **`模型管理`**
2. 选择并配置供应商（1 分钟上手见 [DeepSeek](https://github.com/neavo/LinguaGacha/wiki/DeepSeek)；接入 `OpenAI`、`Gemini`、`ChatGPT` 账号或本地模型见 [模型管理](https://github.com/neavo/LinguaGacha/wiki/ModelManagement)）
3. 填入 **`接口密钥`**，点击模型行右侧 **`编辑`** → **`测试模型`**，确认测试通过

> 💡 处理漫画图片或 `PDF` 时推荐为 **`主控模型`** 选用 **`GPT` / `Gemini`** 等强视觉模型；也可在顶部用途槽或 `AGENT` 底栏 **`子模型`** 中为批量翻译、音视频补查与联网搜索单独指定模型。

---

## 📦 二、创建工程并拖入素材

启动应用会自动准备好置顶的 **`未命名`** 临时工程（新建其他工程可点击侧栏 **`创建工程`** 并先选好语言）：

1. 在 **`未命名`** 工程的 `AGENT` 页面，把 **待翻译文件或文件夹** 直接拖进输入框
2. 核对输入框底栏的工程语言按钮（如 `全部->中`）：**`原文语言`** 默认 `全部` 即可（仅需过滤非目标原文时才指定具体语种），确认 **`译文语言`** 无误
3. 输入框会自动预填标准全流程指令（识别并导入内容 → 提取术语 → 翻译全文 → 审校译文 → 导出翻译成果）
4. 按回车发送，自动转存为正式 `.lg` 工程并开始执行（默认保存规则可在 [功能设置](https://github.com/neavo/LinguaGacha/wiki/Settings) 修改）

> 💡 支持同时打开多个工程并行运行；格式范围见 [文件格式支持](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormat)，专类指南见：[漫画与图片](https://github.com/neavo/LinguaGacha/wiki/Image) · [音视频](https://github.com/neavo/LinguaGacha/wiki/Media) · [Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodot) · [RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy) · [Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyrano) · [WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPG) · [RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)。

---

## 🤖 三、交给 `AGENT` 自动推进

发出指令后，`AGENT`（以及按需并行协作的 **`子代理`**）会直接推进识别、提取术语、翻译、审校与导出，无需逐批审批工程写入：

- **仅在关键节点询问**：遇到方向歧义、改写游戏目录前确认备份、多包优先级或付费音视频补查时，弹出**提问卡片**等待选择（5 分钟倒计时到期自动按首项推荐方案继续）
- **放心后台运行**：Windows 与 macOS 关闭窗口时可选 **`最小化`** 到系统托盘继续执行；窗口不在前台时，待确认、完成或异常都会发出系统通知与提示音
- **随时排队或插队**：执行中可继续发消息排队，或点 **`立即发送`** 中断当前轮次立即转向

> 💡 更多会话控制、**`子代理`** 面板查看、顶栏 **`新任务`** 重开会话与技能管理，见 [AGENT 使用指南](https://github.com/neavo/LinguaGacha/wiki/Agent)。

---

## 📤 四、获取翻译成果

标准流程审校收尾后会自动导出；后续改过译文需要重新导出时，点击 `AGENT` 底栏 **`指令`** → **`导出翻译成果`** 即可。

输出目录默认位于 `.lg` 工程文件同级目录（可在 [功能设置](https://github.com/neavo/LinguaGacha/wiki/Settings) 调整）：

| 输出目录 | 内容与生成规则 |
| :--- | :--- |
| **`{工程名}_译文`** | 单语最终交付物（文档、字幕、译图、游戏回写文件等） |
| **`{工程名}_译文_双语对照`** | **按需创建**——仅包含双语交付物时生成（独立读物 `.txt`、`.epub`、字幕歌词、漫画左原右译双拼图、双语 `.ass` 与纯音频双语 `.mp4`）；纯游戏文本或说明 `.txt` 不生成空目录 |

---

## 🔎 五、抽查与进阶

- **定点抽查与微调**：打开右侧 **`工作台`** → [校对](https://github.com/neavo/LinguaGacha/wiki/Proofreading) 筛选警告或修改单条译文；大范围纠偏或局部排版修补直接发给 `AGENT` 处理后重导
- **锁定译名、文风与全局习惯**：专有名词放入 [术语表](https://github.com/neavo/LinguaGacha/wiki/Glossary)，译文语气、称谓与标点写入 [自定义提示词](https://github.com/neavo/LinguaGacha/wiki/CustomPrompt)；跨工程通用的 `AGENT` 角色设定与自定义指令可在左侧栏 **`技能`** 顶部的 **`personality`** 与 **`instruction`** 中配置
- **版本更新保译文**：使用 `AGENT` 底栏 **`指令`** → **`更新文件`** 自动继承旧译文、只补译改动项，见 [常见问题](https://github.com/neavo/LinguaGacha/wiki/FAQ#-游戏或文件更新后能保留已有译文吗)
- **无头自动化与工作台直翻**：脚本批量无人值守运行见 [命令行模式](https://github.com/neavo/LinguaGacha/wiki/CLIMode)；内置格式不经 `AGENT` 直接批量翻译见 [常见问题](https://github.com/neavo/LinguaGacha/wiki/FAQ#-可以不使用-agent-翻译吗)
