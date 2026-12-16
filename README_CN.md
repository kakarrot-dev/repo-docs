<div align="center">
  <img src=".github/assets/logo.svg" alt="RepoPress 标志" width="88" height="88">
  <h1>RepoPress</h1>
  <p><b>适用于 Codex 和 Claude Code 的仓库规划与文档编写技能</b></p>
  <p><a href="README.md">English</a> · 简体中文</p>
  <a href="skills/repopress/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-repopress-146c60?style=flat-square" alt="查看 repopress 技能说明"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2563a6?style=flat-square" alt="MIT 许可证"></a>
</div>

RepoPress 根据新项目介绍或已有仓库内容规划根目录，起草 GitHub 简介、`README.md` 和 `AGENTS.md`。**默认在对话中返回方案和草稿，只写入用户明确指定的文件。**

[安装](#安装) · [首次规划](#首次规划) · [初始化仓库](#初始化仓库) · [变更日志](Changelog.md)

## 安装

从 `kakarrot-dev/repopress` 安装 RepoPress。需要 Git、Node.js 22.20.0 或更高版本，以及 `npx`。下面的命令**选一条**运行。只给当前项目用，就在项目根目录运行并保留 `-p`。想在所有项目里用，把 `-p` 换成 `-g`。

**Codex**

```bash
npx skills add kakarrot-dev/repopress --skill repopress -p -a codex
```

**Claude Code**

```bash
npx skills add kakarrot-dev/repopress --skill repopress -p -a claude-code
```

<details>
<summary>同时给 Codex 和 Claude Code 全局安装</summary>

```bash
npx skills add kakarrot-dev/repopress --skill repopress -g -a codex -a claude-code
```

</details>

**确认安装成功。** 在项目根目录运行 `npx skills list -p`，全局安装则用 `npx skills list -g`。列表里应该能看到 `repopress` 和你选的客户端。如果显示 `not linked`，请核对安装路径，并在客户端新建会话，确认能否找到技能。

如果之前用旧名安装过，请在相同范围内安装 RepoPress，并把保存的提示词改为下方的新命令。

## 首次规划

在 Codex 中用 `$repopress` 调用技能，在 Claude Code 中用 `/repopress`。新项目只需说明用途和使用对象。处理已有项目时，在仓库根目录打开新会话，RepoPress 会读取现有文件并核对项目约定。

完整规划包含四项内容。

- **根目录树**列出每个顶层文件和目录的用途，区分现有路径和建议新增或移动的路径。
- **GitHub About 简介**用一句话说明项目用途。
- **`README.md` 草稿**说明项目功能、使用步骤和预期结果。
- **`AGENTS.md` 草稿**说明 Agent 可以修改哪些文件、需要遵守哪些约定，以及如何验证改动。

<details>
<summary>找不到技能怎么办？</summary>

如果列表里没有对应条目，先核对项目目录、安装范围和客户端参数。如果已经列出，重新打开项目再试。可查阅[安装工具说明](https://github.com/vercel-labs/skills)、[Codex 技能文档](https://developers.openai.com/codex/skills/)或 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)。

</details>

## 初始化仓库

确认方案后，指定要创建或更新的文件。Agent 只写入指定文件。目录规划不会自动移动代码或创建空目录。修改 GitHub 简介或 Topics 需要单独授权。

每次初始化仓库或完善整仓文档时，**根目录 AGENTS.md、Logo、徽章和 GitHub Topics** 都是[必选验收项](skills/repopress/references/repository-checklist.md)。

- **AGENTS.md** 必须列入根目录树。助手会检查现有文件，保留有效约定，按项目实际情况给出[完整成稿](skills/repopress/references/document-map.md#root-agentsmd)。即使无需修改，也会给出全文。只有项目介绍时，助手会标明现状未核验，按规划路径给出具体的手工检查方法。
- **Logo 和徽章** 按 README 的语言版本分别检查图片和链接。优先沿用已有 Logo，新 Logo 默认使用 [Inkshade 配色](https://github.com/kakarrot-dev/inkshade/blob/main/tokens/tokens.json)。
- **GitHub Topics** 根据项目功能核对线上标签，逐项说明建议和理由。无法读取线上标签时，标明“未核验”并列出候选词。

## 技能里有什么

[入口文件](skills/repopress/SKILL.md) 说明如何理解项目、交付方案，以及何时可以写入文件。

- [根目录和首页](skills/repopress/references/document-map.md) 说明怎样安排顶层文件、撰写简介和 README。
- [GitHub Topics](skills/repopress/references/github-topics.md) 介绍怎么选读者会搜的词。获得授权后，助手可以更新标签，再核对 GitHub 实际保存的结果。
- [GitHub 排版](skills/repopress/references/github-markdown.md) 包括徽章、截图、键帽、代码块、表格和 Mermaid 流程图。
- [中英文写作](skills/repopress/references/voice-and-handoffs.md) 说明怎样写清操作步骤，保持不同语言版本一致。

可通过 [GitHub Issues](https://github.com/kakarrot-dev/repopress/issues) 反馈问题。请说明请求内容、实际结果和预期结果，提交前移除私人信息。

## 致谢

项目参考了 Tw93 的 [Pake](https://github.com/tw93/Pake)、[Mole](https://github.com/tw93/Mole)、[妙言](https://github.com/tw93/MiaoYan)、[Kaku](https://github.com/tw93/Kaku)、[Kami](https://github.com/tw93/Kami) 和 [Waza](https://github.com/tw93/Waza) 的公开文档。关于保持专注、减少记忆负担的建议也参考了 [W3C 认知无障碍指南](https://www.w3.org/TR/coga-usable/)。

## 许可证

[MIT](LICENSE)
