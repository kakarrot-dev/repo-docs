# GitHub Markdown and visuals

Use ordinary Markdown for reading order and search. Use small HTML regions when alignment, themed images, keyboard keys or grouped previews improve comprehension. The paths below illustrate structure. Resolve them against the target repository before use.

## Heading, languages and navigation

One project title is usually enough. Use `##` for tasks, `###` for branches. Avoid changing headings that have incoming links. Check the rendered anchor for punctuation, non-Latin text and repeated headings.

```html
<div align="center">
  <h1>Paper Trail</h1>
  <p>Find a receipt by date without renaming your files.</p>
  <p>English · <a href="README_CN.md">中文</a></p>
</div>
```

Leave a blank line before returning to Markdown. Use a short language row with the current language unlinked. Follow the repository's locale naming and order. A link to `docs/faq.md` from the root becomes `faq.md` from `docs/README.md`. Prefer a small linked task list to a long automatic-looking index on a short page.

## Project logo

Check the first screen of each root README language. A banner, screenshot or icon elsewhere in the repository does not establish that the header shows a logo. Reuse the project's own mark unless a redesign is requested.

For a new logo, choose one recognizable symbol from the project's purpose. Use the [Claude Cream tokens](https://github.com/kakarrot-dev/claude-cream/blob/main/tokens/tokens.json) by default. The `colors.light` values are warm ivory `canvas` (`#f5f3e9`), charcoal `ink` (`#29271d`) and amber `primary` (`#b7791f`). Use the palette with an original silhouette that remains legible at small sizes. Follow explicit project branding when provided.

In a plan, describe the motif, colors and intended placement. On an explicit request to create the logo or apply the plan, save the mark in the project's assets directory, such as `.github/assets/logo.svg`. Use a relative path, meaningful alternative text and a searchable project title. Verify the rendered size and contrast on light and dark backgrounds.

## Badges and links

A badge should answer a question or lead somewhere useful. Check the destination and image separately. Keep a consistent visual style across languages. Never send internal names or private metrics to an external badge service. Do not invent build, package or coverage badges. A tag and a published release can report different versions. A static license badge needs an actual matching license.

The example shows how to nest a badge in a link for a project that already has an MIT license at `LICENSE`.

```html
<a href="LICENSE">
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT license">
</a>
```

Use local badges for private projects or when outbound requests are restricted. A documentation project can link badges to a guide, its project status or a changelog. Keep essential directions readable with images disabled.

## Screenshots, thumbnails and animated demonstrations

Introduce what to notice, show the result, then give the supporting details. Crop to the relevant state without hiding context needed to interpret it. Check for personal information in title bars, tabs, paths and logs. Match the interface language and current version. Never present a mockup as a capture.

- For a simple image, use `![Receipt list grouped by date](docs/images/results.png)`. This syntax leaves sizing to the renderer. Describe the useful visible state. For a linked image, convey what opening it does.
- For a single screenshot with a width limit, wrap an `<img>` in `<p align="center">`. Avoid fixing both dimensions when the aspect ratio may change.
- For light and dark assets use `<picture>` with a fallback. Verify each source independently.

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/report-dark.png">
  <img src="assets/report-light.png" width="900" alt="Preview of receipts grouped by month">
</picture>
```

For side-by-side screenshots or linked documents, keep each label and target in the same cell. Use a single column if text becomes illegible on a phone.

```html
<table>
  <tr>
    <td width="50%" align="center">
      <a href="docs/month.pdf"><img src="docs/month.png" alt="Open the monthly report PDF"></a>
      <br><b>Monthly</b>
    </td>
    <td width="50%" align="center">
      <a href="docs/year.pdf"><img src="docs/year.png" alt="Open the yearly report PDF"></a>
      <br><b>Yearly</b>
    </td>
  </tr>
</table>
```

Use motion only when the transition matters. Prefer a useful still with an optional recording when motion competes with instructions. Never depend on an image for the only copy of a command, a warning or a path. If the requested screenshot is missing, provide useful text and identify the missing capture outside the proposed public copy.

## Copyable steps and optional detail

Keep paths, flags and literal names in inline code. For commands specify the shell, omit prompt symbols and put output in a separate `text` fence. Keep alternatives separate so copying a block cannot run both. To teach fenced syntax, wrap the example in four backticks.

````markdown
Check which Git revision you are viewing.

```bash
git rev-parse --short HEAD
```

Example output

```text
a1b2c3d
```
````

Use `<kbd>Ctrl</kbd> + <kbd>R</kbd>` for keys. Use a pipe table for compact lookups, escape literal pipes inside cells, and leave a blank line before a table. Put long output or alternate paths in `<details>` with a specific summary and blank lines around the inner Markdown.

```markdown
<details>
<summary>Find the current branch</summary>

Run `git branch --show-current` inside the checkout.

</details>
```

Use a normal blockquote for context. Reserve GitHub alerts like `> [!WARNING]` followed by another quoted line for consequences that materially change the next action. Keep them visible. Use `- [ ]` for incomplete checks and numbers only for ordered steps.

## Diagrams

Use a directory tree for ownership and a diagram for branching or cross-component flow. One decision per diagram is often enough. Put the same decision in a short sentence for readers without diagram support.

```text
docs/
├── start.md    First successful run
└── faq.md      Recovery by symptom
```

A new reader starts with the guide. Someone seeing an error looks up the symptom.

```mermaid
flowchart TD
    A{Seeing an error?} -->|Yes| B[Find the symptom in the FAQ]
    A -->|No| C[Follow the first-run guide]
```

Use `LR` for a short horizontal path and `TD` for a narrow or branching path. Use a plain fenced text diagram if the destination lacks Mermaid support. When publishing a complex exported diagram, keep an editable source if the project tracks one.

## Rendering check

Inspect at the destination when possible. Check the first screen, narrow widths, dark backgrounds, links, missing images, folded content and copyable commands. Verify case-sensitive filenames and actual fragment targets. Separate a source check from a rendered check. See [GitHub Markdown syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) and [diagram support](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).
