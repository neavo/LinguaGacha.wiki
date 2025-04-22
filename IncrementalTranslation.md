## 前言
- 在阅读进阶教程系列之前，请认真阅读 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]，并实际跑通过翻译流程

## 概述
- 在对已完成翻译的文件进行二次翻译时，跳过那些不需要翻译的数据条目
- 主要用于文本内容更新时的补充翻译等场景
- 支持文件格式
  - [RenPy](https://www.renpy.org) 导出游戏文本（.rpy）
  - [MTool](https://mtool.app) 导出游戏文本（.json）
  - [Translator++](https://dreamsavior.net/translator-plusplus) 项目文件（.trans）
  - [Translator++](https://dreamsavior.net/translator-plusplus) 导出游戏文本（.xlsx）
  - [WOLF 官方翻译工具](https://silversecond.booth.pm/items/5151747) 导出游戏文本（.xlsx）

## 使用流程
- 对于 `.rpy` `.xlsx` `.json` 文件
  - 当数据条目不包含 `译文文本` 时 - 翻译
  - 当数据条目包含 `译文文本` 时
    - 但是 `译文文本` 与 `原文文本` 一致时 - 翻译
    - 但是 `译文文本` 与 `原文文本` 不一致时 - 跳过，不翻译

- 对于 `.trans` 文件
  - 当数据条目打上了 `水蓝色 aqua` 标签 - 翻译
  - 当数据条目不包含 `译文文本` ，且没有打上 `红色 red` `蓝色 blue` 标签 - 翻译
  - 其他情况 - 跳过，不翻译