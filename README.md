<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<p align="center">
  <img src="https://cloudcdn.pro/camt053/v1/logos/camt053.svg" alt="camt053 logo" width="128" />
</p>

<h1 align="center">camt053.com</h1>

<p align="center">
  The website for camt053, the Python library, CLI and REST API that read ISO 20022 camt.053, camt.052 and camt.054 bank statements and generate validated reversing entries. Built with the Static Site Generator (ssg) and the Statement theme.
</p>

<p align="center">
  <a href="https://github.com/sebastienrousseau/camt053.github.io/actions"><img src="https://img.shields.io/github/actions/workflow/status/sebastienrousseau/camt053.github.io/deploy-cloudflare.yml?style=for-the-badge&logo=github" alt="Build" height="28" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-Apache--2.0%20OR%20MIT-blue.svg?style=for-the-badge" alt="License: Apache-2.0 OR MIT" height="28" /></a>
</p>

---

## What this repository is

camt053.com introduces the [camt053](https://github.com/sebastienrousseau/camt053)
library: what it does, how to install it, the suite around it and how it
handles untrusted bank XML. The library's own manual and API reference
live at [docs.camt053.com](https://docs.camt053.com/), built from the
library repository.

## Build

The site is built with [ssg](https://github.com/sebastienrousseau/static-site-generator)
0.0.77, pinned in `mise.toml`:

```sh
mise install          # ssg, as pinned in mise.toml
make build            # build into public/ and run every check
make serve            # build, then serve on http://127.0.0.1:8000
```

`make build` fails on any of: the colour-token contrast gate
(`scripts/validate_contrast.py`, WCAG AAA text and 3:1 non-text in both
colour schemes), a dangling `#fragment`, an SRI hash that does not match
its file, ssg's quality gate, any `ssg audit` gate, or a non-canonical URL
(`scripts/check-seo.py`).

| Path | What it holds |
| :--- | :--- |
| `_posts/` | The pages, in Markdown with front matter |
| `_layouts/` | The Statement theme, copied from `themes/statement` in [ssg-themes](https://github.com/sebastienrousseau/ssg-themes.github.io) by `make theme-sync` |
| `static/` | Files published at the site root (the fonts) |
| `scripts/` | The post-build steps and checks `make build` runs |
| `worker/` | The Worker script that answers `/404` with a 404 status |
| `wrangler.jsonc` | The Cloudflare Workers configuration |
| `docs/WEBSITE-RUNBOOK.md` | The website standard's runbook for this site |

Images load only from [cloudcdn.pro](https://cloudcdn.pro/).

## Deploy

The site is served by Cloudflare Workers static assets
(`.github/workflows/deploy-cloudflare.yml`): a dry run on pull requests, a
preview Worker (`camt053-site-preview` on workers.dev) on `feat/**` pushes,
and the production Worker (`camt053-site`, route `camt053.com/*`) from `main`.
Production deploys only when the repository variable
`CAMT053_APEX_CUTOVER` is `true`.

## License

Dual-licensed under either of [Apache License, Version 2.0](LICENSE-APACHE)
or [MIT](LICENSE-MIT), at your option. The theme's PRISM design and the
Inter and JetBrains Mono fonts keep their own licences.
