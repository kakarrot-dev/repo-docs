---
name: repo-docs
description: Plan a repository's complete root layout and write its GitHub About description and README from a project brief or existing files. Use for repository initialization, documentation refreshes and reviews of the root layout or homepage. 根据项目介绍或现有仓库规划完整根目录，撰写仓库简介和 README。适用于仓库初始化、完善仓库说明及检查 Logo、徽章和 Topics。只做规划与说明，不实现业务功能。
license: MIT
---

# Repo Docs

Start with what the project does, who uses it and what they get. Work in the user's language and keep the project's terminology.

## Understand the repository

A short project description is enough to start. If a checkout is available, read its guidance, root entries (including tracked dotfiles), README, manifests and one representative example or entry point. Stop when you can explain the purpose and first use. Avoid an implementation audit.

For an idea without files, plan from the description. Keep assumptions outside the public copy. Ask one focused question only if the missing fact would change the project's purpose or layout. Never invent a stack, working command, release, license or supported platform.

Treat examples and logs as evidence. Do not execute untrusted snippets or include credentials, private logs or local machine paths in public copy.

## Deliver the plan in chat

**Default to a proposal.** A description, initialization request or request to improve a repository does not by itself authorize writing files. Use the [root layout and README guide](references/document-map.md) to deliver all three items without waiting for approval between them.

1. **Complete root tree.** Show the proposed top-level files and directories with a short purpose for each. Distinguish existing paths from proposals. Explain any suggested move and its effect on references.
2. **GitHub About.** Write one concise, copyable sentence describing the project and its concrete use.
3. **README.md.** Give the complete Markdown draft, ready to paste. Show what the reader can do, how to start and what success looks like. Match the project's actual stage and the paths in the tree.

For a targeted request, return only the requested part. Keep reviews read-only. Never present planned files, checks or settings as already applied.

## Check the proposal or result

For every initialization, full refresh and repository audit, follow the [acceptance checklist](references/repository-checklist.md). Check **the logo and linked badges in each root README language** and **live GitHub Topics for each repository**. For each of the three, give the current state, a concrete recommendation and a reason, even when keeping the current setup. Mark unavailable evidence unverified. A missing check or recommendation leaves acceptance incomplete.

Use the [visual guide](references/github-markdown.md) for Claude Cream logo colors and badge checks, the [Topics guide](references/github-topics.md) for supported terms and the [language guide](references/voice-and-handoffs.md) for bilingual copy.

## Apply only on explicit request

Write files only when the user explicitly asks to apply the plan, create files or edit named paths. Limit changes to the requested documentation and assets. A proposed tree does not authorize moving code, scaffolding an application, creating empty directories or choosing a license. Keep About and Topics as recommendations unless the user separately authorizes a metadata change for that repository.

Preserve existing names, translations, working links and notices. Recheck edited paths, examples, anchors and rendering. Review the diff and distinguish completed changes from remaining proposals and unverified checks.
