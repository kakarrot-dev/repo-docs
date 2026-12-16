<div align="center">
  <img src=".github/assets/logo.svg" alt="Repo Docs logo" width="88" height="88">
  <h1>Repo Docs</h1>
  <p><b>Describe your project to get a root layout, a GitHub description and complete drafts of README.md and AGENTS.md.</b></p>
  <p>English · <a href="README_CN.md">简体中文</a></p>
  <a href="skills/repo-docs/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-repo--docs-146c60?style=flat-square" alt="Read the repo-docs skill"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2563a6?style=flat-square" alt="MIT license"></a>
</div>

Repo Docs is a skill for Codex and Claude Code. Start with one sentence about a new project or open an existing repository. The plan keeps existing names and identifies proposed additions and moves. **You get the drafts in chat. The skill writes files only when you explicitly ask.**

[Install](#install) · [First plan](#first-plan) · [Initialize a repository](#initialize-a-repository) · [Changelog](Changelog.md)

## Start with one sentence

> I'm planning a set of printable monthly sheets called Balcony Calendar so balcony gardeners can keep track of sowing, watering and harvests.

Here's one possible layout for that project.

```text
balcony-calendar/
├── README.md        Sample entry
├── AGENTS.md        Sheet checks
├── sheets/          Monthly sheets
├── .github/assets/  Logo and badges
└── Changelog.md     Sheet revisions
```

The **GitHub description** could read “Printable monthly sheets for balcony gardeners to track sowing, watering and harvests.” The README shows readers a completed entry. `AGENTS.md` tells agents editing the sheets to update the example when a field changes and check for clipped labels in print preview.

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

**Check the installation.** Run `npx skills list -p` from the project root or `npx skills list -g` for a global install. Look for `repo-docs` and the agent you chose. If you see `not linked`, check the installation path and see if your agent can find the skill in a new session.

## First plan

Open a new session and replace the example with a description of your project.

**Codex**

```text
$repo-docs Balcony Calendar is a set of printable monthly sheets for balcony
gardeners to track sowing, watering and harvests.
```

**Claude Code**

```text
/repo-docs Balcony Calendar is a set of printable monthly sheets for balcony
gardeners to track sowing, watering and harvests.
```

Expect a complete tree explaining every top-level entry, a one-sentence description for GitHub About and separate, ready-to-paste drafts of `README.md` and `AGENTS.md` in chat. Your files stay unchanged.

<details>
<summary>Can't find the skill?</summary>

If the list shows no entry for your agent, check the project directory, scope and agent flag. If the entry is present, reopen the project in your agent. See the [installer options](https://github.com/vercel-labs/skills), [Codex skills](https://developers.openai.com/codex/skills/) or [Claude Code skills](https://code.claude.com/docs/en/skills).

</details>

## Initialize a repository

Once you like the plan, name the files you want the agent to write. For example, you can start with the homepage.

**Codex**

```text
$repo-docs Apply the plan by creating .github/assets/logo.svg and writing
README.md with the logo at the top. Leave all other files unchanged.
```

**Claude Code**

```text
/repo-docs Apply the plan by creating .github/assets/logo.svg and writing
README.md with the logo at the top. Leave all other files unchanged.
```

The [acceptance checklist](skills/repo-docs/references/repository-checklist.md) requires **root AGENTS.md, logo, badge and GitHub Topics** checks every time you initialize a repository or refresh its documentation as a whole.

- **AGENTS.md** appears in the root tree. The agent checks the existing file, preserves valid rules and returns a [complete project-specific draft](skills/repo-docs/references/document-map.md#root-agentsmd), even if nothing needs changing. With only a project brief, it marks the current file unverified and gives concrete manual checks for the proposed layout.
- **Logo, badges and Topics** each get a status, a recommendation and a reason. The agent checks the logo and badge links in each root README language and the live Topics for each repository. If it can't read the live Topics, it marks them unverified and suggests terms based on the project's features. It changes Topics only with your permission.

The agent reuses existing logos. For a new mark it uses [Claude Cream design tokens](https://github.com/kakarrot-dev/claude-cream/blob/main/tokens/tokens.json) by default and chooses a symbol that reflects the project's purpose. The Repo Docs logo shows a directory tree on an open book. Planning the layout leaves code, directories and the live GitHub description untouched.

## Inside the skill

The [entry point](skills/repo-docs/SKILL.md) explains how to understand the project, deliver the plan and decide when to write files.

- [Root layout and homepage](skills/repo-docs/references/document-map.md) covers top-level files, the About description and the README.
- [GitHub Topics](skills/repo-docs/references/github-topics.md) explains how to pick search terms. With your permission, the agent can update the topics and verify what GitHub saved.
- [GitHub Markdown](skills/repo-docs/references/github-markdown.md) includes badges, screenshots, keyboard shortcuts, code blocks, tables and Mermaid diagrams.
- [Language guide](skills/repo-docs/references/voice-and-handoffs.md) covers clear instructions and consistent English and Chinese versions.

If the skill misses something, [open an issue](https://github.com/kakarrot-dev/repo-docs/issues). A short example of what you asked, what it returned and what you expected is enough. Remove private details first.

## Acknowledgments

Inspired by the public documentation of [Pake](https://github.com/tw93/Pake), [Mole](https://github.com/tw93/Mole), [MiaoYan](https://github.com/tw93/MiaoYan), [Kaku](https://github.com/tw93/Kaku), [Kami](https://github.com/tw93/Kami) and [Waza](https://github.com/tw93/Waza) by Tw93. The guidance on attention and resuming work also draws on [W3C cognitive accessibility patterns](https://www.w3.org/TR/coga-usable/).

## License

[MIT](LICENSE)
