# tweet-price-charts

tweet-price-charts is a zero-dependency Node.js script and a published web chart that line up every X post from @trythreews and @nichxbt against the $THREE price candles, plotting each post as an avatar bubble and measuring the price move 1, 4 and 24 hours afterwards. It is inspired by [rohunvora/tweet-price-charts](https://github.com/rohunvora/tweet-price-charts).

**Live chart:** https://nirholas.github.io/tweet-price/ (served by GitHub Pages from the root `index.html`; see the FAQ about `three.surf`).

## Quick start

Open the chart: visit https://nirholas.github.io/tweet-price/, or open `index.html` from a clone in any browser. All post data and avatars are baked into the file; it loads the TradingView `lightweight-charts` library from unpkg and asks GeckoTerminal for the latest price, so it needs network access.

Rebuild it from the committed tweet files (Node `^22.20.0` or `>=24.5.0`, no `npm install` needed):

```bash
git clone https://github.com/nirholas/tweet-price.git
cd tweet-price
npm run generate
```

`npm run generate` runs `generate.mjs` with `--own --chart` over the files in `data/`, writes `out/chart.html`, `out/chart.json` and `out/chart.csv`, and copies the chart to `index.html`. See [Rebuilding and its limits](#rebuilding-and-its-limits) before you overwrite the committed output.

## What's here

```
index.html          # the published chart (GitHub Pages root), a copy of out/chart.html
generate.mjs        # the analyzer and chart generator (Node, no dependencies)
data/               # scraped tweets (trythreews and nichxbt), input
assets/             # X avatars, embedded into the chart as base64
out/
  chart.html        # self-contained interactive chart (source of index.html)
  chart.json        # correlation stats (original posts only)
  chart.csv         # per-post detail: 1h/4h/24h returns
  *-with-replies.*  # an earlier run (2026-06-15) that also counted replies and retweets
```

## The chart

- $THREE/SOL candles with a **15m / 1h / 1d** toggle
- Every post as an **avatar bubble** on the candle it landed on (cyan border for @trythreews, magenta for @nichxbt, a triangle marks an announcement)
- Nearby posts **cluster** with a count badge so they do not overlap; clusters split as you zoom
- **Hover** a bubble for the tweet text, views, and the +1h, +4h and +24h price return
- **Click** a bubble to open the original tweet
- The right sidebar lists every post by 24h return; click one to jump the chart there

## How returns are measured

For each post at time *T*, the entry price is the $THREE hourly candle **close at or just before *T***. Then `+Nh = (close N hours after T - entry) / entry x 100`. The baseline is the same forward return measured from every hourly candle. Price history is hourly (and 15-minute for the chart) OHLCV from GeckoTerminal for the $THREE/SOL pump.swap pool, and a current snapshot comes from DexScreener.

## Key findings (original posts only, Apr 29 to Jun 18 2026, n=405)

From the committed `out/chart.json` (generated 2026-06-18). Medians are used because a memecoin's mean is dominated by fat-tail outliers.

| Window | Post median | Random-hour baseline | Edge | Win rate |
|--------|------------|----------------------|------|----------|
| +1h  | -1.25% | -0.47% | -0.78pp | 46% |
| +4h  | -1.30% | -1.50% | +0.20pp | 45% |
| +24h | **+9.07%** | +0.98% | **+8.09pp** | **61%** |

- **No instant pump.** The median post is flat to down at 1h; the positive 1h mean (+5.9%) comes from a few outliers.
- **A 24h signal in the median.** Posts precede a +9.1% median 24h move against +1.0% for a random hour, and 61% of posts were followed by a gain. The 24h mean tells the opposite story (post mean +22.0% against a +28.7% baseline mean), so the median result depends on a handful of large moves.
- **Announcements stand out.** The 72 announcement posts averaged +35.8% over 24h against +19.1% for the 328 routine posts.
- **Reach correlates weakly.** Views against 24h return r is 0.15, likes 0.07, and posts per day against daily return 0.06.

Caveats: overlapping 24h windows inflate significance; reverse causality (posting more around events) cannot be ruled out; one token in an uptrend regime. Suggestive, not causal.

## Rebuilding and its limits

The full command `npm run generate` runs:

```bash
node generate.mjs --accounts trythreews,nichxbt --own --chart \
  data/trythreews_tweets_2026-06-15.json \
  "data/nichxbt_tweets_2026-06-15.json" "data/nichxbt_tweets_2026-06-15 (1).json" "data/nichxbt_tweets_2026-06-15 (2).json" \
  "data/i_tweets_2026-06-15.json" "data/i_tweets_2026-06-15 (1).json" \
  --out out/chart
```

Flags: `--accounts a,b` restricts to owned handles, `--own` keeps original posts only (drops replies and retweets), `--chart` also writes the HTML, `--out <base>` sets the output prefix (default `out/chart`). `--fetch-tweets` pulls fresh tweets from a running XActions instance (`XACTIONS_URL`, default `http://localhost:3001`, plus `XACTIONS_COOKIE`; `npm run generate:fetch`). `--push-social` also POSTs the tweets to the three.ws Oracle social endpoint (`THREE_WS_URL`, default `https://three.ws`).

**Price history limit.** GeckoTerminal's free public API serves only the last 180 days of OHLCV. A rebuild today starts at 2026-05-15, so about half of the April and May posts cannot be scored and the statistics change. `generate.mjs` now prints a warning with the number of dropped posts. Write a trial run elsewhere (`--out /tmp/trial/chart`) and keep the committed `out/chart.*` and `index.html` if you want the full history.

## FAQ

### What is tweet-price-charts?

A Node.js script (`generate.mjs`) plus the chart it produces. It correlates the X posts of @trythreews and @nichxbt with the $THREE/SOL price and publishes an interactive candlestick chart with every post as an avatar bubble.

### Where is the live chart?

https://nirholas.github.io/tweet-price/, served from `index.html` in this repository by GitHub Pages. The `CNAME` file names `three.surf`, but GitHub reports that domain as already claimed by another Pages site, so `three.surf` currently serves an older copy of the chart. Use the `github.io` address until the domain is verified for this repository.

### How is the post return calculated?

Entry is the hourly close at or before the post. The +1h, +4h and +24h returns compare the close that many hours later to the entry. See [How returns are measured](#how-returns-are-measured).

### Which token and pool does it track?

$THREE, mint `FeMbDoX7R1Psc4GEcvJdsbNbZA3bfztcyDCatJVJpump`, through the pump.swap THREE/SOL pool `5ByL7MZoLABYnwMPZKPKjf4MGkZ7FeBzrAnos19Pre2z` on Solana.

### Do posts really move the price?

The data does not prove it. Posts are followed by a better-than-baseline median 24h move, but the 24h mean is below baseline, windows overlap, and cause and effect cannot be separated. See the caveats under Key findings.

### Does it need an API key or npm install?

No key and no install. Price data comes from GeckoTerminal's free public API and the script imports only Node built-ins. Tweet fetching with `--fetch-tweets` needs your own XActions instance.

### Why did my rebuild lose data?

GeckoTerminal's public API returns only the last 180 days of candles, so older posts cannot be scored. See [Rebuilding and its limits](#rebuilding-and-its-limits).

### How often is the chart updated?

The committed chart and statistics were generated on 2026-06-18 (`generatedAt` in `out/chart.json`). The page itself fetches the live price from GeckoTerminal each time it opens. The repository also defines a daily 06:00 UTC refresh workflow (`.github/workflows/refresh.yml`) that reruns `npm run generate`; run that command yourself to refresh by hand, subject to the 180-day limit above.

### Can I use it for another token?

The token mint and pool are constants at the top of `generate.mjs` (`THREE_MINT`, `POOL`); change them and the account handles and avatars (`assets/`) to chart something else.

### Can I reuse the code?

This repository has no LICENSE file, so no license is granted. Ask the author before reusing it.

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
