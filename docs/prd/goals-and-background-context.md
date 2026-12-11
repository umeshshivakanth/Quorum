# 1. Goals and background context
## 1.1 Background [C/D]

OptionsTrendDesk is a single-user Windows desktop "trading desk" built by the owner for Indian index options (weekly expiries) and, later, a disciplined equity-investing framework. It connects to **Zerodha Kite Connect** for live ticks, historical candles, positions and orders. It computes a multi-factor trend **composite** every 30 s plus a large set of price-action, options-flow and structure detectors. It emits **trade signals** (BUY CE / BUY PE / non-directional strategies / NO_TRADE), alerts on **Telegram**, can **place market orders** after manual confirmation and **auto-exit** on SL, target or time, and logs everything to SQL Server, JSON/JSONL, CSV and Excel for later analysis and backtesting. An optional **Claude** advisor reviews each snapshot. A separate **EQUITY** tab implements a rules-and-walls framework for monthly single-stock SIPs and short-horizon swing trades.

Size [C]: about 60k lines of C# in the main project, about 8.2k lines of XAML in `MainWindow.xaml`, a 12.6k-line `MainViewModel.cs` (god class, partially split into partials), 1,558 xUnit tests, 5 EF Core migrations, 468 commits (Sep 2025 to Jun 2026).

## 1.2 Goals for the web rebuild

- G1. Give the trader the same **decision support** for intraday index options (composite, options analytics, price action, structure, signals) in a browser, with live updates at most 1–2 s behind the broker tick stream.
- G2. Make signals **trustworthy and auditable**: one gated emission path, warm-up and day-reset, deterministic replay, and identical logic in live and backtest.
- G3. Keep the **risk controls** (kill switch, VIX guard, time rules, per-trade cap, MIS auto-exit) and **human-in-the-loop** order placement.
- G4. Keep the **equity framework's** discipline mechanics (walls, cool-offs, frozen thesis, journals) with proper transactional integrity.
- G5. Run unattended on a server (always on through market hours) without a Windows desktop, while staying compliant with broker and regulator rules.
- G6. Make research features (new strategies, shadow ledgers, auto-tuners) **pluggable**, so they can be added after v1 without touching the core.

## 1.3 Non-goals (v1, proposed)

- Fully automated (unattended) order entry. The source app never auto-enters either; only exits are automatic.
- Multi-broker support. Kite only.
- Public multi-tenant SaaS (pending Q1).
- Re-implementing every experimental detector (see §4 dispositions).

## 1.4 Change log

| Date | Version | Description | Author |
|---|---|---|---|
| 2026-12-11 | 0.1 | Initial draft from code analysis | Claude |
| 2026-12-11 | 0.2 | Owner accepted §13 recommendations; product named Quorum | Claude |
| 2026-12-11 | 0.3 | Engine runtime corrected to .NET 10 LTS | Claude |
| 2026-12-11 | 0.4 | PO checklist fixes: owner tasks, MVP line, Epic 0, fixture import moved to 2.7, local-Docker hosting, NFR-REL-4 phased | Claude |
