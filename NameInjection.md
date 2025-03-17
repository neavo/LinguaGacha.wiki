## 前言
- 在阅读进阶教程系列之前，请认真阅读 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]，并实际跑通过翻译流程

## 概述
- RenPy 和部分 GalGame 游戏的文本中会有独立的角色姓名字段
- 用来说明当前文本的发言人，比如：

```python
# sample.rpy

# game/chapter_5.rpy:729
translate schinese ch5_misty4_1ab51742:

    # "Boy" "I'm s-supposed to be that thing?!" with vpunch
    "Boy" "" with vpunch

    # Character("Some guy") "*Snores."
    Character("Some guy") ""

```
```js
// sample.json

[
    {
        "name": "Ｙ",
        "message": "「撮られまくってるべ」"
    },
    {
        "name": "虎鉄",
        "message": "「ありゃ撮られてるんじゃない。撮らせてんだ」"
    },
]
```

- 考虑到翻译质量，目前在 `LinguaGacha` 的翻译流程中是不翻译这些文本的
- 我们可以通过 `角色姓名注入` 功能在翻译前或者翻译后单独处理这部分文本

## 使用流程
- 将要处理的游戏文本放入 `输入文件夹`，注意，目前只支持以上两种文件格式
- 执行 `第一步 - 提取与翻译`，等待翻译完成后，会在 `输出文件夹` 生成结果文件
- 打开结果文件，你会看到类似于下图的数据：

![QQ截图20250317153726](https://github.com/user-attachments/assets/789e5a8a-36c2-40ac-9cd4-5f2740e470eb)

- 注意【】中的文本，每一行数据中：
  - 左侧【】中的文本即为角色姓名的 `原文`，右侧【】中的文本即为角色姓名的 `译文`
  - 在后续步骤中，会根据数据中 `原文` -> `译文` 的组合，将游戏文本中所有姓名字段中的 `原文` 替换为 `译文`
  - 请检查翻译结果，如有错误，可以手动修正
  - 【】以外的文本无需理会，没有实际作用
- 完成修正后，执行 `第二步 - 整理与注入`，如执行成功，将在 `输出文件夹` 保存注入后的游戏文本

## 注意事项
- 因为替换的范围是所有读取到的文件
- 所以请勿一次性处理多个不同游戏项目，以避免数据相互污染