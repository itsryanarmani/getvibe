# getvibe

getvibe.dev — the Vibe Suite: companions for agentic coding CLIs.

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License MIT"/></a>
  <a href="https://getvibe.dev"><img src="https://img.shields.io/badge/site-getvibe.dev-informational" alt="Live site getvibe.dev"/></a>
</p>

## Install

Clone the static site repository locally:

```bash
git clone https://github.com/itsryanarmani/getvibe.git && cd getvibe
```

## Quick start

Serve the static files locally with Python's built-in HTTP server:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080` in your browser. No build step or external dependencies are required.

## Why

Developers using agentic coding CLIs (Claude Code, Codex, Gemini) want small, local-first companion tools without dashboards or cloud accounts. getvibe.dev is the static hub for The Vibe Suite (`viberadio`, `vibemovie`, `vibelive`, `vibeshare`, `vibedonate`, `vibedate`, `vibeads`, `vibenotifications`, `vibecodereview`, plus `vibebrand`) so visitors can pick a tool and copy its install command in seconds.

## Usage

Browse the landing page at `index.html` or any tool subpage under `/<slug>/` (for example `/viberadio/`, `/vibecodereview/`, `/vibenotifications/`). Verify the live site responds over HTTP:

```bash
curl -sI https://getvibe.dev | head -n 1
```

## How it works

The site is a self-contained static site deployed to [getvibe.dev](https://getvibe.dev) with plain HTML, CSS (`styles.css`), per-tool subpages, `_headers`, `_redirects`, `sitemap.xml`, `llms.txt`, `llms-full.txt`, and `webmcp.json`. No external fonts, CDNs, or JavaScript frameworks are loaded at runtime.

## Contributing

See the organization [contributing guidelines](https://github.com/itsryanarmani/.github/blob/main/CONTRIBUTING.md), [code of conduct](https://github.com/itsryanarmani/.github/blob/main/CODE_OF_CONDUCT.md), and [security policy](https://github.com/itsryanarmani/.github/blob/main/SECURITY.md).

## License

[MIT](LICENSE)
