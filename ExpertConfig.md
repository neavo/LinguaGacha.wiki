## 前言
- 在阅读进阶教程系列之前，请认真阅读 [[基础教程](https://github.com/neavo/LinguaGacha/wiki/BasicTutorial)]，并实际跑通过翻译流程

## 使用说明
- 在第一次启动应用后，将生成 `resource\expert_config.json` 文件
- 使用任意文本编辑器打开它，修改其中的参数值，重启应用后即可生效
- 专家设置一般用于应用的开发调试，请谨慎修改，删除配置文件即可以还原为默认设置

## 参数说明
- preceding_lines_threshold
  - 参考上文行数阈值
  - 指每个翻译任务最多可携带的参考上文的行数
  - 默认值为 `3`，设置范围为 `非负整数`
- deduplication_in_bilingual
  - 双语输出文件中重复行去重
  - 指在双语输出文件中，如有重复行是否去重
  - 默认值为 `true`，设置范围为 `true` `false`