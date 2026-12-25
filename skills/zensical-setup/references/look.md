# Look

Settings first, then CSS variables in `docs/stylesheets/extra.css`, and templates (`templates.md`) only for what neither
reaches.

## Colours

Light, dark, and the computer's own setting, with a button that goes round the three:

```toml
[[project.theme.palette]]
media = "(prefers-color-scheme)"
toggle.icon = "lucide/sun-moon"
toggle.name = "Switch to light mode"

[[project.theme.palette]]
media = "(prefers-color-scheme: light)"
scheme = "default"
primary = "blue"
accent = "light-blue"
toggle.icon = "lucide/sun"
toggle.name = "Switch to dark mode"

[[project.theme.palette]]
media = "(prefers-color-scheme: dark)"
scheme = "slate"
primary = "blue"
accent = "light-blue"
toggle.icon = "lucide/moon"
toggle.name = "Switch to system preference"
```

- `primary` colours links, and header and sidebar only with `variant = "classic"`. `accent` colours what the pointer is
  on. Names: `https://zensical.org/docs/setup/colors/index.md`.
- A colour of your own: `primary = "custom"` in every palette, and the variables:

```css
:root > * {
  --md-primary-fg-color: #2c4fd0;
  --md-primary-fg-color--light: #6d86e3;
  --md-primary-fg-color--dark: #1c338a;
}
```

- `[data-md-color-scheme="slate"] { --md-hue: 210; }` turns the dark scheme's hue (0 to 360).

`variant` under `[project.theme]` is `modern` (the default) or `classic`, which looks like Material for MkDocs.

## Fonts, logo, icons, width

```toml
[project]
extra_css = ["stylesheets/extra.css"]

[project.theme]
font.text = "Inter"             # any Google font; `font = false` for the reader's own fonts
font.code = "JetBrains Mono"
logo = "images/logo.svg"        # in docs/
favicon = "images/favicon.svg"

[project.theme.icon]
repo = "fontawesome/brands/github"
```

- A font of your own is an `@font-face` plus `--md-text-font` or `--md-code-font`. Setting `font-family` would lose the
  fallback fonts.
- A bundled icon can be the logo: `logo = "lucide/book-open"` under `[project.theme.icon]`. The other icons that can be
  changed: `menu`, `alternate`, `search`, `share`, `close`, `top`, `edit`, `view`, `previous`, `next`, and the tables
  `admonition` and `tag`.
- Icons of your own: SVG files in `overrides/.icons/<set>/`, with `custom_dir = "overrides"` in `[project.theme]` and
  `pymdownx.emoji.options.custom_icons = ["overrides/.icons"]`.
- Wider pages: `.md-grid { max-width: 1440px; }`.

## Language, footer

```toml
[project]
copyright = "Copyright &copy; 2026 My organisation"

[project.theme]
language = "sv"

[project.extra]
homepage = "https://example.org"      # where the logo leads, if not to the start page

[[project.extra.social]]
icon = "fontawesome/brands/github"    # an icon that does not exist stops the build
link = "https://github.com/my-org"
```

- `language` sets the interface and the language of the search. The search window itself is in English only, and so are
  the default titles of boxes.
- One site has one language. Two languages are two sites, linked by `alternate` under `[project.extra]`
  (`https://zensical.org/docs/setup/language/index.md`).

## JavaScript

```toml
[project]
extra_javascript = [
  "javascripts/extra.js",
  { path = "javascripts/chart.js", type = "module", async = true },
]
```

With `navigation.instant` a page change is no page load. Start your code through `document$`, which fires on both:

```js
document$.subscribe(({ body }) => {
  for (const table of body.querySelectorAll("article table")) prepare(table);
});
```
