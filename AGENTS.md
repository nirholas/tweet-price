# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

tweet-price-charts correlates the X posts of @trythreews and @nichxbt with the $THREE/SOL price and publishes an interactive candlestick chart with each post as an avatar bubble.

- Live chart: https://nirholas.github.io/tweet-price/ (GitHub Pages from the repo root). `CNAME` names three.surf, which GitHub says is claimed by another Pages site, so three.surf serves a stale copy; do not point canonical URLs at it
- Source: https://github.com/nirholas/tweet-price
- Language: Node.js (ESM, no dependencies). Needs Node `^22.20.0` or `>=24.5.0`.
- License: none declared. Do not add one.

## Repository layout

- `generate.mjs`: the analyzer and chart generator. The HTML page is a template string in `buildChartHtml`
- `index.html`: the published chart. It must stay byte-identical to `out/chart.html`
- `out/`: generated `chart.html`, `chart.json`, `chart.csv`, plus an older `*-with-replies.*` run
- `data/`: scraped tweet JSON, the input
- `assets/`: avatars embedded into the chart as base64
- `sitemap.xml`, `llms.txt`, `llms-full.txt`: crawler files served from the Pages root (robots.txt has no effect on a project site)
- `.github/workflows/refresh.yml`: daily refresh workflow. Do not edit anything under `.github/workflows/`

## Setup

No install. The script imports only Node built-ins.

## Commands

| Task | Command |
|---|---|
| Rebuild chart, stats and CSV from `data/` | `npm run generate` |
| Same, after fetching fresh tweets from XActions | `npm run generate:fetch` |
| Syntax check | `node --check generate.mjs` |

There is no test or lint script. A rebuild calls the GeckoTerminal public API, which serves only the last 180 days of candles: a run today drops posts before 2026-05-15 from the statistics. Write trial runs to another `--out` path and do not overwrite the committed `out/chart.*` and `index.html` unless you mean to.

## Conventions

- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Head tags (title, description, canonical, Open Graph, JSON-LD) live in the `TEMPLATE` in `generate.mjs`, `index.html` and `out/chart.html`; change all three together.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/tweet-price/issues
- Questions and ideas: https://github.com/nirholas/tweet-price/discussions
- Security issues: report privately at https://github.com/nirholas/tweet-price/security/advisories/new, never in a public issue.
