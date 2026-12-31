# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-31T07:03:24+00:00 · 3 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| hk | 全球低估值 | 1 | 0 | – | – | 0 | – | – |
| in | 全球低估值 | 1 | 0 | – | – | 0 | – | – |
| tw | 全球低估值 | 1 | 0 | – | – | 0 | – | – |

## Latest session

- **asia** finished 2026-12-31T07:03:00+00:00: 3/13 strategies ok (2 skipped)
  - cn balanced_alpha: failed stale CN snapshot quote_date 2026-12-30 < 2026-12-31
  - cn blue_chip_income: failed stale CN snapshot quote_date 2026-12-30 < 2026-12-31
  - cn capital_heat: failed stale CN snapshot quote_date 2026-12-30 < 2026-12-31
  - cn dual_low: failed stale CN snapshot quote_date 2026-12-30 < 2026-12-31
  - cn low_volatility_quality: failed stale CN snapshot quote_date 2026-12-30 < 2026-12-31
  - cn momentum_quality: failed stale CN snapshot quote_date 2026-12-30 < 2026-12-31
  - cn oversold_reversal: failed stale CN snapshot quote_date 2026-12-30 < 2026-12-31
  - cn quality_value: failed stale CN snapshot quote_date 2026-12-30 < 2026-12-31
  - cn shrink_pullback: failed stale CN snapshot quote_date 2026-12-30 < 2026-12-31
  - cn volume_breakout: failed stale CN snapshot quote_date 2026-12-30 < 2026-12-31

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
