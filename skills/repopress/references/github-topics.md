# GitHub Topics

Use Topics to help people find a repository by what they want to do. They appear in the repository's About area, separate from its description, README badges and issue labels.

## Choose terms a reader would search for

Read the About text, README, working examples and relevant manifests or releases. Check the current topics on the intended repository. If unavailable, say the current set is unknown. You can still suggest candidates.

| Question | Evidence to look for | Example for a documentation skill |
| --- | --- | --- |
| What kind of tool is it? | The artifact people install or use | `agent-skills`, `ai-agents` |
| Where does it work? | Documented and supported clients or platforms | `codex`, `claude-code` |
| What task or format brings people here? | Outputs and recurring workflows in examples | `documentation`, `readme`, `markdown`, `technical-writing`, `release-notes` |
| What makes it useful to a particular audience? | A concrete feature or documented practice | `adhd-friendly` for resumable instructions and handoffs |

Use only the rows that fit. For a tool that converts CSV files to JSON from a terminal, `csv`, `json` and `cli` may be enough. Compare spelling with [GitHub Topics](https://github.com/topics) or a few similar projects. Borrow vocabulary only when it matches the repository's own evidence.

Prefer established, distinct terms. Drop speculative integrations, roadmap features, unrelated trending words and redundant spelling variants from your suggestions. A build dependency or a passing mention in a README rarely justifies a topic. There is no target count.

**Check the final set.** Use lowercase letters, digits and hyphens, up to 50 characters per name and 20 unique topics per repository. Topic names are public even for private repositories. Exclude confidential names, internal identifiers and personal information. See [GitHub's topic rules](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics).

## Check coverage across repositories

Compare the actual Topics on every repository in scope with the planned set. Keep existing relevant terms, and use generic, evidence-backed terms for private projects. A profile README can use `github-profile` and `profile-readme`. If safe, accurate terms are unavailable, flag the gap. A README keyword list does not count as GitHub Topics.

After saving, report how many repositories already had Topics, how many gained them, and how many still have none or could not be verified. Check that descriptions, websites and visibility were preserved unless explicitly in scope.

## Recommend or apply

For a recommendation, give a copyable, space-separated line and a brief reason for any non-obvious choice. For an audit, distinguish what to keep, add and consider removing. Flag an unknown baseline instead of treating it as empty. Stop here for a read-only request.

For an authorized change, follow the requested scope.

1. Confirm the host, owner, repository and **live** topic set. Distinguish a fork from its upstream. If you cannot read the current set or lack write access, stop at a proposal and state what remains unverified.
2. Preserve existing topics for additions. Remove only names within the authorized scope. An explicit exact replacement permits dropping other names. If additions exceed the limit, propose a tradeoff and resolve which names may be removed before writing. Skip the write if the sets already match.
3. Use an available repository integration or [GitHub CLI](https://cli.github.com/manual/gh_repo_edit) with an explicit repository and `--add-topic` or `--remove-topic`. On GitHub, open the gear next to **About**, edit **Topics** and save. Keep description, website, visibility and other settings unchanged. Topic changes alone need no file edit or Git commit.
4. If using [REST](https://docs.github.com/en/rest/repos/repos#replace-all-repository-topics), read `GET /repos/{owner}/{repo}/topics` immediately before writing. The matching `PUT` replaces **all** topics. Send the full intended `names` array, including retained names. An empty array clears everything. Use it only for an explicit request to clear the set. Reconcile concurrent changes before replacing anything.
5. Read back the About links or the [topics endpoint](https://docs.github.com/en/rest/repos/repos#get-all-repository-topics). Compare sets without relying on display order. If a write times out, re-read before retrying. Report the repository, verified additions and removals, and any mismatch. Never describe a proposal or an unverified save as a completed change.
