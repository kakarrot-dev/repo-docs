# Match the file to the reader

These are choices for different jobs. Keep the project's existing names, locations and working navigation. Start with the smallest edit that removes a real obstacle. A small repository can keep the whole journey on one page.

## The front door

**About.** Lead with what someone can do or get. Mention platform or audience when it changes the decision to try it. [Choose GitHub Topics](github-topics.md) for searchable terms such as the task, file format, or platform. Check that a linked homepage is actually maintained.

**README.** Aim for a reader to recognize the product and find a first action within about 30 seconds. Keep an example that proves the result even if it takes space.

| Reader question | Useful evidence |
| --- | --- |
| Will it solve my problem? | A recognizable task and result. A screenshot for an app, terminal output for a CLI, input and return value for a library, a sample request and response for a skill. |
| Which version do I need? | State the boundary between editions, supported platforms, local and hosted versions, or released and development features before installation. |
| How do I try it? | Put one documented path first. Mark other paths as alternatives. Name prerequisites, where to run it, and how to tell it worked. |
| Where can I go next? | Link to the next likely task, a specific troubleshooting section, contribution instructions and the actual license when present. |

Read only as far as the first copy button. If a reader could install for the wrong platform, client or scope, move that choice above the command. Keep each alternative independently copyable. After the command, show one way to check the result in the same scope.

For collections, lead with the items people came to browse. For visual tools, a preview can be more persuasive than a feature list. For an existing expert audience, preserve quick access to the reference. Apply the [repository defaults](repository-checklist.md) to initialization and full refreshes. Keep banners, sponsorship, new translations and section order optional.

## Separate following along from looking up

| File or role | Suggested reading order | Choice that matters |
| --- | --- | --- |
| `docs/README.md` | Scope, usage, development, help | Link each destination with a verb and a result. Keep links relative to the index. |
| Getting started | Target output, requirements, first run, expected result, next step | Mention initial download time or output location only when known. Branch by platform where commands diverge. |
| CLI, API or configuration | Minimal invocation, options, examples, failures | For options show spelling, meaning, default or constraint and a small example. Distinguish required fields from defaults. |
| FAQ | Category, searchable symptom, likely cause, fix, verification | Preserve exact public error strings. If causes differ, give a discriminating check before each remedy. |
| Keyboard guide | Key names, task groups, action and shortcut | Compare platforms only where bindings differ. Put any context-sensitive behavior next to that shortcut. |
| Architecture | Source of truth, labeled directory tree, responsibilities, one runtime path | Show where data crosses a boundary. Move thresholds and edge cases into text below the diagram. |

When a page grows, move exhaustive options or rare exceptions to the closest existing reference. Keep the first working example and its constraints together. Link directly to the moved section and check inbound links before changing a heading.

## Maintainers and contributors

- **CONTRIBUTING.md** gives a development setup, frequent checks and one recommended sequence before a PR. Mark commands that modify files. Keep end-user installation separate.
- **AGENTS.md** explains non-obvious project decisions, which source generates which file, and which check matches a change. Link to detailed rules only if they exist. Keep personal machine preferences out of shared files.
- **Issue templates** ask for the observed behavior, minimal reproduction, expected outcome and relevant environment. Offer a separate field for optional redacted logs. A feature request needs a use case and desired behavior. Preserve YAML frontmatter, form IDs and label spelling when editing.
- **PR templates** ask what changed and why, how it was tested, and any change in risk. Leave verification boxes empty until someone performs the check.
- **Changelog.md** records user-visible changes over time. Link it from each root README. Reuse the existing filename and release workflow where present.
- **Release notes** start from the delivered version and group by user-visible outcome. Give the affected platform and migration step when needed. Compare with the previous published artifact.
- **SECURITY.md, CODE_OF_CONDUCT.md, LICENSE and notices** carry project decisions. Keep exact terms and existing reporting routes. Do not invent a contact, response deadline or license just to complete a layout.

## One path through a hypothetical image tool

The homepage promises a resized photo and shows the result. The getting-started page leads to the first saved copy and names the destination. The reference owns the resizing options. The FAQ explains how to recover when the destination is read-only. A small project can express all four in one README using headings alone.
