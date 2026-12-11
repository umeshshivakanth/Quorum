# 2. Personas
| ID | Persona | Description | Primary modules |
|---|---|---|---|
| P1 | **Intraday options trader** (the owner, primary) | Trades NIFTY / BANKNIFTY / SENSEX weekly options from 09:15 to 15:30 IST. Wants a single screen that says direction, confidence, where the walls are and whether to stay out. Acts on signals manually. Uses Telegram on mobile when away from the desk. | Dashboard, Chart, Signals, Risk, Alerts, AI advisor |
| P2 | **Systematic researcher** (the owner, after hours) | Replays history, compares strategies, tunes thresholds, reads JSONL/CSV logs in pandas, writes audits. Needs determinism and export. | Backtest, logs/exports, shadow ledgers, analytics |
| P3 | **Long-horizon SIP investor** (the owner, quarterly) | Runs monthly single-stock SIPs under a 6-layer exit framework. Wants friction against panic: printed templates, 48-h exit cool-off, frozen thesis. | Equity: SIP-Worthy, screener, sector scans, journals |
| P4 | **Swing trader** (the owner, weekly) | Trades 1–30-day setups from a separate corpus with 1.5% risk per trade and daily/weekly loss caps. Paper mode by default. | Equity: Trade Setups, scanner, ledger |
| P5 | **Operator / self-hoster** [I] | Deploys, rotates secrets, does the daily broker login, watches health. In single-user mode this is the same person. | Admin, health, settings |

[GAP] There is no evidence of a second human user anywhere. All personas are the owner in different modes. If the web app is meant for others, personas P6 (subscriber/viewer) and P7 (admin) are needed, along with the regulatory work in §0.5.
