## 🎯 你将完成

把 `WOLF` 引擎游戏翻译成中文，并直接嵌入游戏。完成后游戏可以独立运行，不需要任何翻译工具。

```mermaid
flowchart LR
  A(["准备游戏"]) --> B("T++ 提取文本")
  B --> C("AGENT 翻译")
  C --> D("T++ 嵌入")
  D --> E(["修改字体"])
```

## 🧰 开始前

- 已经跑通过一次 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]
- 一份干净的游戏：没有被 `MTool` 注入过
- 从 [[WOLF 工具集](https://github.com/neavo/LinguaGachaAssets/releases/tag/WOLF)] 下载 `WolfDec.zip` `UberWolf.zip` `WOLF_RPG_Editor.zip` `LGBaseFont.zip`
- 从 [[Translator++](https://github.com/neavo/LinguaGachaAssets/releases/tag/Translator%2B%2B)] 下载 `Translator++.7z`

> ⚠️ 引擎版本 >= 3.595 的游戏暂不支持。查看方法：右击 `Game.exe` 或 `GamePro.exe`，选 `属性` - `详细信息`，看 `文件版本`

## 🚀 步骤

### 1. 解包数据

> 💡 游戏文件夹（含子文件夹）里没有 `.wolf` 文件的话，跳过这一步

1. 把 `WolfDec.zip` 和 `UberWolf.zip` 解压到游戏目录
2. 打开 `UberWolf.exe`，把 `.wolf` 文件拖到上方按钮上，可以一次拖多个
3. 如果失败，把 `.wolf` 文件拖到 `WolfDec.exe` 的图标上
4. 解包完成后，把所有 `.wolf` 文件删除或移到别处

> ✅ 完成后：每个 `.wolf` 都变成了一个同名文件夹，游戏目录里不再有 `.wolf` 文件

### 2. 升级引擎

1. 把 `WOLF_RPG_Editor.zip` 解压到游戏目录，覆盖同名文件
2. 打开 `EditorPro.exe`
3. 如果弹出编码转换提示（如下图），点击左下按钮；没有弹出就直接关闭
4. 把自动生成的 `Backup_Before_Ver3` 等备份文件夹删除或移走

![01 (1)](https://github.com/user-attachments/assets/fb614ca4-eaac-42ba-89a4-f8f3957555bc)

> ✅ 完成后：之后都用 `GamePro.exe` 启动游戏

### 3. 用 T++ 提取文本

1. 解压 `Translator++.7z`，双击 `Translator++.exe`
2. 选择 `创建新的工程` - `Wolf RPG` - `WolfTL`
3. 定位到游戏目录，点击 `Create Project`，等进度条读完后点击 `关闭`
4. 按 `Ctrl + S` 保存，这里假设文件名叫 `TPP.trans`

### 4. 让 AGENT 翻译

1. 在 `工程主页` 用 `TPP.trans` 创建工程
2. 在 `AGENT` 中依次点击：

| 顺序 | 指令 | 作用 |
|:---:|:---|:---|
| ① | `帮我提取术语` | 统一角色、地名、物品的译名 |
| ② | `帮我翻译全文` | 翻译游戏文本 |
| ③ | `帮我审校译文` | 检查错误与代码问题 |

3. 点击 `生成译文`

> ✅ 完成后：`{工程名}_译文` 文件夹里有翻译好的 `TPP.trans`
>
> 💡 `T++` 中打了 `红色 red` `蓝色 blue` 标签的条目不会被翻译

### 5. 用 T++ 嵌入译文

1. 用 `T++` 打开翻译好的 `TPP.trans`
2. 点击左上角的 `导出工程` - `导出到文件夹`，选择游戏根目录
3. 点击 `导出文件`，等进度条读完

### 6. 修改字体

1. 把 `LGBaseFont.zip` 里的 `LGBaseFont.ttf` 解压到游戏根目录
2. 打开 `EditorPro.exe`，进入 `ゲーム設定` - `ゲーム基本設定を開く`
3. 在右上角 `使用フォント` 的四个输入框里都填入 `LGBaseFont`，也可以填 `宋体`
4. 点击确定
5. 用 `GamePro.exe` 启动游戏

> ✅ 完成后：游戏显示中文，并且可以正常运行

## 🆘 遇到问题

游戏里看到的任何问题，都截图丢给 AGENT：

| 问题 | 可以这样说 |
|:---|:---|
| 有文字没翻译 | `这段界面文字没有翻译，截图在这里，帮我找到并翻译它` |
| 游戏报错 | `游戏报错了，截图在这里，帮我找出可能导致问题的译文` |
| 文字变成方块 | `游戏里的文字显示成了方块，截图在这里，帮我看看怎么处理` |

AGENT 修好以后，重新 `生成译文`，再重复步骤 5。

> 💡 文字变成方块，一般是字体没改好，检查一下步骤 6

## ❓ 常见问题

**怎么判断游戏是不是 WOLF？**
- 截一张游戏文件夹的截图问 AGENT：`这是游戏目录，帮我判断是什么引擎，应该看哪个教程`

**翻译后的游戏还需要 LinguaGacha 吗？**
- 不需要，译文已经写进游戏文件了

## 📚 同系列教程

- [高质量翻译 RPGMaker 系列引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMaker)
- [高质量翻译 WOLF 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLF)
- [高质量翻译 RenPy 引擎游戏的最佳实践](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPy)
