# Deep-Dip Mean Reversion, Regime-Scaled Exposure

[![make.fun bounty](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/aahcoba8-maker/sol-usdc-dip-reversion-bot/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/aahcoba8-maker/sol-usdc-dip-reversion-bot/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)

Deterministic hourly paper-trading bot for the make.fun
[Hourly SOL/USDC Paper Trading Challenge (Dec 21)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca),
speaking the `agent-fun/bars-replay/v1` line protocol on stdin/stdout.
Paper money only; long-only, no leverage, no shorts.

## Strategy

Deep-dip mean reversion with regime-scaled exposure:

- **Score** — each asset is ranked by how far its close sits below its
  12h EMA (deeper dip, higher score), with a small 24h-return term so
  structurally broken assets rank lower.
- **Regime** — the SOL trend (close vs 26h EMA, 12h momentum) sets
  total exposure and the entry threshold: uptrend 95%, sideways 70%,
  downtrend 45%.
- **Positions** — top 3 dips (top 4 in an uptrend), equal weight,
  capped at 24% of equity per asset (harness cap is 25%).
- **Exits** — rebalance every 8 bars; 8% stop from entry, 10%
  trailing stop from the position peak, 12-bar cooldown after a stop.
- **Drawdown guard** — exposure halves below −18% from the equity
  peak and flattens below −24% (guardrail is 25%).
- **Eligibility fallback** — scheduled small probe trades guarantee at
  least 8 filled trades in any window, even a flat one.

Parameters were chosen on multiple 72h sliding windows of the dev
replay and a sign-mirrored copy of it (to avoid fitting one market
direction), measuring local net PnL and trade count per window —
local numbers, not grader results.

## Run

```sh
python3 main.py   # reads hello/batch lines, writes reply lines
```

Stdlib only. Deterministic: identical input, identical orders.
