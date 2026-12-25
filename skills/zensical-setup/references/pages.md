# The menu, hidden pages, moved pages

## The menu

Without `nav` the menu follows the folders: `index.md` first, then the files by name, then the folders by name. With
`nav` it is exactly what stands there:

```toml
[project]
nav = [
  { "Home" = "index.md" },
  { "Guide" = [
    "guide/index.md",
    { "Set up" = "guide/setup.md" },
  ] },
  { "Code" = "https://github.com/my-org/my-project" },
]
```

- An entry's name comes from `nav`, else from `title` in the front matter, else from the page's first heading, else from
  the file name.
- **A path that does not exist is taken for an address**, so a renamed page leaves a dead entry behind.
- **A page that is not in `nav` is still built, found by the search and listed in the sitemap.** Keep plans and drafts
  off the site with the settings below.
- **Put the start page at the top level.** Inside a section (`{ "Site" = ["index.md"] }`) it is not the site's home, and
  `navigation.path` shows no breadcrumbs on pages one level down. Its browser tab says "<name> - <site name>", so name it
  "Home" rather than like the site.
- `navigation.indexes` makes a section's `index.md` the page of the section's own entry. `navigation.tabs` turns the top
  level into tabs, and `navigation.sections` into groups.

Menus kept in the folders themselves (`.nav.yml`, `SUMMARY.md`) are plugins: `plugins.md`.

## Keep pages off the site

| Setting | On the site | In `serve` | In the automatic menu |
| --- | --- | --- | --- |
| `exclude_docs` | no | no | no |
| `draft_docs` | no | yes, with a notice | no |
| `not_in_nav` | yes, also in the search | yes | no |

Each is **one string** with a `.gitignore` pattern on every line, counted from `docs/`; a list is refused. The last
pattern that matches wins, and `!` takes a file back in. Files and folders with a leading dot and `docs/templates/` are
left out from the start.

```toml
[project]
exclude_docs = """
/plans/
*.tmp
"""
```

## Move, rename or split a page

Other sites and bookmarks keep the old address, so a move has three parts: move the file, mend `nav`
and the links to it (a strict build lists those in Markdown), and add a redirect.

```toml
[project.plugins.redirects.redirect_maps]
"install.md" = "guide/setup.md"
"guide/index.md#servers" = "guide/servers.md"
"guide/setup.md#first-start" = "guide/setup.md#first-run"
```

- Old path on the left, new one on the right, both counted from `docs/`; the right side may also be an `https` address.
- A page's redirect keeps the anchor the reader came with. Split a page with one line for the page and one for each
  heading that went elsewhere.
- No file may be left at the old path of a page: the build stops with "collides with a page".
- A target page that does not exist fails a strict build. A target heading that does not exist does not: click it.
