# Plan the repository root and homepage

## Complete root tree

Show one proposed tree in a `text` block. Account for every existing top-level project entry, including tracked dotfiles and configuration. Exclude Git internals, local caches, dependencies installed on the machine and secrets. Label each entry as existing, proposed or a proposed move. If there are no files, label the entire tree as proposed.

Explain the purpose of each entry. Expand a directory only where the reader needs a path, such as the runnable example or logo. Preserve existing framework conventions. If a move would affect imports, build scripts or published links, name those dependencies in the plan.

Choose entries from the project's actual work. A library may need source, tests and a package manifest. A collection may only need its index and the material it organizes. Include a place for documentation, examples, assets and history where useful. Avoid empty scaffolding and files that imply an undecided tool, license or policy.

For example, a proposed root for a collection of printable field notes might look like this.

```text
field-notes/
├── README.md          How to choose and print a field sheet
├── sheets/            Printable observation sheets
├── examples/          Completed sheets for first-time observers
├── .github/assets/    Project logo used by the README
└── Changelog.md       Changes to the sheets
```

## The front door

**About.** Lead with what someone can do or get. Mention platform or audience when it changes the decision to try it. [Choose GitHub Topics](github-topics.md) for searchable terms such as the task, file format, or platform. Check that a linked homepage is actually maintained.

**README.** Write the actual page, including its title, purpose, first use, expected result and a short guide to the relevant paths. Give a concrete example. For a concept, describe the intended workflow in plain language and identify its stage. Omit unsupported commands and links to files that do not yet exist. Keep pending setup decisions in the plan.

| Reader question | Useful evidence |
| --- | --- |
| Will it solve my problem? | A recognizable task and result. A screenshot for an app, terminal output for a CLI, input and return value for a library, a sample request and response for a skill. |
| Which version do I need? | State the boundary between editions, supported platforms, local and hosted versions, or released and development features before installation. |
| How do I try it? | Put one documented path first. Mark other paths as alternatives. Name prerequisites, where to run it, and how to tell it worked. |
| Where can I go next? | Link to the next likely task, a specific troubleshooting section, contribution instructions and the actual license when present. |

Read only as far as the first copy button. If a reader could install for the wrong platform, client or scope, move that choice above the command. Keep each alternative independently copyable. After the command, show one way to check the result in the same scope.

For collections, lead with the items people came to browse. For visual tools, a preview can be more persuasive than a feature list. For an existing expert audience, preserve quick access to the reference. Apply the [acceptance checks](repository-checklist.md) to initialization and full refreshes. Keep banners, sponsorship, new translations and section order optional.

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
