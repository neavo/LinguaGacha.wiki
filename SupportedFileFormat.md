## 📦 支持输入总览

`LinguaGacha` 的支持范围分为两类：

- **内置直读直写格式**：可通过 `AGENT`、`工作台` 直接批量翻译或 [命令行模式](https://github.com/neavo/LinguaGacha/wiki/CLIMode) 完成导入、翻译与导出
- **AGENT 专享格式**：由 `AGENT` 自动解包、识别画面或语音，并在翻译完成后封装写回

### 内置直读直写格式

| 类别 | 支持格式 / 对象 | 导入方式与说明 |
| :--- | :--- | :--- |
| **文档与电子书** | `.txt` `.md` `.epub` | 拖入 `AGENT` 或通过 `工作台` → `文件` 导入；`.epub` 保留章节结构与图文排版 |
| **字幕与歌词** | `.ass` `.ssa` `.srt` `.vtt` `.lrc` | 保留时间轴与字幕样式，导出单语与双语字幕 |
| **结构化 JSON** | `.json`（`MTool` / `SExtractor` / `VNTextPatch`） | 自动识别 KV-JSON 与 Message-JSON |
| **原生游戏引擎** | `Godot`（含 `ACTION GAME MAKER`）、`RenPy`（完整游戏目录）、`Tyrano`（`TyranoScript` / `TyranoBuilder`）、`WOLFRPG`、`RPGMAKER`（`XP` / `VX` / `VX Ace` / `MV` / `MZ`） | 直接拖入游戏目录（部分支持 `.exe`）；对应引擎指南：[Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodot) · [RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy) · [Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyrano) · [WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPG) · [RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker) |

### AGENT 专享格式（拖入 `AGENT` 输入框）

| 类别 | 支持格式 / 对象 | 说明与交付 |
| :--- | :--- | :--- |
| **图片与漫画** | 静态图片：`.png` `.jpg` `.jpeg` `.webp` `.bmp` `.avif` 与单帧 `.gif`（支持透明底，不支持多帧动图） | 跨页图集多模态批量识字（支持任意语种互译）、无框噪点滤除、笔画级消字、横竖与倾斜排字、整页视觉复核（WebGPU 加速，无需 CUDA）；交付单语译图与左原右译双拼图，见 [漫画和图片最佳实践](https://github.com/neavo/LinguaGacha/wiki/Image) |
| **音频与视频** | 常见音频（含带封面音频 / ASMR）与视频（动画 / 动态漫画 / 影视等） | 本地 12 语种语音识别（默认自动检测）+ 视频画面文字检测（无需 CUDA），自动规范字幕体例；交付单/双语 `.ass`，纯音频额外生成双语可视化 `.mp4`，见 [音视频最佳实践](https://github.com/neavo/LinguaGacha/wiki/Media) |
| **文档与翻译表** | `.pdf`、`.xlsx`（含 WOLF RPG 导出表）、`Translator++`（`.trans` / `.tpp`）、独立 `.rpy` 脚本或 `game/tl/<lang>/` 目录 | `.pdf` 由 `AGENT` 看图结合版面排版输出译稿 PDF（推荐视觉能力较强的 **`主控模型`**）；`.xlsx` 保留原表结构样式；`Translator++` 与独立 `.rpy` 按原结构写回 |
| **非内置游戏引擎** | `Unity`（含 `Naninovel`）、`吉里吉里`（`Kirikiri` / `KAG` / `TJS`）、`RPG Developer Bakin`、`SRPG Studio`、`LiveMaker`、`Escude`、`RealLive`、`YU-RIS`、`Selene`、`Artemis`、`Bruns` | 先备份干净的游戏副本，直接将完整游戏目录拖入 `AGENT` 即可自动解包、翻译与回写，并自动处理字体、跨代码页编码与免转区兼容补丁；部分引擎导出会附带增量补丁包、字库映射或兼容补丁，按 `AGENT` 交付说明放入游戏目录即可 |
| **其他自定义格式** | 未列出的脚本、资源表或混合数据文件 | 拖入 `AGENT` 输入框，由 `AGENT` 自主调查结构并制定提取与写回方案 |

---

## 📌 使用范围与交付规则

- **游戏内图片与音视频默认不翻译**：处理游戏工程时，游戏目录或封包内的图片、CG、UI 贴图、语音与过场视频默认保留原文件；仅当你在对话中明确指定具体文件或目录时，`AGENT` 才会另行处理
- **双语对照目录按需创建**：仅当本次导出包含双语交付物时才会生成 `{工程名}_译文_双语对照`（如读物/小说类 `.txt`、`.epub`、字幕与歌词、漫画双拼图、音视频双语字幕与音频成片）；游戏文件、游戏随附说明 `.txt`（如 `README` / 更新日志）、`.md`、`.json`、`.pdf`、`.xlsx`、`Translator++` 等单语成果不会生成空目录
- **RenPy 完整目录与独立 `.rpy`**：翻译整部 RenPy 游戏仍推荐直接拖入完整游戏目录或 `.exe`；若仅有单个 `.rpy` 脚本或已有 `game/tl/<lang>/` 翻译目录，也可直接拖入 `AGENT` 处理，见 [RenPy 最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)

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

- `.txt`、`.md` 按段落与换行保留原始排版；仅小说、电子书、文章等独立读物 `.txt` 在 `AGENT` 导出时交付双语对照
- `.epub` 自动识别章节目录与正文写回，保留图文排版
- `.pdf` 由 `AGENT` 结合页面图像翻译，输出还原原页或重排后的单语译稿 PDF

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
