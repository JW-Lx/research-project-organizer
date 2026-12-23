# Research Project Organizer｜科研项目管理

`research-project-organizer` 是一个面向 Codex 的 Skill，帮你整理科研项目中的脚本、结果和图表，并根据实际完成的分析编写中文 README。

> 半年后再打开项目，希望还能从一张图找到生成它的脚本和当时用的数据。

写下这个 Skill，纪念 **GPT-6.3 的更新**。在这个黄金时代，愿我们不断学习，慢慢建立属于自己的科研工作流。

## 安装

在已安装 Git 的终端中运行以下命令。

```sh
git clone https://github.com/JW-Lx/research-project-organizer.git "$HOME/.agents/skills/research-project-organizer"
```

在 Codex 中打开项目，输入 `$research-project-organizer` 即可调用。如果列表未更新，重启 Codex 后再试。

## 三种使用场景

以下以公开气象数据为例。

### 1. 整理整个项目

```text
$research-project-organizer 请在副本中整理气象数据分析项目，
用根目录 README 介绍研究框架，为已完成的分析分别编写模块 README。
```

### 2. 开始一项新分析

```text
$research-project-organizer 新建“年均气温比较”模块，先建立脚本、结果、
Figure 和敏感性分析四个目录。等分析完成后，再根据实际脚本和结果写 README。
```

### 3. 追加敏感性分析

```text
$research-project-organizer 在“年均气温比较”下增加一项敏感性分析，
仅保留全年记录完整的气象站。单独保存结果，并在模块 README 中说明差异。
```

项目根目录用一份 `CHANGELOG.md` 记录经确认的重要变更，最终复核时再编写 `SOP.md`。

[根目录模板](assets/root-readme.md) · [模块模板](assets/module-readme.md) · [完整规则](SKILL.md)
