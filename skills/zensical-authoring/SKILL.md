---
name: zensical-authoring
description: >
  Zensical Markdown — which constructs are switched on, what each one needs, and the mistakes the build does not report.
  Use when writing or editing a page of a Zensical site (a repo with a `zensical.toml`), when Markdown that looks right
  on GitHub comes out wrong on the site, or when a page needs boxes, tabs, annotated code, a file shown from the repo,
  diagrams, formulas, cards or a glossary. NOT for navigation, settings, look or publishing (use `zensical-setup`), nor
  for how the text reads (use `writing-prose`).
---

# Writing pages for Zensical

Zensical renders Python Markdown with the extensions of Material for MkDocs, so write Material's syntax. This skill
holds what is switched on, what differs from GitHub, and what fails without a word.

Every example was built with Zensical 0.1.8 (24 December 2026). The tool is in beta and has a release most weeks. For
anything not here, or that behaves otherwise, read the current page: the docs are served as Markdown, listed in
`https://zensical.org/docs/llms.txt`, each at an address like `https://zensical.org/docs/authoring/admonitions/index.md`.

## Scope routing

| If you need to… | Read |
| --- | --- |
| Number, mark or explain lines of code, or show a file or part of one from the repo | `references/code.md` |
| Draw a diagram or set a formula | `references/diagrams-and-math.md` |
| Lay out cards, caption or place a picture, preview a link, build a glossary, write callouts that GitHub shows too | `references/blocks.md` |

## What is switched on

Look at `[project.markdown_extensions]` in `zensical.toml` first.

- **There is no such table:** every row below works, except the three marked *add*.
- **There is one:** it replaces the default set. Only the extensions it names work, and always heading anchors, tables
  and fenced code.

A construct whose extension is off stays on the page as plain text, and the build is green. Switching one on:
`zensical-setup` § Markdown extensions.

| Construct | Write | Extension |
| --- | --- | --- |
| Box | `!!! note "Title"`, body indented by four; `""` for no title | `admonition` |
| Box that folds | `??? note "Title"`, or `???+` to start open; it always has a title | `pymdownx.details` |
| Tabs | `=== "Label"`, body indented by four; `===+` is shown first, `===!` starts a new group | `pymdownx.tabbed` |
| Highlighted code in a sentence | `` `#!python range()` `` | `pymdownx.inlinehilite` |
| Keys | `++ctrl+k++` | `pymdownx.keys` |
| Marked, inserted, struck out | `==a==`, `^^a^^`, `~~a~~` | `pymdownx.mark`, `caret`, `tilde` |
| Subscript, superscript | `H~2~O`, `m^2^` | `pymdownx.tilde`, `caret` |
| Icon, emoji | `:lucide-check:` (the icon's path with `-` for `/`), `:smile:` | `pymdownx.emoji` |
| Footnote | `Text[^1]`, and `[^1]: The note` | `footnotes` |
| Task list | `- [x] Done` | `pymdownx.tasklist` |
| Definition list | the term on a line, then `:   Text` (colon, three spaces) | `def_list` |
| Abbreviation | `*[HTR]: Handwritten text recognition` anywhere on the page | `abbr` |
| Class, id, attribute | `{ #id .class title="…" }` after a heading, link, picture or paragraph | `attr_list` |
| Button | `[Start](start.md){ .md-button .md-button--primary }` | `attr_list` |
| Diagram | a `mermaid` fence | `pymdownx.superfences` |
| Formula | `$x^2$`; it also needs a script (`references/diagrams-and-math.md`) | `pymdownx.arithmatex` |
| File from the repo | `--8<-- "path"` | *add* `pymdownx.snippets` |
| GitHub's callout | `> [!NOTE]` | *add* the plugin `gh-admonitions` |
| Caption | `/// caption` | *add* `pymdownx.blocks.caption` |

Kinds of box: `note`, `abstract`, `info`, `tip`, `success`, `question`, `warning`, `failure`, `danger`, `bug`,
`example`, `quote`. Buttons that copy code and the notes on code lines are theme features, off until
`[project.theme] features` lists them.

## Rules

- **Indent by four spaces.** That goes for a nested list item, for a second paragraph or a fence inside a list item, and
  for the body of a box or tab. GitHub accepts two or three. Here two flatten the list, and a fence indented by three
  ends a numbered list, which then starts again at 1.
- **Leave a blank line before a list or a table.** Straight after a paragraph it is run into the paragraph's text.
- **Link to the Markdown file, relative to the page:** `[Setup](../guide/setup.md#first-run)`. The build turns it into
  the right address and checks it. It does neither for `/guide/setup/`, `setup/`, `setup/index.html`, or raw HTML.
- **Links in an included file count from the page that includes it**, and strict mode does not check them. A `README.md`
  that is shown on the site therefore links by full address (`https://…`).
- **Keep the anchor when you reword a heading** (`## New words { #old-words }`), or redirect it (`zensical-setup` →
  `references/pages.md`): other sites link to it.
- **Give every box a title on a site that is not in English.** The default title is the kind's English name, whatever
  `theme.language` says.

## Front matter

```yaml
---
title: Short title          # the browser tab, and the menu unless `nav` names the page
description: One sentence.  # for search engines and link previews
icon: lucide/braces         # in the menu
status: new                 # or deprecated; a badge in the menu
tags: [Setup]
hide: [navigation, toc]     # also path, footer, tags, feedback
search:
  exclude: true             # the whole page; one section: `## Heading { data-search-exclude }`
---
```

## Done when

`uvx zensical build --strict` exits with 0, **and** you have looked at the page in `uvx zensical serve`
(`http://localhost:8000`).

Strict mode fails on a Markdown link to a page, heading or picture that is not there. Only your eyes find the rest: a
construct that is off or indented wrongly, an unknown icon, a Mermaid error, and an included file or part that is gone
(it leaves a gap, unless `pymdownx.snippets.check_paths` is on). Raw HTML links and links in included files are found by
the link check in `zensical-setup` → `references/publish.md`.
