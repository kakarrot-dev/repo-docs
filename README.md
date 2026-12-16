<div align="center">
  <img src=".github/assets/logo.svg" alt="Repo Docs logo" width="88" height="88">
  <h1>Repo Docs</h1>
  <p><b>Use Codex or Claude Code to spot where readers get stuck in your README.</b></p>
  <p>English · <a href="README_CN.md">简体中文</a></p>
  <a href="skills/repo-docs/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-repo--docs-146c60?style=flat-square" alt="Read the repo-docs skill"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2563a6?style=flat-square" alt="MIT license"></a>
</div>

Repo Docs is a skill that checks instructions against the files in your repository. It can also write a quickstart or turn a long issue thread into a handoff someone can resume tomorrow.

[Install](#install) · [First review](#first-review) · [Initialize a repository](#initialize-a-repository) · [Other examples](#other-ways-to-use-it) · [Changelog](Changelog.md)

## What a review catches

We asked for a read-only review of a sample `docs/README.md` and supplied a file list and v1 CLI help. The review caught three issues.

| In the guide | What a reader would hit | Suggested change |
| --- | --- | --- |
| `build --html` | The v1 help uses a different subcommand | `render --format html` |
| A badge for `test.yml` | The checks run in a different workflow | Point the badge to `checks.yml` |
| `[FAQ](docs/faq.md)` | The link resolves to `docs/docs/faq.md` | `[FAQ](faq.md)` |

## Install

You need Git, Node.js 22.20.0 or later, and `npx`. Choose **one** command below. For one project, run it from the project root with `-p`. To use the skill across projects, replace `-p` with `-g`.

**Codex**

```bash
npx skills add kakarrot-dev/repo-docs --skill repo-docs -p -a codex
```

**Claude Code**

```bash
npx skills add kakarrot-dev/repo-docs --skill repo-docs -p -a claude-code
```

<details>
<summary>Install globally for both Codex and Claude Code</summary>

```bash
npx skills add kakarrot-dev/repo-docs --skill repo-docs -g -a codex -a claude-code
```

</details>

**Check the installation.** Run `npx skills list` in the same project or `npx skills list -g` for a global install. Look for `repo-docs` and the agent you chose.

## First review

Open a new session in a project with a README. Paste the prompt for your agent into its chat.

**Codex**

```text
$repo-docs Check the README's install command, links and badges against this repo.
What would stop a first-time user? Review only. Leave files unchanged.
```

**Claude Code**

```text
/repo-docs Check the README's install command, links and badges against this repo.
What would stop a first-time user? Review only. Leave files unchanged.
```

Expect a review in chat with the most important issue first, a suggested fix and any checks the agent could not run. If nothing is wrong, it should say so. Your files should stay unchanged.

<details>
<summary>Can't find the skill?</summary>

If the list shows no entry for your agent, check the project directory, scope and agent flag. If the entry is present, reopen the project in your agent. See the [installer options](https://github.com/vercel-labs/skills), [Codex skills](https://developers.openai.com/codex/skills/) or [Claude Code skills](https://code.claude.com/docs/en/skills).

</details>

## Initialize a repository

In a new or existing project, ask your agent to make the changes.

```text
$repo-docs Initialize the repository documentation. Check what a first-time
reader sees and report any gaps. Keep the changes local.
```

The [acceptance checklist](skills/repo-docs/references/repository-checklist.md) requires **logo, badge and GitHub Topics** checks every time you initialize a repository or refresh its documentation as a whole. The agent checks the logo and badge links in each root README language and the live Topics for each repository. For each item, it reports the current state, what to keep or change and why. If it can't read the live Topics, it marks them unverified and suggests terms based on the project's features. It changes Topics only with your permission.

By default, the agent creates or repairs the root README, logo, badges and `Changelog.md`. Existing marks and changelog names are reused. For private projects, badge images stay in the repository. A review stays read-only, and a small edit stays within the section you named.

## Other ways to use it

| Goal | Ask your agent |
| --- | --- |
| Write a quickstart | Rewrite only the first-run section. Keep the prerequisites visible and show where the output appears. |
| Review GitHub Topics | Check the current topics against the README and working examples. Which would you keep, add or remove, and why? Leave settings unchanged. |
| Improve a visual guide | Check image paths, alt text and dark-mode assets. Put optional logs in a disclosure and keep warnings visible. |
| Write release notes | Compare the two published versions. Describe user-visible changes and keep unreleased work out. |
| Make a handoff ADHD-friendly | Summarize the discussion in one paragraph. Say what is verified, exactly where to resume, and whether anyone needs to reply. |

## Inside the skill

The [entry point](skills/repo-docs/SKILL.md) distinguishes review, draft and edit requests. It loads the relevant guide for the job.

- [Document map](skills/repo-docs/references/document-map.md) covers About, README, guides, FAQs and contributor files.
- [GitHub Topics](skills/repo-docs/references/github-topics.md) explains how to pick search terms. With your permission, the agent can update the topics and verify what GitHub saved.
- [GitHub Markdown](skills/repo-docs/references/github-markdown.md) includes badges, screenshots, keyboard shortcuts, code blocks, tables and Mermaid diagrams.
- [Voice and handoffs](skills/repo-docs/references/voice-and-handoffs.md) includes English and Chinese examples, feedback and interrupted work.

If the skill misses something, [open an issue](https://github.com/kakarrot-dev/repo-docs/issues). A short example of what you asked, what it returned and what you expected is enough. Remove private details first.

## Acknowledgments

Inspired by the public documentation of [Pake](https://github.com/tw93/Pake), [Mole](https://github.com/tw93/Mole), [MiaoYan](https://github.com/tw93/MiaoYan), [Kaku](https://github.com/tw93/Kaku), [Kami](https://github.com/tw93/Kami) and [Waza](https://github.com/tw93/Waza) by Tw93. The guidance on attention and resuming work also draws on [W3C cognitive accessibility patterns](https://www.w3.org/TR/coga-usable/).

## License

[MIT](LICENSE)
