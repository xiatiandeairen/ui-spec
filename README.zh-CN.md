<div align="center">

# ui-spec

**给 Claude Code 和 Codex 用的 UI 调研 skill：去看真实产品，直接给你规格，不用自己琢磨 UI。**

你说要做什么，agent 去打开成熟产品，替你选定合适的做法，<br>
写成开发 agent 拿着就能开工的报告，每个结论旁边都有依据。

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-d97757)](#安装)
[![Codex skill](https://img.shields.io/badge/Codex-skill-412991)](#安装)
[![Covers](https://img.shields.io/badge/covers-app%20%C2%B7%20web%20%C2%B7%20SaaS%20%C2%B7%20desktop%20%C2%B7%20CLI-lightgrey)](#用法)
[![Skill language](https://img.shields.io/badge/skill%20text-Chinese-red)](skills/ui-spec/SKILL.md)
[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue)](#许可证)

[English](README.md) · 简体中文

[快速开始](#快速开始) · [用法](#用法) · [证据规则](#证据规则) · [Skill 正文](skills/ui-spec/SKILL.md)

</div>

<br>

![ui-spec 报告的第一屏：多文件下载的进度该怎么显示、为什么照 Homebrew、哪些结论证据弱、要用户定的两件事](assets/report.png)

<sub>一份真实报告的第一屏，题目取自评测："我的命令行工具要下载好几个大文件，进度显示该怎么做？" agent 写之前实际运行了六个命令行工具。</sub>

## 目录

- [为什么需要 ui-spec](#为什么需要-ui-spec)
- [快速开始](#快速开始)
- [安装](#安装)
- [用法](#用法)
- [你会拿到什么](#你会拿到什么)
- [证据规则](#证据规则)
- [它会运行什么](#它会运行什么)
- [参与开发](#参与开发)
- [许可证](#许可证)

## 为什么需要 ui-spec

做新产品时，你不想把精力花在 UI 上，而成熟产品早把大部分问题解决了。可是问 agent "一般怎么做"，它凭记忆回答，说不出依据在哪，还丢给你三个方案自己挑。

| 问题 | ui-spec 怎么做 |
| --- | --- |
| "业界做法"是凭记忆说的 | 先看到真实界面，再写规格；教程、搜索摘要和模型记忆只当线索 |
| 分不清哪句是事实、哪句是猜的 | 每条规格标证据档，并附截图、运行记录或链接；没看到的写"没看到"，补上的标"推断" |
| 给的是选项，不是答案 | 每处只给一个结论和理由，别家的做法放进证据里 |
| 学了五家，做出来像五个产品 | 每个界面可以各学一家，但颜色、字体、间距、导航和弹窗统一成一套 |
| 调研完没法开工 | 布局、控件、文案、交互和各种状态（空、加载、部分、出错、理想）都写到开发 agent 能直接动手 |

它不回答产品值不值得做、卖多少钱，也不写代码；不照搬别人的标志、插图、文案和品牌外观。

## 快速开始

```sh
git clone https://github.com/xiatiandeairen/ui-spec.git
mkdir -p ~/.claude/skills
ln -s "$PWD/ui-spec/skills/ui-spec" ~/.claude/skills/ui-spec
```

然后在新的 Claude Code 会话里说：

```text
/ui-spec 我要给一个面向开发者的 SaaS 做定价页，该做成什么样？
```

agent 会定好范围、去看真实产品，最后回复结论、哪些没看到、要你定什么，以及报告路径。

## 安装

前置要求：agent 能上网、能截图。其余手段决定证据有多硬：看网站要浏览器，看 app 要模拟器或手机，看命令行工具要终端。缺了哪样，它就退回公开的截图和录屏，并在报告里写明。

```sh
git clone https://github.com/xiatiandeairen/ui-spec.git
mkdir -p ~/.claude/skills ~/.agents/skills
ln -s "$PWD/ui-spec/skills/ui-spec" ~/.claude/skills/ui-spec   # Claude Code
ln -s "$PWD/ui-spec/skills/ui-spec" ~/.agents/skills/ui-spec   # Codex
```

skill 正文（[`SKILL.md`](skills/ui-spec/SKILL.md)）是中文。两边都关掉了隐式调用（`SKILL.md` 的 `disable-model-invocation: true`、[`agents/openai.yaml`](skills/ui-spec/agents/openai.yaml) 的 `allow_implicit_invocation: false`），只在你叫它时运行。

## 用法

只有一个入口 `/ui-spec`，后面用大白话说你要做什么。问题多大，报告就多大。

| 你说（例子） | 会发生什么 |
| --- | --- |
| `/ui-spec 给开发者 SaaS 做定价页` | 选出成熟产品，操作它们的线上页面，写出这一页的规格 |
| `/ui-spec 录音进行中这一页，只参考<某产品>` | 只照这一家；分清"它没有"和"没看到它怎么做"，不引入别家 |
| `/ui-spec 命令行的下载进度该怎么显示` | 实际运行几个命令行工具，在自己这一侧造出失败来看，只回答这一个问题 |
| `/ui-spec …… 中途不用问我` | 按最可能的情况假设，在报告开头写明假设和"换个答案要改哪里" |

有些证据需要你配合才能拿到（装 app、登录、付费、借手机）。它会先做完其余的，再一次问清：要你做什么、能多看到什么、不做会缺什么。

报告放你指定的位置；没指定就放 `${XDG_DATA_HOME:-~/.local/share}/ui-spec/<题目>/`，一个 HTML 文件加截图。

## 你会拿到什么

一份报告，两类读者。你只读第一屏：做成什么样、主要学谁、为什么、哪些结论证据弱、要你定什么。开发 agent 读后面：每个界面放什么和主次顺序、控件、文案、状态、尺寸，以及整个产品统一的一套样式。

![同一份报告的局部：窄窗口下的规格，每条带证据档和依据，下面是 Homebrew 和 rustup 的运行画面](assets/evidence.png)

<sub>取自同一份报告。绿色是实测，橙色是推断；表格下面是规格引用的 Homebrew、rustup 运行画面。</sub>

## 证据规则

| 档 | 是什么 | 能证明什么 |
| --- | --- | --- |
| 实测 | agent 亲手操作运行中的产品 | 布局、交互、状态、流程 |
| 实拍 | 真实的截图和录屏，不论谁发布 | 画面里看得到的部分 |
| 官方 | 帮助文档和平台设计规范 | 它写明的规则和行为 |
| 研究 | 公开的可用性研究 | 一种做法为什么好用，不证明某个产品怎么做 |
| 宣传 | 商店图和官网配图 | 大致布局，可能美化过或已过时 |
| 转述 | 评测、教程、搜索摘要、模型记忆 | 不能单独支撑规格，只指引去哪看 |

- 从运行中的页面或官方规范读出的数值是准确值；从截图量的写"约"。
- 画面看不出的行为（点了之后怎样、出错时怎样），只凭实测、录屏或官方文档下结论。
- 交付前，agent 拿每条规格回头对证据，对不上的改掉或降档。

这些规则是写给 agent 的要求，没有程序强制检查。附上链接就是为了让你能抽查。

## 它会运行什么

ui-spec 不带脚本，agent 用你环境里已有的手段，比如网页搜索、浏览器、模拟器、终端。

- 它会访问公开网页，也可能运行被调研的产品。你的话照常发给你用的 agent，搜索词会发给它用的搜索工具。
- 对别人的产品只看和走流程：不做压力或破坏性操作，不留下影响他人的内容，不提交真实个人信息。
- 它产生的下载、临时安装和进程，用完清掉。
- 报告只留在你的电脑上。里面有别人产品的截图，公开前先想清楚。

## 参与开发

场景评测在 [`evals/evals.json`](evals/evals.json)：每条给出一句输入和预期行为。改 `SKILL.md` 后，在 `evals/files/` 的副本里重跑相关场景，对比改前改后的报告，再抽几个数值回到原产品核对。动手前先读 [`AGENTS.md`](AGENTS.md)。

## 许可证

可任选 [Apache License, Version 2.0](LICENSE-APACHE) 或 [MIT license](LICENSE-MIT)。
