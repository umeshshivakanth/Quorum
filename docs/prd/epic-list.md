# 11. Epics (BMAD)
Sequenced so each epic leaves a deployable increment. Each story's acceptance criteria should reference the FR ids above. Epics 0–3 have full stories with acceptance criteria in `docs/prd/epic-*.md`. The other epics list their stories here; Sofia (BMAD v7 Product Owner) refines their ACs one epic ahead of development. **Tracking source of truth:** `_bmad-output/initiative-quorum-desk/` (BMAD v7 ticket tree), mirrored to Jira project KAN.

## 11.0 Owner tasks (only the owner can do these)

| # | Task | Needed by |
|---|---|---|
| O1 | Rotate every credential leaked in the legacy repo's `.env.example` (Kite API secret, Zerodha password, Anthropic key, Telegram bot token) | Now |
| O2 | In the Kite developer console: confirm the app, and register the redirect URL `https://localhost/api/v1/broker/callback` (verify in Story 0.1 that Kite accepts it) | Story 0.1 |
| O3 | Create or reuse the Telegram bot and chat id; create a new Anthropic API key for Quorum | Epic 9 / Epic 10 |
| O4 | Install Docker Desktop (WSL2); set it to start at login; turn off sleep 08:30–15:45 on trading days | Story 1.1 |
| O5 | Approve the first live API order (phase 2 only, after a static IP exists) | Story 8.8 |

## 11.1 MVP definition

- **MVP (Quorum Desk v1, phase 1 local):** Epics **0–9 and 11**. Live data, composite, analytics, chart, structure, gated signals, paper orders (mock broker), risk controls, alerts, journal and history.
- **v1.1:** Epics **10** (pre-market + AI), **12** (backtest lab), **13** (bulk legacy data migration).
- **Track 2 (Quorum Ledger):** Epics **14–16**. Can start after Epic 1.
- **Post-v1:** Epic **17** (research strategies as plug-ins). Phase-2 cloud move + live orders (Story 8.8) whenever the owner chooses.

**Epic 0 — Spike: de-risk the broker integration (1–2 days).** Kite .NET SDK on .NET 10, OAuth redirect to localhost, WebSocket instrument cap and tick shape. Output: a spike report and a go/no-go on the SDK.
- 0.1 Kite SDK + OAuth + REST smoke on .NET 10 · 0.2 WebSocket cap and tick-rate measurement.

**Epic 1 — Foundation, auth and broker connectivity.** Monorepo, CI with secret scanning, app login with 2FA, Kite OAuth connect and daily re-login UX (FR-AUTH-1..3,5), instrument sync, health page skeleton, IST clock abstraction (NFR-DET-1), settings store.
- 1.1 Monorepo scaffold, CI and local Docker stack · 1.2 Clock, calendar and IST time handling · 1.3 App user authentication with 2FA · 1.4 Daily Kite connect and token store · 1.5 Instrument catalogue sync · 1.6 Settings store and health page v1 · 1.7 Notification service (Telegram, web push, in-app) with retries (moved from 9.1).

**Epic 2 — Market data engine.** Streaming worker, subscriptions (index, future, options chain, VIX, sectors), candle builder 1m/5m/15m/1H/D, session state with day reset and warm-up registry, history seeding, tick persistence, reconnect.
- 2.1 Tick ingest + reconnect · 2.2 Options chain window + rolling + extra tokens · 2.3 Candle builder + MTF aggregation · 2.4 Session lifecycle (reset, warm-up, seed-before-emit) · 2.5 Time-series persistence + replay source (same interface as live) · 2.6 ALL mode · **2.7 Recorded-day importer (moved from 13.2): validate and import a curated set of legacy fixture days into Parquet for replay and parity tests.**

**Epic 3 — Composite engine and options analytics.** FR-TE-1..10, FR-OA-1..15, regime with hysteresis, recommendation text. Parity tests against today's fixtures.
- 3.1 Factor calculators (8) with explicit weights · 3.2 Composite + EMA + labels · 3.3 Confidence calculator (fixed agreement axis) · 3.4 OI/PCR/max pain/walls/divergence · 3.5 GEX + gamma risk + Greeks · 3.6 IV rank, expected move, pin risk, RS, correlation · 3.7 Regime classifier + hysteresis.

**Epic 4 — Live cockpit UI.** Dashboard widgets, realtime transport, staleness indicators, layout customisation, logs panel.
- 4.1 Realtime channel + client store · 4.2 Decision strip + header · 4.3 Factor / composite / recommendation widgets · 4.4 Options analytics widgets (OI, OI change, gamma heatmap) · 4.5 Information strip (global cues ticker moved to 10.1) · 4.6 Layout customisation · 4.7 Logs and history panels.

**Epic 5 — Chart workspace.** FR-CH-1..11.
- 5.1 Candles + intervals + history paging · 5.2 VWAP bands, pivots, levels, walls, max pain · 5.3 Volume profile panel + naked POCs + persistence · 5.4 Volume / CVD sub-chart · 5.6 Price alerts + prefs. (5.5 moved to 6.6, 5.7 to 8.9.)

