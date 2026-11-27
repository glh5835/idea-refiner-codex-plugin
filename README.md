# Idea Refiner

Idea Refiner 是一个 Codex 插件，帮助你把尚未定型的产品设想、功能构想或方案草案，打磨成可执行方案和可直接交给 Codex 的提示词。

## 安装

在支持插件的 Codex CLI 中运行：

```sh
codex plugin marketplace add glh5835/idea-refiner-codex-plugin
codex plugin add idea-refiner@idea-refiner-codex-plugin
```

安装后开启一个新会话，输入 `$` 打开技能选择器，然后选择 Idea Refiner 提供的技能。它在 Codex 中的注册名是 `idea-refiner:idea-refiner`。也可以直接描述你想打磨的设想。

## 使用示例

> 帮我打磨一个校园失物招领工具的设想。我想先讨论谁会用、用户为什么愿意发布信息，以及第一版要做到什么程度。

插件会先复述目标、关键假设和本次讨论的范围，等你确认后再调研并提出升级版。你明确采纳后，它会整理执行步骤、产出物、验证方式和主要风险，并附上一段可以直接复制到 Codex 新会话的提示词。

工作流定义见 [SKILL.md](plugins/idea-refiner/skills/idea-refiner/SKILL.md)。联网调研使用当前 Codex 会话中可用的搜索工具。
