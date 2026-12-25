# Publish and check

## What to run

- Name the version: `uvx zensical@0.1.8`. `uvx zensical` takes the newest that it finds, which may differ between your
  computer and CI.
- Start from an empty runner. The makers advise against caching `.cache/` in CI for now.
- Run `zensical` from the folder of `zensical.toml`: included files are looked up from where the command runs.

## Check a pull request

A strict build, and a link check over the result, which finds what the strict build passes: dead `nav` entries, HTML
links, links in included files, missing stylesheets and logos. Put your site's address into `--remap`: full addresses of
the site, as a README has them, are then looked up in the build.

```yaml
# .github/workflows/docs-check.yml
name: Docs check
on: pull_request      # without `paths`: pages may show code from anywhere in the repo
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v10.4.2
      - run: uvx zensical@0.1.8 build --strict
      - uses: lycheeverse/lychee-action@v2
        with:
          args: >-
            --offline --include-fragments --index-files index.html --exclude-path '404\.html$'
            --remap 'https://my-org.github.io/my-project/(.*) file://${{ github.workspace }}/site/$1'
            --root-dir ${{ github.workspace }}/site ${{ github.workspace }}/site
```

The same on your own computer:

```bash
docker run --rm -v "$PWD/site:/site:ro" lycheeverse/lychee --offline --include-fragments --no-progress \
  --index-files index.html --exclude-path '404\.html$' --root-dir /site \
  --remap 'https://my-org.github.io/my-project/(.*) file:///site/$1' /site
```

`404.html` is left out because its links start with the path in `site_url`.

## GitHub Pages

`uvx zensical new` writes this as `.github/workflows/docs.yml`. In the repository's settings, Pages must be published
from "GitHub Actions".

```yaml
name: Documentation
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/configure-pages@v6
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v10.4.2
      - run: uvx zensical@0.1.8 build --strict
      - uses: actions/upload-pages-artifact@v5
        with:
          path: site
      - uses: actions/deploy-pages@v5
        id: deployment
```

Versions as of December 2026: take the newest major, and pin by commit where the repository does so. The site is at
`https://<owner>.github.io/<repo>/`, which is also its `site_url`. A repository that publishes from a `gh-pages` branch
keeps that way; the build steps are the same.

## GitLab Pages

```yaml
# .gitlab-ci.yml
pages:
  stage: deploy
  image: ghcr.io/astral-sh/uv:python3.13-bookworm-slim
  script:
    - uvx zensical@0.1.8 build --strict
  pages:
    publish: site
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
```

In the project's settings, untick "Use unique domain" under Pages, and set who may see it under General, Visibility.

## Third parties

With the default settings a reader's browser asks

- Google for the fonts, on every page,
- unpkg.com for Mermaid, on a page with a diagram,
- cdn.jsdelivr.net for every emoji (`:smile:`); icons (`:lucide-check:`) are in the page,
- GitHub for stars and the latest release, where `repo_url` is on GitHub.

The plugin `privacy` copies the first three into the site when it is built:

```toml
[project.plugins.privacy]
assets_exclude = ["cdn.plyr.io/*"]      # the video player; leave this out if a page shows a video
```

- That adds about 8 MB to the site, and a page loads only what it uses.
- The build needs the network, and a file that cannot be fetched fails a strict build. The video player brings
  advertising scripts along that a firewall may block: hence the second line.
- The question to GitHub stays. Without `repo_url` it is gone, and so is the edit button.

## Preview from elsewhere

- From a container or another machine: `zensical serve -a 0.0.0.0:8000`.
- Behind a reverse proxy: also `--external-origin https://docs.example.org`, or the server answers 400. The proxy passes
  on `Host`, `Origin` and WebSockets. A path in front of the site comes from `site_url`, not from this option.
- The preview has no login and is not made for the public.
