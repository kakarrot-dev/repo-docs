<div align="center">
  <img src=".github/assets/logo.svg" alt="Repo Docs 标志" width="88" height="88">
  <h1>Repo Docs</h1>
  <p><b>用 Codex 或 Claude Code 找出读者照着 README 操作时会卡在哪一步。</b></p>
  <p><a href="README.md">English</a> · 简体中文</p>
  <a href="skills/repo-docs/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-repo--docs-146c60?style=flat-square" alt="查看 repo-docs 技能说明"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2563a6?style=flat-square" alt="MIT 许可证"></a>
</div>

Repo Docs 是一个对照仓库文件检查文档的技能。你也可以让它写一份上手指南，或把很长的 Issue 讨论整理成明天还能接着做的交接说明。

[安装](#安装) · [首次审查](#首次审查) · [初始化仓库](#初始化仓库) · [更多用法](#还可以怎么用) · [变更日志](Changelog.md)

## 先看一次只读审查

我们给了它一个示例项目的文件清单和 v1 命令行帮助，请它审查 `docs/README.md`。它找到了三处问题。

| 文档里写的内容 | 读者会遇到什么 | 建议改法 |
| --- | --- | --- |
| `build --html` | v1 帮助里的子命令不同 | `render --format html` |
| 徽章指向 `test.yml` | 实际执行检查的是另一个工作流 | 指向 `checks.yml` |
| `[FAQ](docs/faq.md)` | 点开后会去找 `docs/docs/faq.md` | 改为 `[FAQ](faq.md)` |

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

**确认安装成功。** 在刚才的项目里运行 `npx skills list`，全局安装则用 `npx skills list -g`。列表里应该能看到 `repo-docs` 和你选的客户端。

## 首次审查

在有 README 的项目里打开新会话，按客户端选择下面一段，粘贴到对话框里。

**Codex**

```text
$repo-docs 对照仓库检查 README 的安装命令、链接和徽章。
第一次用这个项目的人会卡在哪一步？只审查，不改文件。
```

**Claude Code**

```text
/repo-docs 对照仓库检查 README 的安装命令、链接和徽章。
第一次用这个项目的人会卡在哪一步？只审查，不改文件。
```

审查结果会出现在对话里。最影响上手的问题排在前面，附上改法和未能完成的检查。没发现问题也应该直说。项目文件应保持原样。

<details>
<summary>找不到技能怎么办？</summary>

如果列表里没有对应条目，先核对项目目录、安装范围和客户端参数。如果已经列出，重新打开项目再试。可查阅[安装工具说明](https://github.com/vercel-labs/skills)、[Codex 技能文档](https://developers.openai.com/codex/skills/)或 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)。

</details>

## 初始化仓库

在新项目或已有仓库里，可以让助手直接动手。

```text
$repo-docs 初始化仓库文档，检查新读者打开首页能看到什么，列出还没通过的检查。只在本地修改。
```

每次初始化仓库或完善整仓文档时，**Logo、徽章和 GitHub Topics** 都是[必选验收项](skills/repo-docs/references/repository-checklist.md)。助手会逐个检查根目录下各语言版本 README 的 Logo 和徽章链接，核对仓库当前的 Topics，并逐项说明现状、建议保留或调整的配置及理由。无法读取线上 Topics 时，会标明“未核验”，并根据项目实际功能推荐候选词。只有你明确授权后，助手才会修改 Topics。

助手默认会创建或修复根目录 README、Logo、徽章和 `Changelog.md`，沿用已有标志和变更日志。私有项目的徽章保存在仓库内。只要求审查时保留文件原样，局部修改也只处理指定范围。

## 还可以怎么用

| 想做什么 | 可以这样说 |
| --- | --- |
| 写上手指南 | 只改第一次运行这一节。把前置条件放在命令前，告诉我跑完去哪里找结果。 |
| 审查 GitHub Topics | 对照 README 和能跑通的示例，看看现有标签哪些该保留、哪些建议移除，还缺哪些。说明理由，先别改设置。 |
| 整理图文排版 | 检查图片路径、替代文字和深色模式下的图片。折叠长日志，重要提醒留在操作旁边。 |
| 写发布说明 | 对比两个已发布版本，只写已经发布、用户能感受到的变化。 |
| 做 ADHD 友好的交接 | 把讨论压成一段。说清已确认的结果、下次从哪里继续，以及现在需不需要我回复。 |

## 技能里有什么

[入口文件](skills/repo-docs/SKILL.md) 区分审查、起草和直接修改。具体任务只读取相关指南。

- [文件和目录](skills/repo-docs/references/document-map.md) 包括仓库简介、README、教程、FAQ 和贡献者文档。
- [GitHub Topics](skills/repo-docs/references/github-topics.md) 介绍怎么选读者会搜的词。获得授权后，助手可以更新标签，再核对 GitHub 实际保存的结果。
- [GitHub 排版](skills/repo-docs/references/github-markdown.md) 包括徽章、截图、键帽、代码块、表格和 Mermaid 流程图。
- [文风与交接](skills/repo-docs/references/voice-and-handoffs.md) 包括中英文示例、反馈回复和中断后的接续方式。

发现技能漏掉了问题，可以[提一个 Issue](https://github.com/kakarrot-dev/repo-docs/issues)。给一个小例子就行，写清你问了什么、它怎么回答、你期望看到什么。贴出来之前记得隐去私人信息。

## 致谢

项目参考了 Tw93 的 [Pake](https://github.com/tw93/Pake)、[Mole](https://github.com/tw93/Mole)、[妙言](https://github.com/tw93/MiaoYan)、[Kaku](https://github.com/tw93/Kaku)、[Kami](https://github.com/tw93/Kami) 和 [Waza](https://github.com/tw93/Waza) 的公开文档。关于保持专注、减少记忆负担的建议也参考了 [W3C 认知无障碍指南](https://www.w3.org/TR/coga-usable/)。

## 许可证

[MIT](LICENSE)
