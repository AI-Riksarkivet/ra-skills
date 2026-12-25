# Templates

The theme's HTML is changed by files of the same name in a folder of your own:

```toml
[project.theme]
custom_dir = "overrides"
```

**Override a block of `main.html`** rather than a whole file: whole files have to be mended when the theme changes.

```html
<!-- overrides/main.html -->
{% extends "base.html" %}

{% block announce %}
  The new version is out. <a href="https://example.org/news/">What changed</a>
{% endblock %}

{% block extrahead %}
  {{ super() }}
  <meta name="robots" content="noindex">
{% endblock %}
```

- Blocks: `analytics`, `announce`, `config`, `container`, `content`, `extrahead`, `fonts`, `footer`, `header`, `hero`,
  `htmltitle`, `libs`, `outdated`, `scripts`, `site_meta`, `site_nav`, `styles`, `tabs`. `{{ super() }}` keeps what was
  in the block.
- **A partial** is replaced by `overrides/partials/<name>.html`. Copy the original of the version you run and change the
  copy. The originals are in `templates/` of the folder that this prints:
  `uvx --from zensical==0.1.8 python -c "import zensical_ui; print(zensical_ui.__path__[0])"`.
- **One page with its own template:** `template: start.html` in its front matter, and `overrides/start.html`. Free
  fields of the front matter are `page.meta.<name>` there.
- **Page not found:** `overrides/404.html`.
- The engine is MiniJinja. It has Jinja's syntax, filters and tests, and cannot call Python functions or methods.
- The bar of the block `announce` gets a button to close it from the theme feature `announce.dismiss`.

Longer recipes, on the site of the docs: comments with Giscus (`/docs/setup/comment-system/index.md`), analytics and a
feedback question (`/docs/setup/analytics/index.md`), a cookie question (`/docs/setup/data-privacy/index.md`).
