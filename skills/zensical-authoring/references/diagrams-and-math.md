# Diagrams and formulas

## Diagrams

A fence named `mermaid` is drawn in the reader's browser by Mermaid 12:

````markdown
``` mermaid
flowchart LR
  scan[Scan] --> lines[Find lines] --> text[Read text]
```
````

- **Look at it in the browser.** The build does not read the diagram, so a syntax error shows only there.
- Flowcharts and sequence, state, class and entity-relationship diagrams take the site's font and colours in light and
  dark. Pie, gantt, journey, git and requirement diagrams keep Mermaid's own colours and are hard to read on a phone.
- A diagram is set up by front matter inside the fence. Own colours need `theme: base`, and have to be readable in both
  schemes:

````markdown
``` mermaid
---
config:
  theme: base
  themeVariables:
    pie1: "#4051b5"
    pie2: "#00897b"
---
pie showData
  "Handwritten" : 70
  "Printed" : 30
```
````

- If `[project.markdown_extensions]` exists, `pymdownx.superfences` must name the fence (`custom_fences`, as
  `uvx zensical new` writes it). Otherwise the diagram's source is shown.
- Mermaid is loaded from unpkg.com, unless the `privacy` plugin copies it into the site.

## Formulas

`$x^2$` in a sentence, and `$$ … $$` on lines of their own. The extension only marks formulas; a script draws them.
KaTeX is the smaller one:

```toml
[project]
extra_css = ["https://unpkg.com/katex@0/dist/katex.min.css"]
extra_javascript = [
  "javascripts/katex.js",
  "https://unpkg.com/katex@0/dist/katex.min.js",
  "https://unpkg.com/katex@0/dist/contrib/auto-render.min.js",
]
```

```js
// docs/javascripts/katex.js — document$ also fires after instant navigation
document$.subscribe(({ body }) => {
  renderMathInElement(body, {
    delimiters: [
      { left: "$$", right: "$$", display: true },
      { left: "$", right: "$", display: false },
      { left: "\\(", right: "\\)", display: false },
      { left: "\\[", right: "\\]", display: true },
    ],
  });
});
```

If `[project.markdown_extensions]` exists it needs `pymdownx.arithmatex.generic = true`. MathJax reads more of LaTeX, and
AsciiMath and MathML too: its setup is on `https://zensical.org/docs/authoring/math/index.md`.
