# Personal website

This site is built with [Zensical](https://zensical.org/) and managed with
[uv](https://docs.astral.sh/uv/). Page sources live in `docs/`; site settings
are in `zensical.toml`.

## Local development

Install the project dependencies and start the live preview:

```sh
uv sync
uv run zensical serve
```

Build the static site into `site/`:

```sh
uv run zensical build --clean
```

## Deployment

The GitHub Actions workflow builds and deploys the site to GitHub Pages when
changes are pushed to `master` or `main`. In the repository's **Settings → Pages**, set
the build and deployment source to **GitHub Actions**.

Page sources live directly under `docs/`. Images, papers, and the current CV
PDF are kept under `docs/assets/`. The CV
PDF is a static file and is not generated from the Markdown sources.
