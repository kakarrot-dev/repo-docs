# Repository Guidelines

Repo Docs is a Markdown skill for Codex and Claude Code. This file guides work on Repo Docs itself. Instructions for the projects that use the skill belong in [SKILL.md](skills/repo-docs/SKILL.md) and its references.

## Where to edit

- Edit the source in `skills/repo-docs/`. Keep the skill name `repo-docs` and the bilingual description in `SKILL.md`. Match the summary and example prompt in [agents/openai.yaml](skills/repo-docs/agents/openai.yaml) to that workflow.
- Put drafting guidance and examples in the [document map](skills/repo-docs/references/document-map.md). Update the [acceptance checklist](skills/repo-docs/references/repository-checklist.md) when required outputs change.
- Keep [README.md](README.md) and [README_CN.md](README_CN.md) aligned on prerequisites, commands, outputs and permissions. Both use [the same logo](.github/assets/logo.svg). Record user-visible changes once in [Changelog.md](Changelog.md), newest first.

## Behavior to preserve

- A project description should yield an annotated root tree, GitHub About copy and separate, complete drafts of `README.md` and `AGENTS.md` in chat. Keep reviews read-only. Write only the files the user explicitly requests.
- For initialization and full refreshes, check the root `AGENTS.md` and preserve valid project rules. Check the logo and linked badges for each README language and live Topics per repository. Mark unavailable evidence unverified. File edits do not authorize GitHub settings changes.

## Verify changes

Run relevant checks from the repository root.

- Run `git diff --check` for whitespace errors. Review new files separately before staging.
- After changing skill metadata, run `npx skills add . --skill repo-docs --list`. Expect one skill named `repo-docs`. For installation checks, use `npx skills list -p` in the test project or `npx skills list -g` for a global install.
- After changing behavior, describe a new project's purpose and intended users in a clean session. Verify all four outputs and no file writes. Also try an existing project with a stale test command. The draft should correct it from project evidence and retain valid constraints.
- For homepage changes, preview both languages at narrow and wide widths on light and dark backgrounds. Follow the language switch and changelog links. Check badge images and destinations separately.

When committing, follow the existing short English subjects. Use `docs:` for documentation updates and `feat:` for new skill behavior.
