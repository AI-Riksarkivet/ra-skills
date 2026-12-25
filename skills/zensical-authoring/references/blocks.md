# Cards, pictures, callouts, previews, glossary

## Cards

A list in a `grid cards` box becomes a row of cards. The `markdown` attribute makes the content Markdown, and the blank
lines are needed.

```markdown
<div class="grid cards" markdown>

-   :lucide-book-open:{ .lg .middle } **Read a page**

    ---

    Open a scan and get its text.

    [:octicons-arrow-right-24: Start](index.md)

-   :lucide-server:{ .lg .middle } **Use your own server**

    ---

    Connect a GPU server for whole volumes.

</div>
```

`<div class="grid" markdown>` without `cards` puts any blocks side by side: tabs, boxes, fences. One of them becomes a
card with `{ .card }` on the line after it.

## Pictures

```markdown
![The page beside its text](images/page.png){ width="600" loading=lazy }
/// caption
The page beside its text.
///
```

- `/// caption` needs `pymdownx.blocks.caption`. The same without it: `<figure markdown="span">` around the picture and a
  `<figcaption>`.
- **A caption centres all that it belongs to**, the lines of a code block too, whose indentation is lost. Give code a
  `title` on its fence instead, or add `.md-typeset figure .highlight { text-align: left; }`.
- `{ align=left }` and `{ align=right }` let the text run beside the picture. There is no `center`; a caption centres it.
- One picture for each scheme: `![…](images/light.png#only-light)` and `![…](images/dark.png#only-dark)`.

## Callouts that GitHub shows too

A page that is also read on GitHub, such as a README shown on the site, uses GitHub's form:

```markdown
> [!NOTE]
> The kind stands in capitals, or GitHub shows it as a plain quote.
```

- The plugin `[project.plugins.gh-admonitions]` turns it on and leaves the default Markdown extensions alone.
- `NOTE`, `TIP` and `WARNING` look like the boxes of the same name. The theme has no look for `IMPORTANT` and `CAUTION`.
  In a style sheet of your own:

```css
.md-typeset .admonition.important { background-color: #8250df1a; }
.md-typeset .important > .admonition-title::before {
  background-color: #8250df;
  mask-image: var(--md-admonition-icon--info);
}
.md-typeset .admonition.caution { background-color: #ff17441a; }
.md-typeset .caution > .admonition-title::before {
  background-color: #ff1744;
  mask-image: var(--md-admonition-icon--danger);
}
```

## Tabs

- Tabs with the same label change together on a page once the theme feature `content.tabs.link` is on.
- Every tab has an address, made from the heading above it and its label. Rename either and the address changes.

## Links with a preview

`[Setup](guide/setup.md#first-run){ data-preview }` shows the section when the pointer rests on the link. It works for
links to a heading on another page and needs `site_url`. The settings can turn it on for whole folders
(`https://zensical.org/docs/setup/navigation/index.md`, "Automatic previews").

## Glossary

Write the abbreviations once, outside `docs/`, and add the file to every page:

```markdown
*[HTR]: Handwritten text recognition
*[IIIF]: International Image Interoperability Framework
```

```toml
pymdownx.snippets.auto_append = ["includes/abbreviations.md"]
```

The line stands in `[project.markdown_extensions]`, next to `abbr = {}` and the rest of the set. The theme feature
`content.tooltips` replaces the browser's own tooltips.
