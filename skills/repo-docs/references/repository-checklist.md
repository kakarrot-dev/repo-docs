# Repository initialization and acceptance

Use this checklist for each repository. Return the plan and drafts in chat by default. Write only when the user explicitly requests file changes. Keep reviews read-only and targeted edits narrow.

## Plan the root and write the copy

- [ ] **Root tree.** Account for all top-level project entries and explain their roles. Separate existing paths from proposals. If only a brief is available, design a complete proposed layout from the project's purpose.
- [ ] **Root AGENTS.md check.** Include `AGENTS.md` in the root tree. Report whether it is current, needs changes or is missing, with a reason. If the root or file is unavailable for inspection, mark it unverified and use the available project evidence.
- [ ] **AGENTS.md draft.** Deliver the [complete project instructions](document-map.md#root-agentsmd) for each repository, including any existing rules that still apply. Supply the full text even if unchanged or only a brief is available.
- [ ] **About.** Supply a one-sentence GitHub description that tells the intended reader what the project does.
- [ ] **README.** Supply a complete Markdown draft. Show a searchable title, what is available now, the first action and how to recognize success. Keep working navigation and language switches. Check the draft against the [root tree](document-map.md).
- [ ] **History.** Keep the existing changelog filename and release workflow. If missing, plan a root `Changelog.md`. Link it from each root README once it exists. Record only real changes and supported release dates.

## Check the logo, badges and Topics

- [ ] **Logo.** Check the first screen of each root README. Reuse the project mark or propose an original [Claude Cream design](github-markdown.md#project-logo) based on what the project does. Include a relative asset path, display size and meaningful alt text. Generate the asset only when requested or when applying the full plan.
- [ ] **Badges.** Recommend a small set of linked badges beside or below the title. Prefer facts the reader can verify at the destination. With no release or CI, suggest actual documentation or the changelog. Use local assets for private repositories. Never invent a status, license, version, build or coverage figure.
- [ ] **GitHub Topics.** Read the current Topics on the target repository and compare them with its actual features, examples and supported platforms. Follow the [Topics guide](github-topics.md) to recommend what to keep, add or remove. If there is no remote or the current set is unreadable, mark it unverified and suggest safe candidates from local evidence. Only change Topics with authorization for that repository, then verify the saved set.

## Accept the result

Check the available evidence. With only a brief, supply the `AGENTS.md` draft and the logo, badge and Topics recommendations alongside the plan. Mark the existing setup unverified. A proposal cannot establish that a file exists or renders correctly.

- [ ] **AGENTS.md acceptance.** For every root plan, initialization or full refresh, verify the root entry, status report and complete draft. Match its paths, editing rules and verification steps to the tree and README. A filename, outline or list of changes alone leaves acceptance incomplete.
- [ ] **Per language**, inspect the rendered first screen. Confirm the title, logo, badges and next action are visible. Check legibility at narrow widths and on light and dark backgrounds. Distinguish local previews from a live GitHub check.
- [ ] **Per image**, verify the source resolves, renders at the intended size and has useful alt text. Check each badge target separately and compare the claim with its source. Check for external requests that disclose private details.
- [ ] **Per repository**, follow the first action and the changelog link. Check exact path case, anchors, language switches and moved references. Verify history is preserved, with no duplicate changelog, repeated entry or invented release. Review the final diff for unrelated changes.
- [ ] **Required recommendations.** Report the status and a concrete recommendation for each item below. Give a project-specific reason, including when recommending no change.
  - **Logo** per root README language. Identify the asset to use and where to display it.
  - **Badges** per root README language. Give the count checked versus present, including zero. Name useful badges and their link targets.
  - **GitHub Topics** per repository. Report the live set or mark it unverified. Give a copyable, space-separated list of proposed terms or explain why no terms are safe and accurate.
- [ ] **Report coverage.** Report the changelog path, entry and link status. Distinguish verified, missing, broken, deliberately omitted and unverified items. A source check alone cannot establish visual success. Across repositories, give counts against the full scope, counting README languages separately from repositories.

Before writing, confirm the target repository, branch, project guidance and current changes. When applying the plan, fix failed checks within the authorized scope and repeat the affected check. For reviews or unresolved gaps, name the affected path or setting and the smallest remaining action.
