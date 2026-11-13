## 🎯 适用范围与核心流程

本页仅说明 **`WOLFRPG`** 引擎游戏的前置准备（解包、Ver3 升级）与引擎特有注意点。

完整五步通用流程（备份 → 建工程 → AGENT 翻译 → 导出覆写 → `@指令 - 修改游戏字体` → 通用排障）见 **[[游戏翻译通用流程与改字指南](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGames)]**。

---

## 🧰 引擎前置准备：是否需要先解包与升级

从 [[WOLFRPG 工具集](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF_RPG)] 下载 `UberWolf_0.6.4.zip` 与 `WOLF_RPG_Editor3_Pro_3.732_ZH.zip`（英文界面可选 `_EN` 版）。

先右击游戏目录的 `Game.exe` → `属性` → `详细信息` 查看 **`文件版本`**：
- 版本号 **以 `3` 开头**：若目录内已有散装 `Data` 文件夹且无 `.wolf` 归档，可直接去建工程；若还有 `.wolf`，先做第 1 步解包后去建工程
- 版本号 **不以 `3` 开头**：需依次完成以下 **第 1 步（解包）** 和 **第 2 步（升级到 Ver3）**

### 1. 解包 `.wolf` 数据（已有 `Data` 且无 `.wolf` 时跳过）

1. 解压并打开 `UberWolf.exe`
2. 把 `Game.exe` 拖到上方按钮上，点击 **`处理/解包`**，等日志显示 `完成`
3. **删掉或移走 `Data.wolf` 等全部 `.wolf` 归档文件**，防止游戏继续读取旧归档

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_01.jpg" alt="UberWolf 解包数据" width="600">

### 2. 升级到 Ver3（仅非 Ver3 游戏需要）

1. 把 `WOLF_RPG_Editor3_Pro` 解压并覆盖到游戏根目录
2. 打开 `EditorPro.exe`，点击 **`执行【转换(数据转换)】`**，弹出确认框时选 **`否`**
3. 转换完成后关闭编辑器，删掉或移走 `Backup_Before_Ver3` 与 `Data\Backup_Before_Ver3`
4. **后续改用 `GamePro.exe` 启动游戏**

<img src="https://raw.githubusercontent.com/wiki/neavo/LinguaGacha/assets/BestPracticeForWOLFRPG_02.jpg" alt="EditorPro 升级引擎" width="600">

---

## 📦 导入与 FAQ

- 创建工程时直接拖入已整理好的 **游戏根目录**（含 `Data` 文件夹）
- `AGENT` 会自动加载 `wolfrpg` 技能并结合通用流程完成翻译、导出与改字
- 仍在使用 `Translator++` 的 `.trans` 文件虽然还能导入，但强烈建议统一使用上述原生流程，整句上下文质量明显更好
