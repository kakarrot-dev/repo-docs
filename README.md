<div align="center">
  <h1>Repo Docs</h1>
  <p><b>Give readers a clear first step and a place to pick up where they left off.</b></p>
  <p>English · <a href="README_CN.md">简体中文</a></p>
  <a href="skills/repo-docs/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-repo--docs-146c60?style=flat-square" alt="Read the repo-docs skill"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2563a6?style=flat-square" alt="MIT license"></a>
</div>

Repo Docs is a skill for Codex and Claude Code. Ask it to review a README against the actual repository, write a quickstart, or turn a long issue thread into a handoff someone can resume tomorrow.

## What a review catches

We tested the skill with a sample `docs/README.md`, a file list and the released CLI's help text. The review caught three issues.

| In the guide | What a reader would hit | Suggested change |
| --- | --- | --- |
| `npx demo build --html` | The v1 help uses a different command | `demo render --format html` |
| A badge for `test.yml` | The checks run in a different workflow | Point the badge to `checks.yml` |
| `[FAQ](docs/faq.md)` | The link resolves to `docs/docs/faq.md` | `[FAQ](faq.md)` |

## Install

From the project where you want to use the skill, run the following with Node.js 22.20.0 or later and `npx`.

```bash
npx skills add kakarrot-dev/repo-docs --skill repo-docs -a codex
```

For Claude Code, replace `-a codex` with `-a claude-code`. To use both, include both flags. Add `-g` only if you want it across projects. You can [inspect the instructions](skills/repo-docs/SKILL.md) or [check the installer options](https://github.com/vercel-labs/skills) first.

Open a new session in that project. In Codex, try this prompt.

```text
$repo-docs Review the README as a first-time user. Check the install command,
links and badges against the repo. Show the biggest blocker first. No edits.
```

In Claude Code, use `/repo-docs` instead of `$repo-docs`. A review should identify obstacles and propose fixes without editing files. If it cannot verify a command, it should say so.

## Other ways to use it

| Goal | Ask your agent |
| --- | --- |
| Write a quickstart | Rewrite only the first-run section. Keep the prerequisites visible and show where the output appears. |
| Improve a visual guide | Check image paths, alt text and dark-mode assets. Put optional logs in a disclosure and keep warnings visible. |
| Write release notes | Compare the two published versions. Describe user-visible changes and keep unreleased work out. |
| Make a handoff ADHD-friendly | Summarize the discussion in one paragraph. Say what is verified, exactly where to resume, and whether anyone needs to reply. |

## Inside the skill

The [entry point](skills/repo-docs/SKILL.md) distinguishes review, draft and edit requests. It loads the relevant guide for the job.

- [Document map](skills/repo-docs/references/document-map.md) covers About, README, guides, FAQs and contributor files.
- [GitHub Markdown](skills/repo-docs/references/github-markdown.md) includes badges, screenshots, keyboard shortcuts, code blocks, tables and Mermaid diagrams.
- [Voice and handoffs](skills/repo-docs/references/voice-and-handoffs.md) includes English and Chinese examples, feedback and interrupted work.

## Acknowledgments

Inspired by the public documentation of [Pake](https://github.com/tw93/Pake), [Mole](https://github.com/tw93/Mole), [MiaoYan](https://github.com/tw93/MiaoYan), [Kaku](https://github.com/tw93/Kaku), [Kami](https://github.com/tw93/Kami) and [Waza](https://github.com/tw93/Waza) by Tw93. The guidance on attention and resuming work also draws on [W3C cognitive accessibility patterns](https://www.w3.org/TR/coga-usable/).

## License

[MIT](LICENSE)
