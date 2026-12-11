# 6. Components
## 6.1 Engine components

| Component | Responsibility | Ports from legacy |
|---|---|---|
| `MarketFeed` | Kite WebSocket: subscribe, reconnect with backoff, resubscribe, order updates; fans ticks into the actor mailboxes | `KiteStreamService` (+ `.Subscriptions`) |
| `InstrumentCatalog` | Daily dump sync, token resolution, lot sizes, chain windows | `InstrumentTokenResolver`, `.Instruments` |
| `SessionActor` | One per underlying. Mailbox of `Tick`, `CycleTimer` (30 s), `SlotBoundary` (5 m), `Command`, `DayBoundary`. Owns all mutable state; produces a `SessionSnapshot` per cycle | `MainViewModel.RunEngineCycle` (decomposed) |
| `CandleBuilder` | 1m base → 5m/15m/1h/1d aggregation; seeded from history | `PriceActionService.Candles*` |
| `FactorCalculators` | Eight pure calculators + composite + EMA + label | `TrendEngine`, `KiteStreamService.Metrics` |
| `OptionsAnalytics` | PCR, max pain, walls, ΔOI, divergence, GEX, IV rank, expected move, pin risk, Greeks | `.Metrics`, `.OrderFlow`, `OptionMath` |
| `PriceActionLib` | Pure indicator and pattern functions | `PriceActionService.*` (selectively) |
| `StructureEngine` | Swings, structure, MTF cascade, HTF levels, targets, liquidity stops | `Services/Structure/*` (nearly verbatim) |
| `Voting` | Brooks / Coulling / Natenberg / Connors voters | `Services/Voting/*` (verbatim) |
| `RegimeEngine` | Classifier + hysteresis | `Services/Regime/*` (verbatim) |
| `WarmupRegistry` | Each component declares requirements (bars, minutes, samples); exposes `IsWarm(component)` and `AllWarm` | new (audit #9) |
| `Strategies` | `IStrategy` plug-ins: `RulesStrategy`, `PaStrategy`, `NonDirectionalStrategy`, `NoTradeAdvisor`; later CRT, HeroZero, Reversal, … | split from `MainViewModel` |
| `EmissionGate` | The only path to a `Signal`. Ordered checks: warm-up → time rules/events/expiry → MTF (enforced) → reversal-watch block → entry cooldown → validation gate (PASS/FAIL/ABSTAIN) → dedup. Logs every suppression with a code | new, from `RunValidationGate`, `EntryCooldownTracker`, `EvaluateMtfForEmission` |
| `ExitManager` | SL/target/trailing/breakeven (on the **held** strike), invalidation, timed MIS exit 15:15, close-all | `MonitorStopLossAndTarget`, precision exits |
| `RiskManager` | Pre-trade guards, kill switch, VIX guard, per-trade cap, position sizing | `RiskConfig`, `ExecuteOrder` guards |
| `OrderService` | Idempotent commands → `IBroker`; reconciles fills from order updates; multi-leg with compensating action on leg failure | `PlaceKiteOrder`, `ExecuteStrategy` |
| `BrokerSync` | Pulls net positions every 60 s; marks closed positions | `FetchBrokerOrdersAsync`, `MarkClosedFromBroker` |
| `Recorder` | Writes FactorCycles, signals and suppressions to PG; archives raw ticks to Parquet per day | `TickHistoryLogger`, JSONL sinks |
| `ReplayHost` | Same `SessionActor`, fed by `ParquetReplayFeed` + `BarTimeClock`; used by the backtest jobs | new (audit #4) |

## 6.2 App components

| Component | Responsibility |
|---|---|
| `LiveRelay` | Subscribes to the Engine `StreamSession`, keeps the latest snapshot per index, fans out to SignalR groups with throttling |
| `CommandsApi` | REST → gRPC commands; enforces confirmation, idempotency, audit |
| `Identity` | Login, TOTP, sessions, lockout |
| `BrokerAuth` | Kite OAuth URL and callback; stores the encrypted token; pushes it to the Engine; 08:45 IST reminder notification if there is no valid token |
| `Notifications` | Outbox dispatcher: Telegram, web push, in-app; retries; delivery status |
| `PreMarket` | Global cues, flows history, scorer, AI brief, 15:35 outcome job |
| `AiAdvisor` | Prompt versions (files in the repo), rate-limited auto mode (trigger on state change, daily cap), cost tracking |
| `Journal`, `History`, `Analytics`, `Exports` | CRUD, Kite import, queries, CSV/XLSX/Parquet |
| `BacktestRunner` | Queues backtests; runs `ReplayHost` in a separate worker process (CPU isolation from the live engine) |
| `Ledger.*` | SIP, screener, sector scans, schedules, trade setups, corpus, transfers, ASM, journals, walls (ported from `Services/Equity/*`) |
| `Jobs` (Quartz) | Instrument sync 08:30; ASM 08:40 + manual; broker-login reminder 08:45; pre-market refresh 08:00–09:15 every 60 s; PM outcome 15:35; EOD summary 15:45; ledger executor every 60 s; user scan schedules; backups 02:00 |

## 6.3 Frontend components (feature folders)

`cockpit` (decision strip, factor panel, recommendation, signals, trade book, risk), `chart` (Lightweight Charts wrapper, overlays, volume profile pane, MTF strip, alerts), `options` (chain, OI/ΔOI, gamma heatmap via ECharts), `premarket`, `ai`, `journal`, `history`, `backtest`, `ledger/*`, `settings`, `health`, `logs`, `help` (MDX from `docs/help`). Shared: `live-store` (Zustand slices per index), `api` (generated client), `ui` (shadcn).
