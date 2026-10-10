# tweet-price-charts

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/tweet-price?style=flat&logo=github)](https://github.com/nirholas/tweet-price/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/tweet-price?style=flat)](https://github.com/nirholas/tweet-price/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/tweet-price/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/tweet-price/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->


Correlates **$THREE** token price action with three.ws's X (Twitter) posts, and renders
an interactive TradingView-style chart with every post plotted as an avatar bubble on the
candles — inspired by [rohunvora/tweet-price-charts](https://github.com/rohunvora/tweet-price-charts).

## What's here

```
index.html          # ← the published chart (GitHub Pages root). copy of out/chart.html
generate.mjs        # the analyzer + chart generator (Node, zero deps)
data/               # scraped tweets (trythreews + nichxbt), input
assets/             # real X avatars, embedded into the chart as base64
out/
  chart.html        # self-contained interactive chart (source of index.html)
  chart.json        # correlation stats (original posts only)
  chart.csv         # per-post detail: 1h/4h/24h returns
  *-with-replies.*  # same, but including replies/retweets
```

**Live:** https://three.surf/ (served from root `index.html`).

## The chart (`out/chart.html`)

Self-contained — just open it in a browser (loads TradingView lightweight-charts from CDN;
all data + avatars are baked in).

- $THREE/SOL candles with **15m / 1h / 1d** toggle
- Every post as an **avatar bubble** on the candle it landed on
  (cyan border = @trythreews, magenta = @nichxbt, ▲ = announcement)
- Nearby posts **cluster** with a count badge so they don't overlap; clusters split as you zoom
- **Hover** a bubble → tweet text, views, and the actual +1h / +4h / +24h price return
- **Click** → opens the original tweet
- Right sidebar lists every post by 24h return; click to jump the chart there

## How returns are measured

For each post at time *T*, the entry price is the $THREE hourly candle **close at-or-just-before
*T***. Then `+Nh = (close N hours after T − entry) / entry × 100`. Price history is hourly
(and 15-minute for the chart) OHLCV from GeckoTerminal for the $THREE/SOL pump.swap pool.

## Key findings (original posts only, Apr 29 – Jun 15 2026, n=405)

Using **median** returns (a memecoin's mean is dominated by fat-tail outliers):

| Window | Post median | Random-hour baseline | Edge | Win rate |
|--------|------------|----------------------|------|----------|
| +1h  | −1.25% | −0.59% | −0.66pp | 46% |
| +4h  | −1.30% | −1.61% | +0.32pp | 45% |
| +24h | **+8.18%** | +1.87% | **+6.31pp** | **59%** |

- **No instant pump** — the median post is flat-to-down at 1h; the large *mean* is a few outliers.
- **Real 24h signal** — posts precede +8% vs +1.9% baseline, up 59% of the time.
- **Announcements drive it** — announcement posts: +35% avg / 24h vs +19% for routine posts.
- **Reach > frequency** — views↔24h return r≈0.15; posts-per-day↔daily return r≈0.04 (none).

Caveats: overlapping 24h windows inflate significance; reverse causality (we post more around
events) can't be ruled out; single token in an uptrend regime. Suggestive, not causal.

## Regenerate

```bash
node generate.mjs --accounts trythreews,nichxbt --chart \
  data/trythreews_tweets_2026-06-15.json \
  "data/nichxbt_tweets_2026-06-15.json" \
  "data/nichxbt_tweets_2026-06-15 (1).json" \
  "data/nichxbt_tweets_2026-06-15 (2).json" \
  "data/i_tweets_2026-06-15.json" \
  "data/i_tweets_2026-06-15 (1).json" \
  --out out/chart
```

Flags: `--accounts a,b` restrict to owned handles · `--own` original posts only (drop replies/RTs)
· `--chart` also emit the HTML · `--out <base>` output path prefix.

Price data: GeckoTerminal (free, no key). No mocks, no synthetic data.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/tweet-price&type=Date)](https://www.star-history.com/#nirholas/tweet-price&Date)

<!-- three.ws:growth -->
## Support the project

If tweet-price saves you time, **[star it on GitHub](https://github.com/nirholas/tweet-price)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=tweet-price%3A%20Interactive%20chart%20that%20correlates%20%24THREE%20token%20price%20action%20with%20X%20posts%2C%20plotting%20each%20post%20as%20an&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftweet-price) · [Share on Bluesky](https://bsky.app/intent/compose?text=tweet-price%3A%20Interactive%20chart%20that%20correlates%20%24THREE%20token%20price%20action%20with%20X%20posts%2C%20plotting%20each%20post%20as%20an%20https%3A%2F%2Fgithub.com%2Fnirholas%2Ftweet-price) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftweet-price) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftweet-price&t=tweet-price%3A%20Interactive%20chart%20that%20correlates%20%24THREE%20token%20price%20action%20with%20X%20posts%2C%20plotting%20each%20post%20as%20an) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftweet-price&title=tweet-price%3A%20Interactive%20chart%20that%20correlates%20%24THREE%20token%20price%20action%20with%20X%20posts%2C%20plotting%20each%20post%20as%20an)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/tweet-price` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/tweet-price/issues) or [start a discussion](https://github.com/nirholas/tweet-price/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/tweet-price)](https://github.com/nirholas/tweet-price/graphs/contributors)

<!-- /three.ws:growth -->
