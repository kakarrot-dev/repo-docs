<div align="center">
  <img src=".github/assets/logo.svg" alt="Repo Docs 标志" width="88" height="88">
  <h1>Repo Docs</h1>
  <p><b>介绍你的项目，拿到根目录规划、仓库简介，以及 README.md 和 AGENTS.md 成稿。</b></p>
  <p><a href="README.md">English</a> · 简体中文</p>
  <a href="skills/repo-docs/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-repo--docs-146c60?style=flat-square" alt="查看 repo-docs 技能说明"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2563a6?style=flat-square" alt="MIT 许可证"></a>
</div>

Repo Docs 是给 Codex 和 Claude Code 用的技能。新项目可以从一句话开始。已有仓库会沿用现有命名，标明哪些路径保留、哪些建议新增或调整。**默认在对话里给出方案，明确要求落地后才写文件。**

[安装](#安装) · [首次规划](#首次规划) · [初始化仓库](#初始化仓库) · [变更日志](Changelog.md)

## 从一句话开始

> 小院日历是我准备给阳台种菜的人做的一套可打印记录表，按月份整理，方便记下播种、浇水和采收。

这个项目的根目录可以这样安排。

```text
小院日历/
├── README.md        填写说明和示例
├── AGENTS.md        表格维护与打印检查
├── sheets/          每月的记录表
├── .github/assets/  Logo 和徽章
└── Changelog.md     表格修订记录
```

**GitHub 简介**可以写成「给阳台种菜的人用的月度记录表，打印出来就能记下每次播种、浇水和采收。」`README.md` 给读者示范如何填写。`AGENTS.md` 提醒助手修改栏目时同步更新填写示例，并在打印预览里检查栏目名称是否显示完整。

## 安装

需要 Git、Node.js 22.20.0 或更高版本，以及 `npx`。下面的命令**选一条**运行。只给当前项目用，就在项目根目录运行并保留 `-p`。想在所有项目里用，把 `-p` 换成 `-g`。

**Codex**

```bash
npx skills add kakarrot-dev/repo-docs --skill repo-docs -p -a codex
```

**Claude Code**

```bash
npx skills add kakarrot-dev/repo-docs --skill repo-docs -p -a claude-code
```

<details>
<summary>同时给 Codex 和 Claude Code 全局安装</summary>

```bash
npx skills add kakarrot-dev/repo-docs --skill repo-docs -g -a codex -a claude-code
```

</details>

**确认安装成功。** 在项目根目录运行 `npx skills list -p`，全局安装则用 `npx skills list -g`。列表里应该能看到 `repo-docs` 和你选的客户端。如果显示 `not linked`，请核对安装路径，并在客户端新建会话，确认能否找到技能。

## 首次规划

打开新会话，把下面的示例换成自己的项目介绍。

**Codex**

```text
$repo-docs 小院日历是一套给阳台种菜的人用的月度记录表，打印后可以记录播种、浇水和采收。
```

**Claude Code**

```text
/repo-docs 小院日历是一套给阳台种菜的人用的月度记录表，打印后可以记录播种、浇水和采收。
```

对话里会依次出现带用途说明的完整根目录树、一句可粘贴到 GitHub About 的简介，以及 `README.md` 和 `AGENTS.md` 两份独立成稿。项目文件保持原样。

<details>
<summary>找不到技能怎么办？</summary>

如果列表里没有对应条目，先核对项目目录、安装范围和客户端参数。如果已经列出，重新打开项目再试。可查阅[安装工具说明](https://github.com/vercel-labs/skills)、[Codex 技能文档](https://developers.openai.com/codex/skills/)或 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)。

</details>

## 初始化仓库

确定方案后，说明要写入哪些文件。例如只想先更新首页，可以这样说。

**Codex**

```text
$repo-docs 按刚才的方案生成 .github/assets/logo.svg，把它放在 README.md 开头并写入正文。其他文件保持原样。
```

**Claude Code**

```text
/repo-docs 按刚才的方案生成 .github/assets/logo.svg，把它放在 README.md 开头并写入正文。其他文件保持原样。
```

每次初始化仓库或完善整仓文档时，**根目录 AGENTS.md、Logo、徽章和 GitHub Topics** 都是[必选验收项](skills/repo-docs/references/repository-checklist.md)。

- **AGENTS.md** 必须列入根目录树。助手会检查现有文件，保留有效约定，按项目实际情况给出[完整成稿](skills/repo-docs/references/document-map.md#root-agentsmd)。即使无需修改，也会给出全文。只有项目介绍时，助手会标明现状未核验，按规划路径给出具体的手工检查方法。
- **Logo、徽章和 Topics** 逐项说明现状、建议和理由。助手会检查各语言版本 README 的 Logo 和徽章链接，核对仓库当前的 Topics。无法读取线上 Topics 时，会标明“未核验”，并根据项目实际功能推荐候选词。只有你明确授权后，助手才会修改 Topics。

已有 Logo 会优先沿用。新 Logo 默认使用 [Claude Cream 设计令牌](https://github.com/kakarrot-dev/claude-cream/blob/main/tokens/tokens.json)，图案取自项目用途。例如 Repo Docs 把目录树画在翻开的书页上。目录规划不会自动移动代码、创建空目录或修改 GitHub 简介。

## 技能里有什么

[入口文件](skills/repo-docs/SKILL.md) 说明如何理解项目、交付方案，以及何时可以写入文件。

- [根目录和首页](skills/repo-docs/references/document-map.md) 说明怎样安排顶层文件、撰写简介和 README。
- [GitHub Topics](skills/repo-docs/references/github-topics.md) 介绍怎么选读者会搜的词。获得授权后，助手可以更新标签，再核对 GitHub 实际保存的结果。
- [GitHub 排版](skills/repo-docs/references/github-markdown.md) 包括徽章、截图、键帽、代码块、表格和 Mermaid 流程图。
- [中英文写作](skills/repo-docs/references/voice-and-handoffs.md) 说明怎样写清操作步骤，保持不同语言版本一致。

发现技能漏掉了问题，可以[提一个 Issue](https://github.com/kakarrot-dev/repo-docs/issues)。给一个小例子就行，写清你问了什么、它怎么回答、你期望看到什么。贴出来之前记得隐去私人信息。

## 致谢

项目参考了 Tw93 的 [Pake](https://github.com/tw93/Pake)、[Mole](https://github.com/tw93/Mole)、[妙言](https://github.com/tw93/MiaoYan)、[Kaku](https://github.com/tw93/Kaku)、[Kami](https://github.com/tw93/Kami) 和 [Waza](https://github.com/tw93/Waza) 的公开文档。关于保持专注、减少记忆负担的建议也参考了 [W3C 认知无障碍指南](https://www.w3.org/TR/coga-usable/)。

## 许可证

[MIT](LICENSE)
