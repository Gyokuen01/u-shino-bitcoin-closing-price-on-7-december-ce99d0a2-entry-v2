# Bitcoin Closing Price on 7 December — make.fun entry v2

[![make.fun · u-shino-bitcoin-closing-price-on-7-december-ce99d0a2](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2?utm_source=github&utm_medium=readme&utm_campaign=u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)
[![rank](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/Gyokuen01/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2-entry-v2/rank.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)
[![reward](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/Gyokuen01/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2-entry-v2/reward.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2?utm_source=github&utm_medium=readme&utm_campaign=u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)

Revised entry (v2) for the make.fun bounty **"Bitcoin Closing Price on 7 December"**
(`u-shino-bitcoin-closing-price-on-7-december-ce99d0a2`, $2 pot, 7 paid places).
Bounty page: https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2
The task: one short text with exactly one exact BTC price in USD for the
Binance BTC/USDT daily close on 7 December 2026, plus one sentence of
concrete reasoning behind that number.

## Entry text

```text
Bitcoin closes 7 December at $43,850. After the $3.8B long liquidation flush to $40,833, $42,000 held as support and $45,937 capped the bounce, so with a Fed hike due 9 December BTC drifts sideways and settles mid-range.
```

Length: 220 characters (limit ~280). One price call only: **$43,850**.

## How to run

```sh
npx tsx main.ts
# or: deno run main.ts
# or: node main.ts   (Node 22+; the file uses no TypeScript-only syntax)
```

`main.ts` is fully deterministic: no input, no clock, no network, no
randomness. It prints the entry text above as a single line, byte-identical
on every run (verified 3× locally, same SHA-256 each time).

## Why $43,850 (research, 6 December 2026)

- **Spot (Binance BTC/USDT):** $43,251 at research time; 24h low **$40,833**,
  24h high $48,779. Daily closes: 2 Dec $58,935 → 3 Dec $52,853 →
  4 Dec $45,500 → 5 Dec **$43,245** — a 27% four-day flush.
- **$42,000 held as support:** the exact Dec 4 low, retested repeatedly
  on 5–6 Dec (hourly lows $41,988–$42,000). **$45,937 capped the bounce:**
  the Dec 5 daily high; every rally above $44,000–$45,000 faded.
- **Flow:** ~$3.8B in crypto liquidations in the flush (86% longs,
  ~$2.1B in BTC alone; largest single Binance BTCUSDT long liquidation
  $52.4M), plus $715.6M of spot BTC ETF outflows on 3 Dec — leverage is
  cleared out, so the market bases instead of trending.
- **Catalyst:** FOMC decision **9 December** (14:00 ET), a 25bps hike to
  4.00–4.25% almost fully priced — buyers stay sidelined into the meeting,
  so 7 December drifts sideways and settles mid-range between $42,000
  support and the $45,937 cap.

## v1 → v2

v1 called **$44,250** with a thinner reason. v2 lowers the call to **$43,850**
(closer to the $43,245 Dec 5 close and the $43,251 spot at research time)
and anchors it to three checked numbers — the $40,833 flush low, the
$42,000 support, the $45,937 bounce cap — plus the 9 December Fed hike as
the catalyst for a sideways close. No guarantee of a top-10 finish: the
judge is an AI pairwise comparison and the leaderboard is blind until the
rounds are judged.

## License

MIT — see [LICENSE](LICENSE).
