<div align="center">
  <h1>Repo Docs</h1>
  <p><b>让人一看就知道从哪开始，中断后也知道从哪继续。</b></p>
  <p><a href="README.md">English</a> · 简体中文</p>
  <a href="skills/repo-docs/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-repo--docs-146c60?style=flat-square" alt="查看 repo-docs 技能说明"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2563a6?style=flat-square" alt="MIT 许可证"></a>
</div>

Repo Docs 是给 Codex 和 Claude Code 用的文档技能。你可以让它对照仓库检查 README，写一份能跟着做的上手指南，或把很长的 Issue 讨论整理成明天还能接着做的交接说明。

## 先看一次只读审查

我们用一份示例项目的 `docs/README.md` 做了测试。把文档和已发布的命令行帮助、工作流、目录结构对照后，找到了三处问题。

| 文档里写的内容 | 读者会遇到什么 | 建议改法 |
| --- | --- | --- |
| `npx demo build --html` | v1 帮助文档里的命令不同 | `demo render --format html` |
| 徽章指向 `test.yml` | 实际执行检查的是另一个工作流 | 指向 `checks.yml` |
| `[FAQ](docs/faq.md)` | 点开后会去找 `docs/docs/faq.md` | 改为 `[FAQ](faq.md)` |

## 安装

准备好 Node.js 22.20.0 或更高版本和 `npx`，进入想使用这项技能的项目目录，运行下面的命令。

```bash
npx skills add kakarrot-dev/repo-docs --skill repo-docs -a codex
```

使用 Claude Code 时，把 `-a codex` 换成 `-a claude-code`。两个都用就保留两组参数。想让所有项目都能用，再加 `-g`。安装前可以先看[技能原文](skills/repo-docs/SKILL.md)和[安装工具说明](https://github.com/vercel-labs/skills)。

在这个项目里打开新会话，用 Codex 试试这句话。

```text
$repo-docs 第一次用这个项目的人会卡在哪？请对照仓库检查 README 的安装命令、
链接和徽章，先告诉我最影响上手的一处。只审查，不改文件。
```

用 Claude Code 时，把开头换成 `/repo-docs`。这次应该只收到问题和修改建议，文件保持原样。没能验证的命令也应该标明。

## 还可以怎么用

| 想做什么 | 可以这样说 |
| --- | --- |
| 写上手指南 | 只改第一次运行这一节。把前置条件放在命令前，告诉我跑完去哪里找结果。 |
| 整理图文排版 | 检查图片路径、替代文字和深色图标。折叠长日志，重要提醒留在操作旁边。 |
| 写发布说明 | 对比两个已发布版本，写出用户能看到的变化。尚未发布的内容先留在草稿里。 |
| 做 ADHD 友好的交接 | 把讨论压成一段。说清已确认的结果、下次从哪里继续，以及现在需不需要我回复。 |

## 技能里有什么

[入口文件](skills/repo-docs/SKILL.md) 区分审查、起草和直接修改。具体任务只读取相关指南。

- [文件和目录](skills/repo-docs/references/document-map.md) 包括仓库简介、README、教程、FAQ 和贡献者文档。
- [GitHub 排版](skills/repo-docs/references/github-markdown.md) 包括徽章、截图、键帽、代码块、表格和 Mermaid 流程图。
- [文风与交接](skills/repo-docs/references/voice-and-handoffs.md) 包括中英文示例、反馈回复和中断后的接续方式。

## 致谢

项目参考了 Tw93 的 [Pake](https://github.com/tw93/Pake)、[Mole](https://github.com/tw93/Mole)、[妙言](https://github.com/tw93/MiaoYan)、[Kaku](https://github.com/tw93/Kaku)、[Kami](https://github.com/tw93/Kami) 和 [Waza](https://github.com/tw93/Waza) 的公开文档。关于保持专注、减少记忆负担的建议也参考了 [W3C 认知无障碍指南](https://www.w3.org/TR/coga-usable/)。

## 许可证

[MIT](LICENSE)
