# Jira board index

Mirror of the ticket tree in Jira project **Quorum (KAN)**. The ticket tree is the source of truth; Sofia (`bmad-agent-po`) publishes changes and mirrors status back into each file's `tracker_status`.

| Ref | Jira | Title | Release |
| --- | --- | --- | --- |
| **E0** | [KAN-4](https://umeshshivakanthprojects.atlassian.net/browse/KAN-4) | Spike: de-risk the broker integration | mvp |
| 0.1 | [KAN-22](https://umeshshivakanthprojects.atlassian.net/browse/KAN-22) | Kite SDK, OAuth and REST smoke test on .NET 10 | mvp |
| 0.2 | [KAN-23](https://umeshshivakanthprojects.atlassian.net/browse/KAN-23) | WebSocket capacity and tick-shape measurement | mvp |
| **E1** | [KAN-5](https://umeshshivakanthprojects.atlassian.net/browse/KAN-5) | Foundation, app auth and broker connectivity | mvp |
| 1.1 | [KAN-24](https://umeshshivakanthprojects.atlassian.net/browse/KAN-24) | Monorepo scaffold, CI and local Docker stack | mvp |
| 1.2 | [KAN-25](https://umeshshivakanthprojects.atlassian.net/browse/KAN-25) | Clock, calendar and IST time handling | mvp |
| 1.3 | [KAN-26](https://umeshshivakanthprojects.atlassian.net/browse/KAN-26) | App user authentication with 2FA | mvp |
| 1.4 | [KAN-27](https://umeshshivakanthprojects.atlassian.net/browse/KAN-27) | Daily Kite connect and token store | mvp |
| 1.5 | [KAN-28](https://umeshshivakanthprojects.atlassian.net/browse/KAN-28) | Instrument catalogue sync | mvp |
| 1.6 | [KAN-29](https://umeshshivakanthprojects.atlassian.net/browse/KAN-29) | Settings store and health page v1 | mvp |
| 1.7 | [KAN-79](https://umeshshivakanthprojects.atlassian.net/browse/KAN-79) | Notification service (Telegram, web push, in-app) with retries (moved from 9.1; Jira parent still KAN-13) | mvp |
| **E2** | [KAN-6](https://umeshshivakanthprojects.atlassian.net/browse/KAN-6) | Market data engine | mvp |
| 2.1 | [KAN-30](https://umeshshivakanthprojects.atlassian.net/browse/KAN-30) | Market feed: tick ingest and reconnect | mvp |
| 2.2 | [KAN-31](https://umeshshivakanthprojects.atlassian.net/browse/KAN-31) | Session actor and options-chain window | mvp |
| 2.3 | [KAN-32](https://umeshshivakanthprojects.atlassian.net/browse/KAN-32) | Candle builder and multi-timeframe aggregation | mvp |
| 2.4 | [KAN-33](https://umeshshivakanthprojects.atlassian.net/browse/KAN-33) | Session lifecycle: seed, warm-up and day reset | mvp |
| 2.5 | [KAN-34](https://umeshshivakanthprojects.atlassian.net/browse/KAN-34) | Recorder and replay feed | mvp |
| 2.6 | [KAN-35](https://umeshshivakanthprojects.atlassian.net/browse/KAN-35) | ALL mode and index switching | mvp |
| 2.7 | [KAN-36](https://umeshshivakanthprojects.atlassian.net/browse/KAN-36) | Recorded-day importer from the legacy corpus | mvp |
| **E3** | [KAN-7](https://umeshshivakanthprojects.atlassian.net/browse/KAN-7) | Composite engine and options analytics | mvp |
| 3.1 | [KAN-37](https://umeshshivakanthprojects.atlassian.net/browse/KAN-37) | Eight factor calculators with explicit weights | mvp |
| 3.2 | [KAN-38](https://umeshshivakanthprojects.atlassian.net/browse/KAN-38) | Composite, EMA smoothing and labels | mvp |
| 3.3 | [KAN-39](https://umeshshivakanthprojects.atlassian.net/browse/KAN-39) | Signal confidence calculator | mvp |
| 3.4 | [KAN-40](https://umeshshivakanthprojects.atlassian.net/browse/KAN-40) | OI, PCR, max pain, walls and divergence | mvp |
| 3.5 | [KAN-41](https://umeshshivakanthprojects.atlassian.net/browse/KAN-41) | Gamma exposure, gamma risk and position Greeks | mvp |
| 3.6 | [KAN-42](https://umeshshivakanthprojects.atlassian.net/browse/KAN-42) | IV rank, expected move, pin risk, relative strength and correlation | mvp |
| 3.7 | [KAN-43](https://umeshshivakanthprojects.atlassian.net/browse/KAN-43) | Regime classifier with hysteresis and recommendation text | mvp |
| **E4** | [KAN-8](https://umeshshivakanthprojects.atlassian.net/browse/KAN-8) | Live cockpit UI | mvp |
| 4.1 | [KAN-44](https://umeshshivakanthprojects.atlassian.net/browse/KAN-44) | Realtime channel + client store | mvp |
| 4.2 | [KAN-45](https://umeshshivakanthprojects.atlassian.net/browse/KAN-45) | Decision strip + header | mvp |
| 4.3 | [KAN-46](https://umeshshivakanthprojects.atlassian.net/browse/KAN-46) | Factor / composite / recommendation widgets | mvp |
| 4.4 | [KAN-47](https://umeshshivakanthprojects.atlassian.net/browse/KAN-47) | Options analytics widgets (OI, OI change, gamma heatmap) | mvp |
| 4.5 | [KAN-48](https://umeshshivakanthprojects.atlassian.net/browse/KAN-48) | Information strip (global cues ticker moved to 10.1) | mvp |
| 4.6 | [KAN-49](https://umeshshivakanthprojects.atlassian.net/browse/KAN-49) | Layout customisation | mvp |
| 4.7 | [KAN-50](https://umeshshivakanthprojects.atlassian.net/browse/KAN-50) | Logs and history panels | mvp |
| **E5** | [KAN-9](https://umeshshivakanthprojects.atlassian.net/browse/KAN-9) | Chart workspace | mvp |
| 5.1 | [KAN-51](https://umeshshivakanthprojects.atlassian.net/browse/KAN-51) | Candles + intervals + history paging | mvp |
| 5.2 | [KAN-52](https://umeshshivakanthprojects.atlassian.net/browse/KAN-52) | VWAP bands, pivots, levels, walls, max pain | mvp |
| 5.3 | [KAN-53](https://umeshshivakanthprojects.atlassian.net/browse/KAN-53) | Volume profile panel + naked POCs + persistence | mvp |
| 5.4 | [KAN-54](https://umeshshivakanthprojects.atlassian.net/browse/KAN-54) | Volume / CVD sub-chart | mvp |
| 5.6 | [KAN-56](https://umeshshivakanthprojects.atlassian.net/browse/KAN-56) | Price alerts + prefs | mvp |
| **E6** | [KAN-10](https://umeshshivakanthprojects.atlassian.net/browse/KAN-10) | Price action and structure | mvp |
| 6.1 | [KAN-58](https://umeshshivakanthprojects.atlassian.net/browse/KAN-58) | PA primitives library (levels, indicators, patterns) | mvp |
| 6.2 | [KAN-59](https://umeshshivakanthprojects.atlassian.net/browse/KAN-59) | Brooks / Coulling / Natenberg / Connors voters | mvp |
| 6.3 | [KAN-60](https://umeshshivakanthprojects.atlassian.net/browse/KAN-60) | Swing / structure / MTF cascade (enforced) | mvp |
| 6.4 | [KAN-61](https://umeshshivakanthprojects.atlassian.net/browse/KAN-61) | HTF targets + liquidity stops | mvp |
| 6.5 | [KAN-62](https://umeshshivakanthprojects.atlassian.net/browse/KAN-62) | PA display panels | mvp |
| 6.6 | [KAN-55](https://umeshshivakanthprojects.atlassian.net/browse/KAN-55) | MTF strip + structure overlays (moved from 5.5) | mvp |
| **E7** | [KAN-11](https://umeshshivakanthprojects.atlassian.net/browse/KAN-11) | Signal engine with central gate | mvp |
| 7.1 | [KAN-63](https://umeshshivakanthprojects.atlassian.net/browse/KAN-63) | Signal model + store + ledger | mvp |
| 7.9 | [KAN-119](https://umeshshivakanthprojects.atlassian.net/browse/KAN-119) | Reversal Watch: banner, 30-minute contrarian block, alert (built after 7.1, before 7.2) | mvp |
| 7.2 | [KAN-64](https://umeshshivakanthprojects.atlassian.net/browse/KAN-64) | Central emission gate (MTF, reversal block, cooldown, time rules, warm-up, dedup) with suppression log | mvp |
| 7.3 | [KAN-65](https://umeshshivakanthprojects.atlassian.net/browse/KAN-65) | Validation gate PASS/FAIL/ABSTAIN (shared lib) | mvp |
| 7.4 | [KAN-66](https://umeshshivakanthprojects.atlassian.net/browse/KAN-66) | Rules signals + direction state machine | mvp |
| 7.5 | [KAN-67](https://umeshshivakanthprojects.atlassian.net/browse/KAN-67) | PA and non-directional signals + NO_TRADE | mvp |
| 7.6 | [KAN-68](https://umeshshivakanthprojects.atlassian.net/browse/KAN-68) | Exit manager (precision exits, invalidation, trailing) | mvp |
| 7.7 | [KAN-69](https://umeshshivakanthprojects.atlassian.net/browse/KAN-69) | Outcome resolution + feedback loop | mvp |
| 7.8 | [KAN-70](https://umeshshivakanthprojects.atlassian.net/browse/KAN-70) | Strategy plug-in contract + shadow mode | mvp |
| **E8** | [KAN-12](https://umeshshivakanthprojects.atlassian.net/browse/KAN-12) | Orders, positions and risk | mvp |
| 8.1 | [KAN-71](https://umeshshivakanthprojects.atlassian.net/browse/KAN-71) | Broker mock + order service (market, DAY, NFO) with fill reconciliation | mvp |
| 8.2 | [KAN-72](https://umeshshivakanthprojects.atlassian.net/browse/KAN-72) | Order ticket + confirmation UX | mvp |
| 8.3 | [KAN-73](https://umeshshivakanthprojects.atlassian.net/browse/KAN-73) | Pre-trade guards (time, kill switch, VIX, risk cap) | mvp |
| 8.4 | [KAN-74](https://umeshshivakanthprojects.atlassian.net/browse/KAN-74) | Trade book + broker sync | mvp |
| 8.5 | [KAN-75](https://umeshshivakanthprojects.atlassian.net/browse/KAN-75) | Auto exits (SL, target, trail, MIS 15:15, close-all) | mvp |
| 8.6 | [KAN-76](https://umeshshivakanthprojects.atlassian.net/browse/KAN-76) | Multi-leg strategies with leg-failure handling | mvp |
| 8.7 | [KAN-77](https://umeshshivakanthprojects.atlassian.net/browse/KAN-77) | Risk panel + kill-switch reset audit | mvp |
| 8.9 | [KAN-57](https://umeshshivakanthprojects.atlassian.net/browse/KAN-57) | Markers (trades, signals) (moved from 5.7; built before 8.8) | mvp |
| 8.8 | [KAN-78](https://umeshshivakanthprojects.atlassian.net/browse/KAN-78) | Live Kite orders from a static IP (phase 2 only) | mvp |
| **E9** | [KAN-13](https://umeshshivakanthprojects.atlassian.net/browse/KAN-13) | Alerts and reports | mvp |
| 9.2 | [KAN-80](https://umeshshivakanthprojects.atlassian.net/browse/KAN-80) | Alert rules (min confidence, cooldown, entry-only) | mvp |
| 9.3 | [KAN-81](https://umeshshivakanthprojects.atlassian.net/browse/KAN-81) | Scheduled reports (5-min snapshot, EOD summary) | mvp |
| **E10** | [KAN-14](https://umeshshivakanthprojects.atlassian.net/browse/KAN-14) | Pre-market and AI advisor | v1-1 |
| 10.1 | [KAN-82](https://umeshshivakanthprojects.atlassian.net/browse/KAN-82) | Global cues + FII/DII sources (with fallbacks) + cockpit ticker | v1-1 |
| 10.2 | [KAN-83](https://umeshshivakanthprojects.atlassian.net/browse/KAN-83) | Pre-market scorer + risk overrides + conflicts | v1-1 |
| 10.3 | [KAN-84](https://umeshshivakanthprojects.atlassian.net/browse/KAN-84) | Morning brief (LLM) + playbook UI | v1-1 |
| 10.4 | [KAN-85](https://umeshshivakanthprojects.atlassian.net/browse/KAN-85) | Shadow accuracy tracker | v1-1 |
| 10.5 | [KAN-86](https://umeshshivakanthprojects.atlassian.net/browse/KAN-86) | AI advisor (manual + rate-limited auto) + prompt versioning + logs + accuracy | v1-1 |
| **E11** | [KAN-15](https://umeshshivakanthprojects.atlassian.net/browse/KAN-15) | Journal, history and analytics | mvp |
| 11.1 | [KAN-87](https://umeshshivakanthprojects.atlassian.net/browse/KAN-87) | Journal CRUD + tags + context capture | mvp |
| 11.2 | [KAN-88](https://umeshshivakanthprojects.atlassian.net/browse/KAN-88) | Pull-from-Kite import | mvp |
| 11.3 | [KAN-89](https://umeshshivakanthprojects.atlassian.net/browse/KAN-89) | Trade history + filters + export | mvp |
| 11.4 | [KAN-90](https://umeshshivakanthprojects.atlassian.net/browse/KAN-90) | Analytics panel | mvp |
| **E12** | [KAN-16](https://umeshshivakanthprojects.atlassian.net/browse/KAN-16) | Backtest lab (parity-first) | v1-1 |
| 12.1 | [KAN-91](https://umeshshivakanthprojects.atlassian.net/browse/KAN-91) | Historical fetch + corpus integrity check (gaps, folder typos) | v1-1 |
| 12.2 | [KAN-92](https://umeshshivakanthprojects.atlassian.net/browse/KAN-92) | Replay runner on the live engine with injected clock | v1-1 |
| 12.3 | [KAN-93](https://umeshshivakanthprojects.atlassian.net/browse/KAN-93) | Premium-plane P&L + friction model | v1-1 |
| 12.4 | [KAN-94](https://umeshshivakanthprojects.atlassian.net/browse/KAN-94) | Results UI (cards, equity curve, trades) + export | v1-1 |
| 12.5 | [KAN-95](https://umeshshivakanthprojects.atlassian.net/browse/KAN-95) | Variants (ticks, edge filter, VPA) | v1-1 |
| **E13** | [KAN-17](https://umeshshivakanthprojects.atlassian.net/browse/KAN-17) | Data migration | v1-1 |
| 13.1 | [KAN-96](https://umeshshivakanthprojects.atlassian.net/browse/KAN-96) | SQL Server → new DB import (Desk tables) | v1-1 |
| 13.2 | [KAN-97](https://umeshshivakanthprojects.atlassian.net/browse/KAN-97) | Bulk HistoricalFixtures import (validated, deduped; extends the curated importer from 2.7) | v1-1 |
| 13.3 | [KAN-98](https://umeshshivakanthprojects.atlassian.net/browse/KAN-98) | File stores (prefs, schedules, outcomes, ledgers) import | v1-1 |
| **E14** | [KAN-18](https://umeshshivakanthprojects.atlassian.net/browse/KAN-18) | Equity platform and walls | ledger |
| 14.1 | [KAN-99](https://umeshshivakanthprojects.atlassian.net/browse/KAN-99) | Equity schema + wall enforcer + audit | ledger |
| 14.2 | [KAN-100](https://umeshshivakanthprojects.atlassian.net/browse/KAN-100) | ASM fetch job + banner | ledger |
| 14.3 | [KAN-101](https://umeshshivakanthprojects.atlassian.net/browse/KAN-101) | Ledger transfers (24-h cool-off, transactional) | ledger |
| 14.4 | [KAN-102](https://umeshshivakanthprojects.atlassian.net/browse/KAN-102) | Mode-switch speed bump | ledger |
| **E15** | [KAN-19](https://umeshshivakanthprojects.atlassian.net/browse/KAN-19) | SIP-Worthy | ledger |
| 15.1 | [KAN-103](https://umeshshivakanthprojects.atlassian.net/browse/KAN-103) | Fundamentals provider chain + cache | ledger |
| 15.2 | [KAN-104](https://umeshshivakanthprojects.atlassian.net/browse/KAN-104) | Screener form + verdict | ledger |
| 15.3 | [KAN-105](https://umeshshivakanthprojects.atlassian.net/browse/KAN-105) | New SIP draft + frozen thesis + print template + activation ritual | ledger |
| 15.4 | [KAN-106](https://umeshshivakanthprojects.atlassian.net/browse/KAN-106) | Active cards + L4/L5/L6 auto triggers | ledger |
| 15.5 | [KAN-107](https://umeshshivakanthprojects.atlassian.net/browse/KAN-107) | Quarterly review + 48-h exit | ledger |
| 15.6 | [KAN-108](https://umeshshivakanthprojects.atlassian.net/browse/KAN-108) | §5 case backtest | ledger |
| 15.7 | [KAN-109](https://umeshshivakanthprojects.atlassian.net/browse/KAN-109) | §6 sector scan + ranking + baselines + transitions | ledger |
| 15.8 | [KAN-110](https://umeshshivakanthprojects.atlassian.net/browse/KAN-110) | §7 multi-sector + digest | ledger |
| 15.9 | [KAN-111](https://umeshshivakanthprojects.atlassian.net/browse/KAN-111) | §8 schedules | ledger |
| 15.10 | [KAN-112](https://umeshshivakanthprojects.atlassian.net/browse/KAN-112) | Score history + top-picks widget | ledger |
| 15.11 | [KAN-113](https://umeshshivakanthprojects.atlassian.net/browse/KAN-113) | Annual journals (print) | ledger |
| **E16** | [KAN-20](https://umeshshivakanthprojects.atlassian.net/browse/KAN-20) | Trade Setups | ledger |
| 16.1 | [KAN-114](https://umeshshivakanthprojects.atlassian.net/browse/KAN-114) | Corpus banner + loss caps + resets | ledger |
| 16.2 | [KAN-115](https://umeshshivakanthprojects.atlassian.net/browse/KAN-115) | Scanner (5 setups + stage-1 rejects) | ledger |
| 16.3 | [KAN-116](https://umeshshivakanthprojects.atlassian.net/browse/KAN-116) | Entry form + rule strip + write-time walls | ledger |
| 16.4 | [KAN-117](https://umeshshivakanthprojects.atlassian.net/browse/KAN-117) | Open cards + stop-only-favourable + time-stop | ledger |
| 16.5 | [KAN-118](https://umeshshivakanthprojects.atlassian.net/browse/KAN-118) | Close + P&L + counters | ledger |
| 16.6 | [KAN-120](https://umeshshivakanthprojects.atlassian.net/browse/KAN-120) | SQL Server to Ledger tables import (split from 13.1) | ledger |
| **E17** | [KAN-21](https://umeshshivakanthprojects.atlassian.net/browse/KAN-21) | Research strategies via plug-ins | post-v1 |

Dependency links in Jira: E0 blocks E1, E1 blocks E14, 9.1 blocks 7.7.
