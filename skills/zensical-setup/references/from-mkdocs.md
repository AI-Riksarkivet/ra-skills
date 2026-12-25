# From MkDocs

Zensical reads `mkdocs.yml` as it is. Both tools can build the same project side by side until the result is right.

1. `uvx zensical build --strict` in the project, unchanged.
2. **Go through `plugins:` with `plugins.md`.** Zensical skips a plugin it does not know without a word, so its pages or
   menu entries are simply missing.
3. Compare a page of each kind, the menu, the search, and everything your overrides touch.
4. Change the commands in CI and the Makefile: `mkdocs build` → `uvx zensical@0.1.8 build`, the same for `serve`.
   `gh-deploy` and `get-deps` do not exist, nor do `--theme`, `--site-dir` and `--use-directory-urls`: use a workflow
   (`publish.md`) and the settings.
5. Move to `zensical.toml` when nobody runs MkDocs any more. It is not required.

- **`theme.variant: classic`** keeps the look of Material for MkDocs. Take it if own CSS depends on that look.
- **Overrides** made for Material 9.6.18 or later work. In older ones, Python calls are replaced by filters and tests of
  MiniJinja.
- `material.extensions.…` in `markdown_extensions` is understood as `zensical.extensions.…`.
- MkDocs' `validation:` levels are read, `info` counting as a warning.
- The search takes its language from `theme.language`; `lang` and `pipeline` of the search plugin do nothing.

In TOML a YAML list of one-entry mappings becomes tables. `- pymdownx.tabbed: {alternate_style: true}` is
`pymdownx.tabbed.alternate_style = true` under `[project.markdown_extensions]`, `!!python/name:x.y` is the string
`"x.y"`, and `- tags` under `plugins:` is an empty `[project.plugins.tags]`.
