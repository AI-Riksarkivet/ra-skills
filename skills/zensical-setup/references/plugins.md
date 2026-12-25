# Plugins

Zensical runs its own versions of the plugins below, under their MkDocs names and settings. It does not load MkDocs
plugins, so nothing has to be installed unless the table says so.

- **A plugin it does not know is skipped without a word**, with `--strict` too. To find out, give the plugin a setting
  that does not exist: a known one stops the build with "unknown … option".
- Not known: `gen-files` (run the script before the build instead), `git-committers`, `open-in-new-tab`, and `hooks`.
- All settings, and where a plugin differs from its original:
  `https://zensical.org/docs/compatibility/mkdocs/plugins/index.md`. The headings there leave out the `mkdocs-` that some
  names have; write the name as it stands here.

| Need | `[project.plugins.…]` | Know |
| --- | --- | --- |
| API docs where you put them | `mkdocstrings` | below; needs `mkdocstrings-python` |
| An API page for every module | `api-autonav`, `mkdocs-autoapi` | set `mkdocstrings` up as well, which they write for |
| Pages listed by tag | `tags` | below; tags on the pages themselves show without it |
| News | `blog` | below |
| Moved pages | `redirects` | `pages.md` |
| A site that language models can read | `llmstxt` | below; needs `site_url` |
| "Last changed" on a page | `git-revision-date-localized` | needs the git history: `fetch-depth: 0` in CI, `fallback_to_build_date` where there is no repository |
| Authors | `git-authors` | **publishes e-mail addresses** unless `show_email_address = false` |
| Fonts and scripts served by the site itself | `privacy` | `publish.md` |
| A picture for shared links | `social` | without `site_url` the pictures are made and no page names them |
| Front matter for a whole folder | `meta` | `.meta.yml` in the folder |
| The menu in the folders | `awesome-nav`, `literate-nav`, `mkdocs-nav-weight` | `.nav.yml`, `SUMMARY.md`, or `weight` in the front matter |
| Variables and macros in pages | `macros`, `markdownextradata` | set `on_error_fail = true` for `macros`: otherwise an error is printed on the page and a strict build passes |
| Tables from CSV, Excel, YAML | `table-reader` | needs `pandas` and `tabulate` |
| Notebooks as pages | `mkdocs-jupyter` | needs `nbconvert` and `jupytext` |
| Output of code blocks | `markdown-exec` | needs `markdown-exec[ansi]`; it runs what the page says |
| Pictures that open large | `glightbox` | |
| Smaller files | `minify`, `optimize` | `optimize` needs `pngquant` for PNG, and saves JPEG at quality 60 unless told otherwise |
| A feed | `rss` | |
| GitHub's callouts | `gh-admonitions` | leaves the default Markdown extensions alone |
| Several versions of the docs | `mike` | needs Zensical's fork: `https://zensical.org/docs/compatibility/mkdocs/mike/index.md` |
| A site to read from a folder, without a server | `offline` | sets `use_directory_urls` to false; leave `navigation.instant` out |

Also known: `autorefs`, `callouts`, `exclude`, `include-markdown`, `meta-descriptions`, `mkdocs-audio`, `mkdocs-video`,
`search`.

A plugin that is used twice (two blogs) is written as a list, and then all the others are too:

```toml
[[project.plugins]]
blog = { blog_dir = "news" }

[[project.plugins]]
blog = { blog_dir = "releases" }

[[project.plugins]]
tags = {}
```

## API docs

```toml
[project.plugins.mkdocstrings.handlers.python]
paths = ["src"]                                              # where the packages are
inventories = ["https://docs.python.org/3/objects.inv"]      # links to other projects' docs

[project.plugins.mkdocstrings.handlers.python.options]
docstring_style = "google"
show_source = false
```

`::: my_package.reader` on a line of its own shows that module, class or function. Build with
`uvx --with mkdocstrings-python zensical build --strict`. It reads the source without running it.

## Tags

`[project.plugins.tags]`, and a page with `<!-- material/tags -->` where the list goes. `tags_allowed = ["Setup", "API"]`
stops a misspelt tag.

## Blog

`[project.plugins.blog]`, `docs/blog/index.md`, and the posts anywhere below `docs/blog/posts/`:

```markdown
---
date: 2026-12-24
categories: [Release]
---
# Version 2

What the list shows.

<!-- more -->

The rest of the post.
```

`date` is required. Only `blog/index.md` goes into `nav`. A post with `draft: true` is shown by `serve` and not built.
Its settings are those of Material's blog: `https://squidfunk.github.io/mkdocs-material/plugins/blog/`.

## llms.txt

```toml
[project.plugins.llmstxt]
full_output = "llms-full.txt"      # all pages in one file; leave it out if nobody needs it

[project.plugins.llmstxt.sections]
"Guide" = ["index.md", "guide/*.md"]
```

This writes `llms.txt` and a Markdown copy of every page it names. With the theme feature `content.action.copy` those
pages get a button "Copy as Markdown".
