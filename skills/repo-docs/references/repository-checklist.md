# Repository initialization and acceptance

Use this checklist for one repository or many. Apply the defaults to authorized initialization and full documentation refreshes. In a review, report gaps without editing. For a plan, describe the proposed files in chat. A narrow fix such as correcting one command stays narrow.

## Initialize or refresh

- [ ] **Inventory.** Check the target repository, branch, audience, visibility, project guidance, generated sources and current changes. Locate all root README languages, existing marks, badges, release automation and changelog variants before adding files.
- [ ] **Homepage.** Create or update `README.md`. Show a searchable title, what is available now, the first action and how to recognize success. For a documentation repository, link to a real example. Keep working navigation and language switches.
- [ ] **Logo.** Put the project mark in the first screen of each root README. Reuse an existing mark or create a simple original one in the project's assets directory, such as `.github/assets/logo.svg`. Use relative paths, a clear size and meaningful alt text. Avoid implying an official endorsement.
- [ ] **Badges.** Place a small set of linked badges beside or below the title. Prefer facts the reader can verify at the destination. With no release or CI, link to actual documentation or the changelog. Use local assets for private repositories. Never invent a status, license, version, build or coverage figure.
- [ ] **History.** Use the existing changelog and exact filename, including `CHANGELOG.md`, or create `Changelog.md` at the root. Link it from each root README. Preserve previous entries and generated workflows. Describe actual changes once, newest first, using the project’s date or unreleased convention. Only use release numbers and dates supported by evidence.
- [ ] **GitHub Topics.** Read the current Topics on the target repository and compare them with its actual features, examples and supported platforms. Follow the [Topics guide](github-topics.md) to recommend what to keep, add or remove. If there is no remote or the current set is unreadable, mark it unverified and suggest safe candidates from local evidence. Only change Topics with authorization for that repository, then verify the saved set.
- [ ] **Other files and metadata.** Check whether setup, contribution, agent or security guidance is needed. Preserve notices and licenses. Suggest About copy when relevant. Editing files does not grant permission to change metadata or publish.

Follow the [visual guide](github-markdown.md) for layout and the [document map](document-map.md) for file roles. Respect explicit user choices. If a default conflicts with project guidance or cannot be verified, document the exception and complete the rest.

## Accept the result

- [ ] **Per language**, inspect the rendered first screen. Confirm the title, logo, badges and next action are visible. Check legibility at narrow widths and on light and dark backgrounds. Distinguish local previews from a live GitHub check.
- [ ] **Per image**, verify the source resolves, renders at the intended size and has useful alt text. Check each badge target separately and compare the claim with its source. Check for external requests that disclose private details.
- [ ] **Per repository**, follow the first action and the changelog link. Check exact path case, anchors, language switches and moved references. Verify history is preserved, with no duplicate changelog, repeated entry or invented release. Review the final diff for unrelated changes.
- [ ] **Required recommendations.** Report the status and a concrete recommendation for each item below. Give a project-specific reason, including when recommending no change.
  - **Logo** per root README language. Identify the asset to use and where to display it.
  - **Badges** per root README language. Give the count checked versus present, including zero. Name useful badges and their link targets.
  - **GitHub Topics** per repository. Report the live set or mark it unverified. Give a copyable, space-separated list of proposed terms or explain why no terms are safe and accurate.
- [ ] **Report coverage.** Report the changelog path, entry and link status. Distinguish verified, missing, broken, deliberately omitted and unverified items. A source check alone cannot establish visual success.

When a required item fails, fix it within the authorized scope and repeat the affected check. For reviews or unresolved gaps, name the specific file and the smallest remaining action.
