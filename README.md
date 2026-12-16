<div align="center">
  <img src=".github/assets/logo.svg" alt="RepoPress logo" width="88" height="88">
  <h1>RepoPress</h1>
  <p><b>A repository planning and documentation skill for Codex and Claude Code</b></p>
  <p>English · <a href="README_CN.md">简体中文</a></p>
  <a href="skills/repopress/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-repopress-146c60?style=flat-square" alt="Read the repopress skill"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2563a6?style=flat-square" alt="MIT license"></a>
</div>

RepoPress uses a project brief or an existing repository to plan the root layout and draft the GitHub description, `README.md` and `AGENTS.md`. **It returns the plan and drafts in chat by default and writes only the files you explicitly request.**

[Install](#install) · [First plan](#first-plan) · [Initialize a repository](#initialize-a-repository) · [Changelog](Changelog.md)

## Install

Install RepoPress from `kakarrot-dev/repopress`. You need Git, Node.js 22.20.0 or later, and `npx`. Choose **one** command below. For one project, run it from the project root with `-p`. To use the skill across projects, replace `-p` with `-g`.

**Codex**

```bash
npx skills add kakarrot-dev/repopress --skill repopress -p -a codex
```

**Claude Code**

```bash
npx skills add kakarrot-dev/repopress --skill repopress -p -a claude-code
```

<details>
<summary>Install globally for both Codex and Claude Code</summary>

```bash
npx skills add kakarrot-dev/repopress --skill repopress -g -a codex -a claude-code
```

</details>

**Check the installation.** Run `npx skills list -p` from the project root or `npx skills list -g` for a global install. Look for `repopress` and the agent you chose. If you see `not linked`, check the installation path and see if your agent can find the skill in a new session.

If you installed an earlier version under a different name, install RepoPress in the same scope and switch your saved prompts to the commands below.

## First plan

Start a new session and invoke the skill with `$repopress` in Codex or `/repopress` in Claude Code. For a new project, describe its purpose and intended users. For an existing project, open the session at the repository root so RepoPress can read the files and check the project conventions.

A complete plan has four parts.

- The **root tree** explains each top-level file and directory and distinguishes existing paths from proposed additions and moves.
- The **GitHub About description** summarizes the project's purpose in one sentence.
- The **`README.md` draft** describes the project's features, how to use them and what results to expect.
- The **`AGENTS.md` draft** tells agents which files to edit, which project rules to follow and how to verify changes.

<details>
<summary>Can't find the skill?</summary>

If the list shows no entry for your agent, check the project directory, scope and agent flag. If the entry is present, reopen the project in your agent. See the [installer options](https://github.com/vercel-labs/skills), [Codex skills](https://developers.openai.com/codex/skills/) or [Claude Code skills](https://code.claude.com/docs/en/skills).

</details>

## Initialize a repository

After reviewing the plan, name the files to create or update. The agent writes only those files. Planning the layout leaves the code in place and creates no empty directories. Changes to the GitHub description or Topics require separate permission.

The [acceptance checklist](skills/repopress/references/repository-checklist.md) requires **root AGENTS.md, logo, badge and GitHub Topics** checks every time you initialize a repository or refresh its documentation as a whole.

- **AGENTS.md** appears in the root tree. The agent checks the existing file, preserves valid rules and returns a [complete project-specific draft](skills/repopress/references/document-map.md#root-agentsmd), even if nothing needs changing. With only a project brief, it marks the current file unverified and gives concrete manual checks for the proposed layout.
- **Logo and badges.** The agent checks the images and links in each README language. It reuses existing logos and defaults to the [Inkshade palette](https://github.com/kakarrot-dev/inkshade/blob/main/tokens/tokens.json) for new ones.
- **GitHub Topics.** The agent compares the live topics with the project's features and explains each recommendation. If it can't read the live topics, it marks them unverified and suggests candidates.

## Inside the skill

The [entry point](skills/repopress/SKILL.md) explains how to understand the project, deliver the plan and decide when to write files.

- [Root layout and homepage](skills/repopress/references/document-map.md) covers top-level files, the About description and the README.
- [GitHub Topics](skills/repopress/references/github-topics.md) explains how to pick search terms. With your permission, the agent can update the topics and verify what GitHub saved.
- [GitHub Markdown](skills/repopress/references/github-markdown.md) includes badges, screenshots, keyboard shortcuts, code blocks, tables and Mermaid diagrams.
- [Language guide](skills/repopress/references/voice-and-handoffs.md) covers clear instructions and consistent English and Chinese versions.

Report problems in [GitHub Issues](https://github.com/kakarrot-dev/repopress/issues). Include your request, the actual result and the expected result. Remove private details before submitting.

## Acknowledgments

Inspired by the public documentation of [Pake](https://github.com/tw93/Pake), [Mole](https://github.com/tw93/Mole), [MiaoYan](https://github.com/tw93/MiaoYan), [Kaku](https://github.com/tw93/Kaku), [Kami](https://github.com/tw93/Kami) and [Waza](https://github.com/tw93/Waza) by Tw93. The guidance on attention and resuming work also draws on [W3C cognitive accessibility patterns](https://www.w3.org/TR/coga-usable/).

## License

[MIT](LICENSE)
