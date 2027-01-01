# Contractual Arbitrage, Rights & CEF Spread Research Knowledge Base

## Target Domain
Empirical falsification of **Rule-Bound Contractual Payout Schedules** written inside SEC filings (`N-2`, `424B2`, `8-K`, `DEFM14A`, `S-4`) — excluding strategies already live in `scanner_live_80.py`.

## Core Contractual Niches to Test
1. **Closed-End Fund (CEF) Rights Offerings & Subscription Discounts (`N-2` / `424B2` / `8-K`):** Pre-ex-rights run-up vs. post-ex-rights drop/recovery when a CEF offers shares at 85%-95% of NAV or market price.
2. **Preferred Stock & Baby-Bond (`$25` Par) Called-for-Redemption Mispricings (`8-K`):** Testing whether retail sellers dump called `$25.00`-par preferreds/baby bonds below `Par + Accrued Dividend` before redemption date.
3. **Contingent Value Rights (CVRs) & Late-Stage Small-Cap Merger Spreads (`DEFM14A` / `8-K`):** Late-stage definitive all-cash mergers (`< 30` days to regulatory/shareholder vote, `< $300M` deal size) measuring deal-break risk vs. spread capture.
4. **Split-Off / Exchange-Offer Odd-Lot Priority Variations (`S-4` / `8-K`):** Parent-subsidiary exchange offers with `< 100`-share odd-lot priority exemptions (excluding standard `SC TO-I` self-tenders).

## Explicit Exclusions (DO NOT RE-TEST)
- Standard `SC TO-I` odd-lot self-tenders, `SC 13E-3` going-private cash-outs, and `8-K` 1-share reverse-split round-ups (already live in `scanner_live_80.py`).

## Mandatory Guardrails
- **Realism Gates:** Account for T+1 settlement lockup, broker reorg fee (`$0` Fidelity), realistic proration/haircuts, `20-35 bps` slippage, `< $2,000` Fidelity cash account, long-only.
- **Zero Look-Ahead:** Entry strictly AFTER SEC filing `acceptanceDateTime`.
- **Kill Gates:** `OOS (2025-2026) Events >= 60`, `OOS Profit Factor >= 1.30`, `date-clustered t-stat >= 2.5`, `Control Diff >= +0.25%`, `top1_trade_profit_share <= 0.40`.
