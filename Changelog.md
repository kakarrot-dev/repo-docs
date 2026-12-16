# Changelog

[English README](README.md) · [中文说明](README_CN.md)

## 2026-12-16

- Renamed the repository and skill to RepoPress. Install the new skill with `--skill repopress`, then use `$repopress` in Codex or `/repopress` in Claude Code.
- Both READMEs now describe the skill's inputs, four outputs, repository checks and write permissions directly, without sample projects or prompts.
- Both READMEs now show separate checks for project and global installs and a Claude Code example for initializing a repository. GitHub About and Topics now highlight repository planning and `AGENTS.md` drafts.
- Every root plan, initialization and full refresh now includes a check of the root `AGENTS.md` and a [complete draft tailored to the project](skills/repopress/references/document-map.md#root-agentsmd). Existing rules that still apply are preserved.
- A project description now gives you a complete root directory plan, GitHub About copy and a full README in chat. RepoPress writes files only when explicitly requested.
- The new RepoPress logo pairs a directory tree with an open book. New logo proposals use the Inkshade palette by default.
- Every initialization and full documentation refresh now requires a check and a recommendation for the logo and linked badges in each root README language and for GitHub Topics on each repository. Changing Topics still requires authorization.
- Repository plans include a root README, a project logo, linked badges and a changelog. Existing changelog filenames and release workflows are preserved.
- The [acceptance checklist](skills/repopress/references/repository-checklist.md) covers single repositories and collections. It separates checks for each README language, image, link target and changelog entry. Reviews remain read-only.
