---
name: zensical-setup
description: >
  Zensical sites — `zensical.toml`, navigation, plugins, look and publishing. Use when starting a docs site, adding,
  moving or renaming its pages, changing its look or templates, adding API docs, tags, a blog, versions or an
  `llms.txt`, publishing to GitHub or GitLab Pages, checking docs in CI, or taking a site over from MkDocs. NOT for
  what stands on a page (use `zensical-authoring`).
---

# Zensical sites

A site is a `zensical.toml` beside a folder `docs/` of Markdown. Zensical comes from the makers of Material for MkDocs
and takes over its settings and theme. This skill holds what the settings do not tell you.

Every example was built with Zensical 0.1.8 (24 December 2026). The tool is in beta and has a release most weeks. For
anything not here, or that behaves otherwise, read the current page: the docs are served as Markdown, listed in
`https://zensical.org/docs/llms.txt`, each at an address like `https://zensical.org/docs/setup/navigation/index.md`.

## Scope routing

| If you need to… | Read |
| --- | --- |
| Order the menu, keep a page off the site or out of the menu, rename, move or split a page | `references/pages.md` |
| Set colours, fonts, logo, icons, language, footer, or add CSS and JavaScript | `references/look.md` |
| Change the theme's HTML: a news bar, a tag in the head, a partial, the 404 page | `references/templates.md` |
| Add API docs, tags, a blog, dates, versions, an `llms.txt`, or find out whether a MkDocs plugin works | `references/plugins.md` |
| Publish, check docs in CI, keep readers away from third parties, preview from a container or behind a proxy | `references/publish.md` |
| Take a site over from MkDocs or Material for MkDocs | `references/from-mkdocs.md` |

## Start

```bash
uvx zensical new .            # zensical.toml, docs/, .github/workflows/docs.yml; files that exist stay
uvx zensical serve            # http://localhost:8000, builds again on every change
uvx zensical build --strict   # writes site/
```

`new` writes a full `zensical.toml`: keep it and change what the project needs. Add `site/` and `.cache/` to
`.gitignore`, which it does not. These settings are the ones to fill in:

```toml
[project]
site_name = "My project"                              # the only one that is required
site_url = "https://my-org.github.io/my-project/"     # with the path the site is served under
site_description = "One sentence for search engines."
repo_url = "https://github.com/my-org/my-project"
repo_name = "my-org/my-project"
edit_uri = "edit/main/docs/"                          # the default says `master`

[project.theme]
language = "en"
features = [
  "content.action.edit",      # "Edit this page"; needs repo_url
  "content.code.annotate",
  "content.code.copy",
  "content.tabs.link",
  "navigation.footer",
  "navigation.indexes",
  "navigation.instant",       # needs site_url
  "navigation.path",
  "navigation.top",
  "search.highlight",
]
```

## House rules

- **Always set `site_url`.** Without it instant navigation and link previews silently do nothing, the sitemap is empty
  and `llmstxt` stops the build.
- **List every theme feature you want.** None is on by default, and a misspelt one is ignored. `navigation.indexes`
  excludes `toc.integrate`, and `navigation.expand` excludes `navigation.prune`.
- **Name the version in CI** (`uvx zensical@0.1.8 build`), so that a release does not change or break the site by itself.

## Markdown extensions

**A `[project.markdown_extensions]` table replaces the default set; it does not add to it.** With one line in it, boxes,
tabs, icons and diagrams turn into plain text, and a strict build passes. So:

- **No table** if you need nothing that `zensical-authoring` marks as *add*.
- **Otherwise the whole set, then your lines.** The set changes between versions, so take it from the tool:
  `uvx zensical new /tmp/fresh` writes it out in `/tmp/fresh/zensical.toml`. Copy that table and add, for example:

```toml
pymdownx.blocks.caption = {}              # captions
pymdownx.snippets.check_paths = true      # files from the repo on a page
```

## What a strict build proves

`--strict` ends with exit code 1 on a Markdown link to a page, heading or picture that is not there, a redirect to a
missing page, and an unknown setting directly under `[project]`. It passes all of these:

- a `nav` entry whose page does not exist,
- links written in HTML, links in included files, and absolute ones such as `/guide/`,
- a stylesheet, script or logo that is missing, a misspelt feature or theme setting, an unknown icon on a page,
- a plugin that Zensical does not know (`references/plugins.md` says how to find out).

The link check in `references/publish.md` finds dead entries and links, and missing files. The rest needs a look at the
page in `uvx zensical serve`.

## Cross-skill boundaries

- **`zensical-authoring`** owns the Markdown on the pages: which construct needs which extension, and its traps.
- **`writing-prose`** owns how the text reads.
