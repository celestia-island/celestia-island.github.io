<p align="center"><img src="https://raw.githubusercontent.com/celestia-island/celestia-island.github.io/main/res/logos/celestia.webp" alt="Celestia Island" width="180"/></p>

<h1 align="center">Celestia Island</h1>

<div align="center">
<strong>The official website for Celestia Island</strong>
</div>

<br />

<div align="center">

[![License: SySL 1.0](https://img.shields.io/badge/license-SySL%201.0-blue)](LICENSE)
[![Deploy](https://img.shields.io/github/actions/workflow/status/celestia-island/celestia-island.github.io/deploy.yml?branch=main&label=Deploy)](https://github.com/celestia-island/celestia-island.github.io/actions/workflows/deploy.yml)
[![Website](https://img.shields.io/badge/site-celestia.world-blue)](https://celestia.world)

</div>

<br />

<div align="center">

**English** · [简体中文](docs/zh-Hans/about.md) · [繁體中文](docs/zh-Hant/about.md) · [日本語](docs/ja/about.md) · [한국어](docs/ko/about.md) · [Français](docs/fr/about.md) · [Español](docs/es/about.md) · [Русский](docs/ru/about.md)

</div>

The official website for [Celestia Island](https://github.com/celestia-island) at [celestia.world](https://celestia.world), built with Vue 3, Three.js, and UnoCSS.

## Development

```bash
pnpm install
pnpm dev
```

**Production build:**

```bash
python3 scripts/build.py
```

## Docker deployment

The site ships as a self-contained nginx image for the company website nodes.
Footer content is read from environment variables at **container start**, so
`.env` changes never require a rebuild:

```bash
cp .env.example .env   # set FOOTER_EXTRA (e.g. the ICP filing line)
docker compose up -d --build
```

| Variable          | Meaning                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------ |
| `FOOTER_EXTRA`    | Extra footer content rendered below the copyright line — one line per entry. Accepts a JSON array of `{ "title", "url" }` objects (each renders as a link, e.g. `[{"title":"ICP filing number","url":"https://beian.miit.gov.cn/"}]`), a JSON array of raw-HTML strings, or a single raw-HTML string. Injected into `index.html` at startup via `docker/entrypoint.sh`; omitted/empty on GitHub Pages renders nothing. |

The registry-publish lane (`.github/workflows/docker.yml`) was retired on
2026-11-21: it had never published (the repo has zero `v*` tags, and its
`main`-push arm was removed by the 2026-11-06 trigger-policy rework), while
production actually ships through **GitHub Pages** (`deploy.yml`), not a
pulled image. The Dockerfile and `docker compose` flow above stay for anyone
self-hosting; if a registry copy is ever needed again, re-introduce the lane
with a trigger that matches how it is actually released.

## License

Licensed under the [Synthetic Source License (SySL), Version 1.0](./LICENSE).
