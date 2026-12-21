## 🎯 这一篇做什么

完成 **`WOLFRPG`** 引擎游戏的前置解包、Ver3 升级、整句翻译、写回与改字全流程。

---

## 🧰 开始前确认

- 已经跑通过一次 [基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)
- 一份干净的副本游戏：先完整复制一份游戏目录并在副本上操作，不要使用被 `MTool` 注入或已汉化过的游戏
- 如游戏未升级到 Ver3，从 [WOLFRPG 工具集](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF_RPG) 下载 `UberWolf_0.6.4.zip` 和 `WOLF_RPG_Editor3_Pro_3.732_ZH.zip`（英文版可选 `_EN`）

> 🔍 **判断是否需要解包 / 升级**：右击 `Game.exe` → `属性` → `详细信息` 查看 **`文件版本`**：
> - **以 `3` 开头**：若目录里已有散装 `Data` 且没有 `.wolf` 文件，跳过前两步直接从 **第 3 步（拖入游戏）** 开始；若仍有 `.wolf`，只需做 **第 1 步（解包）**
> - **不以 `3` 开头**：按顺序做完 **第 1 步** 和 **第 2 步**

---

## 🚀 完整步骤

### 1. 解包 `.wolf` 数据（已有散装 `Data` 且无 `.wolf` 时跳过）

1. 解压打开 `UberWolf.exe`，把 `Game.exe` 拖到上方按钮并点击 **`处理/解包`**，等日志提示 `完成`
2. **删掉或移走 `Data.wolf` 等全部 `.wolf` 文件**，防止游戏继续读取旧归档

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_01.jpg" alt="解包数据" width="600">

### 2. 升级到 Ver3（仅非 Ver3 游戏需要）

1. 把 `WOLF_RPG_Editor3_Pro` 解压覆盖到游戏根目录
2. 打开 `EditorPro.exe`，点击 **`执行【转换(数据转换)】`**，弹出确认框时选 **`否`**
3. 关闭编辑器后，删除或移走 `Backup_Before_Ver3` 与 `Data\Backup_Before_Ver3`
4. **后续改用 `GamePro.exe` 启动游戏**

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_02.jpg" alt="升级引擎" width="600">

### 3. 拖入游戏开始工程

1. 在启动后的 **`未命名`** 工程（或点击侧栏 **`创建工程`**）的 `AGENT` 对话页中，把整理好的 **游戏根目录** 拖进输入框
2. 核对底部的 **`原文语言`** / **`译文语言`**，按下回车发送，应用会自动保存 `.lg` 工程并开始解析

> 💡 游戏目录内的图片与音视频默认保留原文件，不纳入翻译范围；如需翻译特定图片或媒体，请在对话中明确指定。

### 4. 让 AGENT 翻译与审校

输入框预填流程会按序推进以下阶段：

| 顺序 | 阶段 | 作用 |
| :---: | :--- | :--- |
| ① | `提取术语` | 统一角色名、地名、道具译名（建议提取后核对主要角色名与性别） |
| ② | `翻译全文` | 自动加载 `wolfrpg` 技能并整句翻译游戏文本（自动保护数据库按名引用与资源路径） |
| ③ | `审校译文` | 检查控制符、文本块与常见语法问题 |
| ④ | `导出翻译成果` | 审校完成后自动导出译文目录 |

### 5. 将翻译成果写回游戏

1. 上一步默认会自动完成导出（若后续微调需要重新导出，在 `AGENT` 点击 **`指令`** → **`导出翻译成果`**）
2. 打开 `{工程名}_译文/{游戏目录名}/`
3. 把里面的全部内容复制回游戏目录，覆盖同名文件后即可启动游戏

### 6. 修改游戏字体（如遇方框或缺字）

- **方法一（推荐）**：直接在 `AGENT` 点击 **`指令`** → **`修改游戏字体`**，发送即可自动替换（默认使用应用内置字体与当前工程游戏；也可填入自定义 `.ttf` 路径）
- **方法二（手动）**：可下载 [LGBaseFont_20261221.zip](https://github.com/neavo/LinguaGachaAssets/releases/download/LGBaseFont/LGBaseFont_20261221.zip) 解压出 `LGBaseFont.ttf`（已覆盖中/日/韩/欧美/俄/越/阿/泰等主流语种，也可自备其他 `.ttf`），在左侧栏 **`百宝箱`** → **`修改游戏字体`** 拖入游戏目录与字体应用

---

## 🔧 排障与常见问题

- **报错、漏翻或文字方块**：直接截图发给 `AGENT` 排查，修好后重做 **步骤 5** 并按需补做 **步骤 6**
- **关于 `Translator++`（`.trans` / `.tpp`）与 `.xlsx` 导出表**：现已交由 `AGENT` 专用技能处理（直接拖入 `AGENT` 即可）；但 `WOLFRPG` 仍强烈建议走上面的原生目录流程，以获得完整句子上下文与数据库引用保护
