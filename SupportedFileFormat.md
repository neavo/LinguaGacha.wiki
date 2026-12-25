## 📦 支持格式总览

`LinguaGacha` 支持的所有格式均可通过桌面端 **`AGENT`** 或 [命令行模式](https://github.com/neavo/LinguaGacha/wiki/CLIMode)（无人值守 `AGENT`）一站式完成导入、翻译、审校与导出；按底层处理机制分为两类：

- **内置直读直写格式**：应用原生解析与写回；除了交给 `AGENT`，也支持在 **`工作台`** 中不经 `AGENT` 直接导入、批量翻译与导出
- **`AGENT` 专享格式**：需经 `AGENT` 解包、多模态识图 / 语音识别与专项写回（工作台直接导出会跳过这些资产）

### 内置直读直写格式

| 类别 | 支持格式 / 对象 | 说明与指南 |
| :--- | :--- | :--- |
| **文档与电子书** | `.txt` `.md` `.epub` | 保留段落与章节结构；`.epub` 原样保留图文排版 |
| **字幕与歌词** | `.ass` `.ssa` `.srt` `.vtt` `.lrc` | 保留时间轴与字幕样式，导出单语及双语对照字幕 |
| **结构化 JSON** | `.json`（`MTool` / `SExtractor` / `VNTextPatch`） | 自动识别 KV-JSON 与 Message-JSON |
| **原生游戏引擎** | `Godot`（含 `ACTION GAME MAKER`）、`RenPy`（完整游戏目录）、`Tyrano`（`TyranoScript` / `TyranoBuilder`）、`WOLFRPG`、`RPGMAKER`（`XP` / `VX` / `VX Ace` / `MV` / `MZ`） | 直接拖入游戏目录（部分支持拖入 `.exe`）<br>专项指南：[Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodot) · [RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy) · [Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyrano) · [WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPG) · [RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker) |

### `AGENT` 专享格式

| 类别 | 支持格式 / 对象 | 处理机制与默认交付 |
| :--- | :--- | :--- |
| **图片与漫画** | 静态图片：`.png` `.jpg` `.jpeg` `.webp` `.bmp` `.avif` 与单帧 `.gif`（支持透明底，不含多帧动图） | • 结合整页画面并发识图预译（任意语种互译）、笔画级消字、横竖与倾斜排字、**`子代理`** 并行整册视觉复核（WebGPU 加速，无需 CUDA）<br>• 交付单语译图与左原右译双拼图，见 [漫画和图片最佳实践](https://github.com/neavo/LinguaGacha/wiki/Image) |
| **音频与视频** | 常见音频（含带封面音频 / ASMR）与视频（动画 / 动态漫画 / 影视等） | • 本地 12 语种语音识别（默认自动检测）+ 视频画面文字检测（无需 CUDA），自动规范字幕体例<br>• 交付单 / 双语 `.ass`，纯音频额外生成双语可视化 `.mp4`，见 [音视频最佳实践](https://github.com/neavo/LinguaGacha/wiki/Media) |
| **文档与翻译表** | `.pdf`、`.xlsx`（含 WOLF RPG 导出表）、`Translator++`（`.trans` / `.tpp`）、独立 `.rpy` 脚本或 `game/tl/<lang>/` 目录 | • `.pdf`：结合页面图像并发识图预译，写回后由 **`子代理`** 并行复核含图表、公式等重点版面并输出单语译稿 `PDF`（推荐 `GPT` / `Gemini` 等强视觉模型）<br>• `.xlsx`：保留工作簿结构与样式；`Translator++` 与独立 `.rpy` 按原结构写回 |
| **非内置游戏引擎** | `Unity`（含 `Naninovel`）、`吉里吉里`（`Kirikiri` / `KAG` / `TJS`）、`RPG Developer Bakin`、`SRPG Studio`、`LiveMaker`、`Escude`、`RealLive`、`YU-RIS`、`Selene`、`Artemis`、`Bruns` | • 先备份干净游戏副本，将完整游戏目录交给 `AGENT` 自动解包、翻译与回写<br>• 自动处理字体、跨代码页编码与免转区兼容补丁，按交付说明放入游戏目录即可 |
| **其他自定义格式** | 未列出的脚本、资源表或混合数据文件 | 交给 `AGENT` 自主调查结构并制定提取与写回方案 |

---

## 📌 处理范围与交付约定

- **游戏内图片与音视频默认不翻译**：翻译游戏工程时，目录或封包内的图片、CG、UI 贴图、语音与过场视频默认保持原样；仅在对话中明确指定目标文件时才另行处理
- **双语对照目录按需生成**：
  - 仅当本次导出包含双语成果时才创建 `{工程名}_译文_双语对照`（独立读物 / 小说 `.txt`、`.epub`、字幕歌词、漫画双拼图、音视频双语字幕与音频 `.mp4`）
  - 游戏文件、随附说明 `.txt`（`README` / 更新日志）、`.md`、`.json`、`.pdf`、`.xlsx`、`Translator++` 等单语任务不生成空目录
- **`RenPy` 完整目录与独立 `.rpy`**：整部游戏推荐拖入完整游戏目录或 `.exe`；仅有单个 `.rpy` 脚本或既有 `game/tl/<lang>/` 目录时，可直接拖入 `AGENT` 处理，见 [RenPy 最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)

---

## 📝 常见文本与 JSON 格式示例

<details>
<summary>字幕与歌词：.srt / .vtt / .ass / .ssa / .lrc</summary>

```srt
1
00:00:01,000 --> 00:00:03,000
Hello world
```

</details>

<details>
<summary>文档与电子书：.txt / .md / .epub / .pdf</summary>

- `.txt`、`.md` 按段落与换行保留原始结构；仅小说、文章等独立读物 `.txt` 在 `AGENT` 导出时附带双语对照
- `.epub` 写回章节正文并保留目录与图文排版
- `.pdf` 结合页面图像并发预译，经子代理并行复核重点版面后输出单语译稿 `PDF`

</details>

<details>
<summary>JSON：KV-JSON（MTool / SExtractor）与 Message-JSON（SExtractor / VNTextPatch）</summary>

```json
// KV-JSON: MTool / SExtractor
{
    "原文": "译文",
    "原文 2": "译文 2"
}
```

```json
// Message-JSON: SExtractor / VNTextPatch
[
    { "name": "说话人", "message": "原文" },
    { "name": "说话人", "message": "原文 2" }
]
```

</details>