**Epic 6 — Price action and structure.** FR-PA (core subset), FR-MTF-1..4, voting panel.
- 6.1 PA primitives library (levels, indicators, patterns) · 6.2 Brooks / Coulling / Natenberg / Connors voters · 6.3 Swing / structure / MTF cascade (enforced) · 6.4 HTF targets + liquidity stops · 6.5 PA display panels · 6.6 MTF strip + structure overlays (moved from 5.5).

**Epic 7 — Signal engine with central gate.** FR-SIG-1..20. Depends on Story 1.7 (notification service) for reversal-watch and signal alerts; 1.7 is built before 7.7.
- 7.1 Signal model + store + ledger · 7.2 Central emission gate (MTF, reversal block, cooldown, time rules, warm-up, dedup) with suppression log · 7.3 Validation gate PASS/FAIL/ABSTAIN (shared lib) · 7.4 Rules signals + direction state machine · 7.5 PA and non-directional signals + NO_TRADE · 7.6 Exit manager (precision exits, invalidation, trailing) · 7.7 Outcome resolution + feedback loop · 7.8 Strategy plug-in contract + shadow mode · 7.9 Reversal Watch: banner, 30-minute contrarian block, alert (FR-SIG-15; built after 7.1, before 7.2).

**Epic 8 — Orders, positions and risk.** FR-ORD-1..11.
- 8.1 Broker mock + order service (market, DAY, NFO) with fill reconciliation · 8.2 Order ticket + confirmation UX · 8.3 Pre-trade guards (time, kill switch, VIX, risk cap) · 8.4 Trade book + broker sync · 8.5 Auto exits (SL, target, trail, MIS 15:15, close-all) · 8.6 Multi-leg strategies with leg-failure handling · 8.7 Risk panel + kill-switch reset audit · 8.9 Markers (trades, signals) (moved from 5.7; before 8.8) · 8.8 **Phase 2 only:** live Kite orders from the static IP, algo tagging if required, first live order approved by the owner (O5). Until then, orders use `MockBroker`.

**Epic 9 — Alerts and reports.** FR-AL-1..5, EOD daily summary, PA/pivot snapshot. Delivered through the notification service, Story 1.7 (moved from 9.1).
- 9.2 Alert rules (min confidence, cooldown, entry-only) · 9.3 Scheduled reports (5-min snapshot, EOD summary).

**Epic 10 — Pre-market and AI advisor.** FR-PM-1..6, FR-AI-1..5.
- 10.1 Global cues + FII/DII sources (with fallbacks) + cockpit ticker · 10.2 Pre-market scorer + risk overrides + conflicts · 10.3 Morning brief (LLM) + playbook UI · 10.4 Shadow accuracy tracker · 10.5 AI advisor (manual + rate-limited auto) + prompt versioning + logs + accuracy.

**Epic 11 — Journal, history and analytics.** FR-JR-1..4, FR-TH-1..2, exports.
- 11.1 Journal CRUD + tags + context capture · 11.2 Pull-from-Kite import · 11.3 Trade history + filters + export · 11.4 Analytics panel.

**Epic 12 — Backtest lab (parity-first).** FR-BT-1..6.
- 12.1 Historical fetch + corpus integrity check (gaps, folder typos) · 12.2 Replay runner on the live engine with injected clock · 12.3 Premium-plane P&L + friction model · 12.4 Results UI (cards, equity curve, trades) + export · 12.5 Variants (ticks, edge filter, VPA).

**Epic 13 — Data migration.** FR-DATA-6.
- 13.1 SQL Server → new DB import (Desk tables) · 13.2 Bulk HistoricalFixtures import (validated, deduped; extends the curated importer from 2.7) · 13.3 File stores (prefs, schedules, outcomes, ledgers) import.

**Epic 14 — Equity platform and walls** (separate track; can run in parallel after Epic 1). FR-WALL-1..8, ASM, event calendar, corpus and ledger with transactions.
- 14.1 Equity schema + wall enforcer + audit · 14.2 ASM fetch job + banner · 14.3 Ledger transfers (24-h cool-off, transactional) · 14.4 Mode-switch speed bump.

**Epic 15 — SIP-Worthy.** FR-SIP-1..13.
- 15.1 Fundamentals provider chain + cache · 15.2 Screener form + verdict · 15.3 New SIP draft + frozen thesis + print template + activation ritual · 15.4 Active cards + L4/L5/L6 auto triggers · 15.5 Quarterly review + 48-h exit · 15.6 §5 case backtest · 15.7 §6 sector scan + ranking + baselines + transitions · 15.8 §7 multi-sector + digest · 15.9 §8 schedules · 15.10 Score history + top-picks widget · 15.11 Annual journals (print).

**Epic 16 — Trade Setups.** FR-TS-1..7.
- 16.1 Corpus banner + loss caps + resets · 16.2 Scanner (5 setups + stage-1 rejects) · 16.3 Entry form + rule strip + write-time walls · 16.4 Open cards + stop-only-favourable + time-stop · 16.5 Close + P&L + counters · 16.6 SQL Server to Ledger tables import (split from 13.1).

**Epic 17 (post-v1) — Research strategies via plug-ins.** CRT/FVG + auto-tuner, Hero/Zero + TripleGreen + exit cascade, Reversal entry, Kell, Absorption/CVD, TPO/AVWAP/POC paper ledgers, ensemble and attribution analyzers. Each strategy enters in **shadow** with its own ledger, and is promoted only with backtest–live parity evidence.
