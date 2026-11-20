## 📦 支持输入总览

| 类别 | 支持格式 / 对象 | 导入方式与说明 |
| :--- | :--- | :--- |
| **图片与漫画** | 静态光栅图片：`.png` `.jpg` `.jpeg` `.webp` `.bmp` `.avif` 与单帧 `.gif`（支持透明底，不支持多帧动图） | 直接拖入 `AGENT` 输入框（或空工程后拖入），见 [[图片（漫画）最佳实践](https://github.com/neavo/LinguaGacha/wiki/Image)]；产出译文图片与左原右译双语双拼图 |
| **音频与视频** | 常见音频（含带封面音乐 / ASMR）与视频（动画 / 动态漫画 / 影视等） | 直接拖入 `AGENT` 输入框（或空工程后拖入），见 [[音视频最佳实践](https://github.com/neavo/LinguaGacha/wiki/Media)]；产出译文/双语 `.ass` 及音频双语 `.mp4` |
| **文档与电子书** | `.txt` `.md` `.pdf` `.epub` | 文本与 `.epub` 可直接创建工程；`.pdf` 建议直接拖入 `AGENT` 输入框，支持双语译文回看与逐页对照预览 |
| **字幕与歌词** | `.ass` `.ssa` `.lrc` `.srt` `.vtt` | 直接创建工程，保留时间轴与样式 |
| **结构化文本** | `.json`（`MTool` / `SExtractor` / `VNTextPatch`） | 直接创建工程，支持 KV-JSON 与 Message-JSON |
| **原生游戏引擎** | `Godot`（含 `ACTION GAME MAKER`）、`RenPy`、 `Tyrano`、`WOLFRPG`、`RPGMAKER MV/MZ`、`RPGMAKER XP/VX/VX Ace` | 直接拖入游戏目录（部分支持 `.exe`），由原生解析器直读直写；具体步骤见 [[Godot](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodot)] · [[RenPy](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)] · [[Tyrano](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyrano)] · [[WOLFRPG](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPG)] · [[RPGMAKER](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)] |
| **其他未直接列出的文件** | 其他格式脚本、资源表等 | 空工程后拖入 `AGENT` 工作区，由 AGENT 判断提取方案 |

---

## ⚠️ 已淘汰格式（建议改用新流程）

以下格式出于历史兼容仍可识别，但不再推荐新建工程使用：

| 旧格式 | 原用途 | 推荐替代方案 |
| :--- | :--- | :--- |
| `.rpy`（零散脚本） | 旧版 RenPy 单文件导入 | 请直接拖入 **RenPy 游戏目录或 `.exe`**，见 [[RenPy 指南](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)] |
| `.xlsx` | Translator++ 等导出表格 | 改用游戏原生导入或导出为支持的文本 / JSON 格式 |
| `.trans` | Translator++ 工程文件 | `RPGMAKER` / `WOLFRPG` 请改用对应原生导入流程 |

---

## 📝 常见文本与 JSON 格式示例

<details>
<summary>字幕：.srt / .vtt / .ass / .lrc</summary>

```srt
1
00:00:01,000 --> 00:00:03,000
Hello world
```

</details>

<details>
<summary>电子书与文档：.txt / .md / .epub / .pdf</summary>

- `.txt`、`.md` 按段落与换行保留原始排版结构
- `.epub` 自动识别章节目录与正文 HTML 写回，保留图文排版
- `.pdf` 交由 `AGENT` 解析版面，可在 [[校对与预览](https://github.com/neavo/LinguaGacha/wiki/Proofreading)] 中点击 **`打开预览`** 逐页对照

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
