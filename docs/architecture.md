# Quorum — Fullstack Architecture Document

| Field | Value |
|---|---|
| Version | 0.2 (hosting: local Docker first, cloud later) |
| Date | 2026-12-11 |
| Inputs | `docs/prd.md` v0.2 (decisions in §13 accepted by the owner) |
| Author | Claude (BMAD Architect role) |
| Scope | Quorum Desk (intraday index options) first; Quorum Ledger (equity) as a second track on the same platform |

## 0. Decisions that changed or sharpened the PRD

Read these first. Each one challenges something in the PRD or in the legacy app.

1. **.NET 10, not .NET 8.** The PRD says ".NET 8 engine". .NET 8 and .NET 9 reached end of support on **10 November 2026** ([.NET blog](https://devblogs.microsoft.com/dotnet/dotnet-8-9-end-of-support/), [support policy](https://dotnet.microsoft.com/platform/support/policy/dotnet-core)), so the legacy desktop app is already on an unpatched runtime. Quorum targets **.NET 10 LTS**. PRD §10 is updated to match.
2. **Two processes, not microservices.** For a single-user, self-hosted product, microservices would be pure overhead. But one process is also wrong: deploying a UI fix must not restart the stateful market session mid-day. So the split is: an **Engine** process (stateful, restarts only outside market hours) and an **App** process (API, web, jobs, Ledger; restart any time). They talk over gRPC on localhost or the Docker network. This reuses the gRPC idea from the legacy `docs/docker-migration.md`.
3. **The single-writer session actor is the main fix for the audit's thread-safety findings.** All mutable market state for one index is owned by one actor that processes one event at a time: tick, timer cycle, command. No locks, no tick-thread races. Live and replay feed the **same** actor, through a clock and feed that can be swapped.
4. **Static IP is a hard constraint for live orders, which affects the local-Docker phase.** The owner chose to host on local Docker first and pick a cloud provider later. That is fine for everything **except live order placement**: a home broadband IP is usually dynamic, so it can't be whitelisted reliably. While on local Docker, Quorum runs with `MockBroker` for orders (paper mode), and real orders are placed by hand in Kite. Live API orders are switched on only once the stack runs somewhere with a static IP: a cloud host, or a static-IP add-on from the home ISP. **Original note:** Zerodha requires a whitelisted static IP for API **order placement** since 1 April 2026 (1 primary + 1 optional secondary IP; the whitelist can change only **once per calendar week**). Market data and read APIs work from any IP ([Zerodha support](https://support.zerodha.com/category/trading-and-markets/general-kite/kite-api/articles/static-ip)). So:
   - Only the Engine sends orders, and it must egress through the whitelisted IP.
   - A local development machine without that IP must run against `MockBroker` for orders.
   - Migrating to a new VPS must be planned around the once-a-week rule.
5. **TimescaleDB is optional at v1.** One user and three indices make about 1 GB/year of 1-min candles and factor cycles. Plain PostgreSQL with declarative partitioning handles that. Add TimescaleDB only if compression or continuous aggregates are needed. Raw ticks are **not** stored in the DB: they go to compressed daily Parquet files in object storage for replay.

---

## 1. Introduction

This document defines Quorum's full architecture: the engine, backend, frontend, data and deployment. It is the single source of truth for AI-driven development (BMAD Dev and SM agents). Stories should cite sections of this document and FR/NFR ids from the PRD.

**Starter template:** none. It is a greenfield monorepo. The legacy repo `OptionsTrendDesk` is a **read-only reference**: pure functions and test scenarios get ported, by deliberate choice, story by story.

### 1.1 Change log

| Date | Version | Description | Author |
|---|---|---|---|
| 2026-12-11 | 0.1 | Initial architecture | Claude |
| 2026-12-11 | 0.2 | Owner decision: host on local Docker now; cloud provider (Azure or other) later | Claude |

---

## 2. High-level architecture

### 2.1 Technical summary

Quorum is a **modular monolith split into two deployable processes**, running in Docker Compose. **Phase 1 (decided):** Docker Desktop on the owner's machine. **Phase 2:** the same Compose stack on a cloud host (Azure or another provider), with a static IP:

- **Quorum.Engine** is a .NET 10 worker that owns the Kite WebSocket feed and runs one **session actor per index**. Each actor builds candles, computes the composite and options analytics, runs detectors and strategy plug-ins, passes every candidate signal through a **single emission gate**, manages automatic exits and places orders through a broker abstraction. It publishes state snapshots and events over gRPC server streaming.
- **Quorum.App** is an ASP.NET Core 10 host. It serves the React SPA and the REST API, relays engine streams to browsers over **SignalR**, runs scheduled jobs (Quartz.NET) and hosts the **Ledger** (equity) domain.
- **PostgreSQL 18** holds relational and time-series data. **S3-compatible object storage** holds tick archives, exports, AI prompt logs and backups.
- The **browser** gets a throttled, diff-based live stream. Order actions are commands with confirmation and idempotency keys.

This meets the PRD goals:
- G1 live cockpit: SignalR at 1–2 s latency.
- G2 trustworthy signals: actor model, injected clock, one gate, identical replay.
- G3 risk controls: implemented in the engine, enforced before the broker call.
- G5 always on: Docker on a VPS, with the static IP for compliance.

### 2.2 Platform and infrastructure

| Choice | Decision |
|---|---|
| Host, phase 1 (now) | **Docker Desktop on the owner's Windows machine** (WSL2 backend). Access via `https://localhost` (Caddy internal CA). No provider or domain needed |
| Host, phase 2 (later) | Provider-neutral: any India-region host with a **static public IPv4** for egress. Azure option: Central India region, a Linux VM (or Azure Container Apps with a NAT Gateway + static public IP), Azure Database for PostgreSQL Flexible Server, Blob Storage, Key Vault. Not chosen yet |
| Orchestration | Docker Compose (no Kubernetes) |
| Reverse proxy and TLS | Caddy (automatic HTTPS) |
| Object storage | Phase 1: MinIO container (S3 API). Phase 2: Azure Blob (via an S3-compatible adapter or the Azure SDK behind `IObjectStore`) or S3/R2 |
| DNS | Phase 1: none (`localhost`). Phase 2: owner's domain |
| Backups | Phase 1: nightly `pg_dump` to a host folder that the owner's cloud drive syncs. Phase 2: managed DB backups or pgBackRest to object storage |

### 2.3 Repository structure

Monorepo (`umeshshivakanth/Quorum`). .NET solution plus a pnpm workspace for the web app. Contracts are shared by generating TypeScript from protobuf and OpenAPI. See §11 for the tree.

### 2.4 Architecture diagram

```mermaid
graph LR
  subgraph Browser
    SPA[React SPA]
  end
  subgraph VPS["VPS (Mumbai, static IP)"]
    Caddy[Caddy TLS]
    subgraph App["Quorum.App (ASP.NET Core 10)"]
      API[REST API]
      Hub[SignalR Hub]
      Jobs[Quartz jobs]
      Ledger[Ledger domain]
    end
    subgraph Engine["Quorum.Engine (.NET 10 worker)"]
      Feed[Kite WS feed]
      SA1[Session actor NIFTY]
      SA2[Session actor BANKNIFTY]
      SA3[Session actor SENSEX]
      Gate[Emission gate]
      Exec[Order + exit manager]
      Broker[IBroker: Kite / Mock]
    end
    PG[(PostgreSQL 18)]
  end
  OBJ[(Object storage)]
  Kite[Zerodha Kite Connect]
  TG[Telegram]
  LLM[Anthropic API]
  Ext[NSE / niftyindices / Screener / Yahoo]

  SPA -- HTTPS / WSS --> Caddy --> API & Hub
  Hub -- gRPC stream --> Engine
  API -- gRPC commands --> Engine
  Feed --> SA1 & SA2 & SA3 --> Gate --> Exec --> Broker --> Kite
  Kite -- ticks / order updates --> Feed
  Engine --> PG
  App --> PG
  Engine & App --> OBJ
  Engine & App --> TG
  App --> LLM
  Jobs --> Ext
```

### 2.5 Architectural patterns

- **Modular monolith (two hosts):** bounded modules (Market, Signals, Execution, Research, Ledger, Identity) with project-level boundaries enforced by architecture tests. *Rationale:* single user, small ops budget, clean seams if a split is ever needed.
- **Actor per market session:** a `System.Threading.Channels` mailbox plus a single consumer loop. *Rationale:* removes the race class found by the audit (#10) and makes replay deterministic.
- **Pure functional core, imperative shell:** factor calculators, detectors, gates and resolvers are pure functions over an immutable `SessionSnapshot`. I/O lives only in hosts and adapters. *Rationale:* testability, parity with backtest, easy porting of legacy pure services.
- **Ports and adapters:** `IBroker`, `IMarketFeed`, `IClock`, `INotifier`, `IFundamentalsSource`, `IFlowsSource`, `ILlm`. *Rationale:* mock broker for dev, swappable scraped sources.
- **Strategy plug-ins:** `IStrategy` returns candidates, never side effects; shadow or live mode is set per strategy. *Rationale:* PRD FR-SIG-20; defers research engines safely.
- **Outbox pattern** for alerts and audit: events are written to the DB in the same transaction as state, and a dispatcher delivers them with retries. *Rationale:* fixes swallowed Telegram failures (audit #19).
- **Server-driven UI state:** the engine is the source of truth, and the browser holds a projection updated from snapshots and diffs. *Rationale:* no business logic duplicated in TypeScript.

---

## 3. Tech stack

Pin exact patch versions in `Directory.Packages.props` and `package.json` at scaffold time. The versions below are the major/minor lines to adopt.

| Category | Technology | Version | Purpose | Rationale |
|---|---|---|---|---|
| Runtime | .NET | 10 LTS | Engine + App | Supported to Nov 2028; reuses legacy C# logic |
| Language (backend) | C# | 14 | All backend | — |
| Web framework | ASP.NET Core | 10 | REST, SignalR, static SPA | First-party, SignalR built in |
| Engine ↔ App IPC | gRPC (Grpc.AspNetCore) | current for .NET 10 | Snapshot streaming, commands | Typed, streaming, from legacy Docker plan |
| Scheduling | Quartz.NET | 3.x | Jobs (ASM, scans, EOD, ledger executor) | Persistent schedules, misfire handling |
| ORM | EF Core + Npgsql | 10 | Relational access, migrations | Legacy uses EF Core; easy entity port |
| Database | PostgreSQL | 18 | All persistent data | Mature, partitioning, JSONB |
| Time-series ext. | TimescaleDB | optional, add later | Compression / aggregates | Only if data volume justifies it (§0.5) |
| Object storage | S3 API (R2/S3/MinIO) | — | Tick Parquet, exports, prompt logs, backups | Cheap, durable |
| Columnar files | Parquet.Net | 5.x | Tick and research exports | pandas-friendly (researcher persona) |
| Broker SDK | Zerodha KiteConnect .NET | latest | REST + WebSocket | Official SDK. **Verify it supports .NET 10 and current API changes**; fall back to a thin own client if not |
| Logging | Serilog → OpenTelemetry | — | Structured logs | — |
| Observability | OpenTelemetry + Grafana LGTM (self-hosted) or Seq | — | Metrics, traces, logs | Single container for one user |
| Auth | ASP.NET Core Identity + TOTP 2FA, cookie auth | 10 | App login | Same-origin SPA, no token juggling |
| Secrets at rest | ASP.NET Data Protection (keys in DB, encrypted) | 10 | Kite access token, API keys | — |
| Frontend language | TypeScript | 5.x | SPA | — |
| Frontend framework | React | 19 | SPA | Ecosystem, charting libraries |
| Build | Vite | current | Dev server, bundling | — |
| Routing | TanStack Router | 1.x | Type-safe routes | — |
| Server data | TanStack Query | 5.x | REST cache | — |
| Live state | Zustand | 5.x | Snapshot projection from SignalR | Fine-grained subscriptions, minimal re-render |
| Realtime client | @microsoft/signalr | current | Live stream | Matches server |
| UI kit | Tailwind CSS 4 + shadcn/ui (Radix) | — | Components | Accessible primitives, dark theme |
| Financial charts | TradingView Lightweight Charts | 5.x | Candles, overlays, markers | Apache-2.0 (needs a TradingView attribution link); v5 has custom series and panes ([release notes](https://tradingview.github.io/lightweight-charts/docs/release-notes)) |
| Other charts | Apache ECharts | 5.x | OI-by-strike, heatmaps, equity curves | Handles heatmaps and bars well |
| Grids | TanStack Table (+ virtual) | 8.x | Chains, trade book, history | Headless, light |
| Backend tests | xUnit v3 + Verify + Testcontainers | — | Unit, snapshot, integration | Legacy tests are xUnit |
| Frontend tests | Vitest + Testing Library | — | Unit/component | — |
| E2E | Playwright | — | Critical flows | — |
| Architecture tests | ArchUnitNET or NetArchTest | — | Module boundary rules | Keeps the monolith modular |
| CI/CD | GitHub Actions + GHCR | — | Build, test, image, deploy | Repo is on GitHub |
| Secret scanning | gitleaks (CI) + GitHub secret scanning | — | Block leaked credentials | Lesson from the legacy repo |
| IaC | Docker Compose + an Ansible playbook (or a shell bootstrap) | — | Reproducible VPS | Terraform would be overkill for one box |

---

## 4. Domain and data models

Core domain types, shared conceptually between C# and TypeScript (TS is generated from proto/OpenAPI).

### 4.1 Market (Engine)

- **Instrument**: token, exchange, tradingsymbol, underlying, type (INDEX/FUT/CE/PE), strike, expiry, lotSize, tickSize. Synced daily from the Kite dump.
- **Candle**: underlying, timeframe (1m/5m/15m/1h/1d), openTime (UTC), OHLC, volume (futures volume for indices), oi.
- **SessionSnapshot** (immutable, one per cycle): sessionId, asOf, spot, future, vix, candles by TF (ring buffers), chain (per strike: CE/PE LTP, OI, ΔOI, IV, greeks), profiles (VWAP, VP), structure per TF, warm-up status.
- **FactorCycle**: sessionId, asOf, the eight factor scores, rawComposite, composite (EMA), label, confidence and its breakdown, gammaRisk, regime, gate inputs. One row per 30-s cycle.
- **SignalCandidate**: strategyId, direction, instrument hint, reasons, evidence, invalidation, targets.
- **Signal** (after the gate): id, candidate, gate verdict (passed/suppressed + reason codes), mode (live/shadow), lifecycle (EMITTED → ACTIVE → EXITED / INVALIDATED / EXPIRED), outcome.
- **GateVerdict**: per check `{name, result: PASS|FAIL|ABSTAIN, detail}`, required vs passed, final decision.

### 4.2 Execution (Engine)

- **Order**: id (idempotency key), signalId?, brokerOrderId, tradingsymbol, side, qty, product, type, status (PENDING → SENT → OPEN → COMPLETE / REJECTED / CANCELLED), avgFillPrice, timestamps, origin (MANUAL / AUTO_EXIT / STRATEGY_LEG).
- **Position**: tradingsymbol, qty, avgPrice, ltp, unrealised/realised P&L, SL, target, trailing state, highWaterMark, source (APP / BROKER_SYNC), mode (live/paper).
- **RiskState** (per day): dailyPnl, consecutiveLosses, openCount, killSwitch {halted, reason, at, resetBy}, vix guard state.

### 4.3 Research (Engine/App)

- **StrategyLedgerEntry**: strategyId, mode, signal, resolution (R on the premium plane, ₹ after friction).
- **Recommendation**: source (RULES/PA/AI), payload, resolution.
- **AiAdviceLog**: promptVersion, model, inputHash, prompt URI (object storage), response, parsed advice, cost, latency.

### 4.4 Ledger (App)

Port the legacy entities nearly as-is (PRD §6): `SipPosition`, `SipTransaction`, `FundamentalSnapshot`, `ExitTriggerLog`, `FilledTemplate`, `TradingCorpus` (+ **xmin concurrency token**), `TradeSetup`, `TradePosition`, `TradeJournalEntry`, `EventCalendarEntry`, `LedgerTransfer`, `WallAuditEntry`, `AsmListEntry`. New entities: `SectorScan`, `SectorScanRow`, `ScoreHistory`, `ScanSchedule` (moved from JSON files into the DB).

### 4.5 Shared

- **JournalEntry** (options journal, legacy fields), **PriceAlert**, **ChartPreference**, **Setting** (key, JSON value, version, changedBy, changedAt), **AuditEvent** (cannot be altered), **OutboxMessage**, **User**.

---

## 5. API specification

### 5.1 gRPC: App ↔ Engine (`proto/engine.proto`)

```proto
service EngineControl {
  rpc GetStatus(Empty) returns (EngineStatus);                    // sessions, warm-up, broker, feed lag
  rpc StreamSession(StreamRequest) returns (stream SessionEvent); // snapshot first, then diffs and events
  rpc PlaceOrder(PlaceOrderCommand) returns (CommandResult);      // idempotency_key required
  rpc ExecuteStrategy(StrategyCommand) returns (CommandResult);   // multi-leg with leg-failure policy
  rpc ClosePosition(CloseCommand) returns (CommandResult);
  rpc CloseAll(CloseAllCommand) returns (CommandResult);
  rpc ResetKillSwitch(ResetCommand) returns (CommandResult);      // needs a reason, audited
  rpc SetActiveIndex(IndexCommand) returns (CommandResult);       // incl. ALL mode
  rpc ApplySettings(SettingsVersion) returns (CommandResult);     // risk changes rejected mid-session unless confirmed
  rpc UpdateBrokerSession(BrokerToken) returns (CommandResult);   // after the daily OAuth
}
// SessionEvent oneof: Snapshot | FactorCycle | ChainDelta | CandleUpdate | SignalEvent |
//   GateSuppression | OrderEvent | PositionEvent | RiskEvent | ReversalWatch | AlertEvent | Health
```

### 5.2 SignalR hub (`/hubs/live`), browser-facing

- Server → client: `snapshot(index, SessionSnapshotDto)`, `cycle(FactorCycleDto)`, `candle(CandleDto)`, `chain(ChainDeltaDto)`, `signal(SignalDto)`, `order(OrderDto)`, `position(PositionDto)`, `risk(RiskStateDto)`, `alert(AlertDto)`, `health(HealthDto)`.
- Client → server: `subscribe(index | "ALL")`, `unsubscribe`. **No order commands over SignalR.** Orders go through REST so they get CSRF protection, idempotency and audit.
- Throttling: ticks are coalesced to ≤4 updates/s per widget group; the chain is sent as deltas.

### 5.3 REST (`/api/v1`, OpenAPI generated)

| Area | Endpoints (abridged) |
|---|---|
| Auth | `POST /auth/login`, `POST /auth/2fa`, `POST /auth/logout`, `GET /me` |
| Broker | `GET /broker/login-url`, `GET /broker/callback` (Kite redirect), `GET /broker/status` |
| Orders | `POST /orders` (Idempotency-Key header, `confirm=true` required), `POST /strategies/execute`, `POST /positions/{id}/close`, `POST /positions/close-all`, `GET /orders`, `GET /positions` |
| Risk | `GET /risk`, `POST /risk/kill-switch/reset` |
| Signals | `GET /signals?from&to&source&status`, `GET /signals/{id}` (incl. gate verdict), `GET /suppressions` |
| Market | `GET /candles?underlying&tf&from&to`, `GET /cycles?...`, `GET /instruments/search` |
| Chart | `GET/PUT /chart-prefs/{underlying}`, `GET/POST/DELETE /price-alerts` |
| Pre-market | `GET /premarket/today`, `POST /premarket/refresh`, `GET /premarket/accuracy` |
| AI | `POST /ai/advice` (manual), `GET /ai/advice`, `GET /ai/accuracy`, `PUT /ai/settings` |
| Journal | CRUD `/journal`, `POST /journal/import-kite` |
| History | `GET /recommendations`, `GET /analytics/summary`, `GET /exports/{kind}?format=csv|xlsx|parquet` |
| Backtest | `POST /backtests` (async job), `GET /backtests/{id}`, `GET /backtests/{id}/trades`, `POST /history/fetch` |
| Ledger | `/ledger/sips`, `/ledger/sips/{id}/review|pause|resume|trim|begin-exit|confirm-exit`, `/ledger/screener`, `/ledger/snapshots`, `/ledger/sector-scans`, `/ledger/schedules`, `/ledger/trades`, `/ledger/scanner`, `/ledger/corpus`, `/ledger/transfers`, `/ledger/asm`, `/ledger/journals/{year}/{sip|trade}` |
| Admin | `GET /health`, `GET/PUT /settings`, `GET /audit`, `GET /logs` |

Errors follow RFC 9457 `application/problem+json` with a `code` (e.g. `RISK_KILL_SWITCH`, `ORDER_TIME_RULE`, `WALL_SYMBOL_OVERLAP`).

---

## 6. Components

### 6.1 Engine components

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

### 6.2 App components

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

### 6.3 Frontend components (feature folders)

`cockpit` (decision strip, factor panel, recommendation, signals, trade book, risk), `chart` (Lightweight Charts wrapper, overlays, volume profile pane, MTF strip, alerts), `options` (chain, OI/ΔOI, gamma heatmap via ECharts), `premarket`, `ai`, `journal`, `history`, `backtest`, `ledger/*`, `settings`, `health`, `logs`, `help` (MDX from `docs/help`). Shared: `live-store` (Zustand slices per index), `api` (generated client), `ui` (shadcn).

---

## 7. External APIs

| API | Base | Auth | Used by | Limits / notes |
|---|---|---|---|---|
| Kite Connect REST | `api.kite.trade` | API key + daily access token | Engine (orders, quotes, history, positions), App (OAuth, journal import) | Orders only from the whitelisted static IP. Respect the SDK's documented rate limits. Historical calls are rate-limited, so queue them |
| Kite WebSocket | `ws.kite.trade` | same | Engine | Instrument cap per connection: keep the chain window plus held positions plus sectors under it; verify the current cap |
| Kite OAuth | `kite.zerodha.com/connect/login` | API key | App | Redirect URL `https://app.<domain>/api/v1/broker/callback`, registered in the Kite developer console |
| NSE FII/DII | `nseindia.com/api/fiidiiTradeReact` | cookie warm-up | App job | Unofficial; likely blocked from datacentre IPs → `IFlowsSource` with manual-entry fallback (PRD Q7) |
| NSE ASM CSV | `nsearchives.nseindia.com/...` | none | App job | Fallback to the older domain; cache last good |
| niftyindices CSVs | `niftyindices.com/IndexConstituent/*` | none | App job | Weekly refresh is enough |
| Screener.in | `screener.in/company/{sym}` | none (scrape) | App (Ledger) | ToS risk; concurrency 2, cache 7 days; behind `IFundamentalsSource` |
| Yahoo Finance | `query1/2.finance.yahoo.com` | crumb | App | Unofficial; global cues only; degrade gracefully |
| Anthropic Messages | `api.anthropic.com` | API key | App | Model id in settings; prompt caching for the system prompt |
| Telegram Bot | `api.telegram.org` | bot token | App outbox | Retries with backoff |

---

## 8. Core workflows

### 8.1 Daily start

```mermaid
sequenceDiagram
  participant Q as Quartz (App)
  participant U as User
  participant A as App
  participant K as Kite
  participant E as Engine
  Q->>A: 08:30 instrument sync
  Q->>U: 08:45 "Connect Kite" push/Telegram (if no valid token)
  U->>A: Click Connect → redirect to Kite login (user enters password + 2FA at Zerodha)
  K->>A: callback?request_token
  A->>K: generate session (api secret)
  A->>E: UpdateBrokerSession(token)
  E->>K: WS connect, subscribe, seed history
  E-->>A: Status: SEEDING → WARMING → READY
  Note over E: No emission until READY (all warm-up requirements met)
```

### 8.2 Engine cycle (every 30 s, inside the session actor)

1. `CycleTimer` message is dequeued, then `clock.Now` is read (injected).
2. Build a `SessionSnapshot` from owned state (candles, chain, VWAP/VP, futures depth, flows cache).
3. Factor calculators run, then the composite + EMA + label, then confidence.
4. Options analytics, structure and MTF, regime.
5. Each enabled strategy is asked for `IStrategy.Evaluate(snapshot)` → candidates.
6. `EmissionGate.Evaluate(candidate, snapshot, riskState)` → a Signal or a suppression record.
7. `ExitManager.Evaluate(positions, snapshot)` → exit commands → `OrderService`.
8. `Recorder` writes the cycle, signals and suppressions (one transaction plus the outbox).
9. Publish `FactorCycle` + events to stream subscribers.

On a 5-min slot boundary, the actor also snapshots OI/LTP for flow deltas and the OI/PCR series. At `DayBoundary`, `ResetForNewSession()` runs on every component, deterministically.

### 8.3 Manual order

`Browser → POST /orders (Idempotency-Key, confirm=true)` → `App` checks auth and writes the audit → `gRPC PlaceOrder` → `RiskManager` guards (time rules, kill switch, VIX, per-trade cap, lot size) → `OrderService` stores the PENDING order → `IBroker.Place` → `SENT` → Kite order update → `COMPLETE` with avg fill → `Position` created with SL/target computed from the **fill price** → event → SignalR. A rejection at any step returns problem+json with a code. Nothing is sent twice for the same key.

### 8.4 Replay / backtest

`POST /backtests {range, strategies, settingsVersion}` → a job runs in the **backtest worker** container: `ReplayHost` builds a `SessionActor` with `BarTimeClock` + `ParquetReplayFeed` + `MockBroker` + `FrictionModel`, and with the **same** gate and strategies → results are written to PG → UI. Parity test: replaying a recorded live day must reproduce the live FactorCycles and signals bit for bit (NFR-DET-2).

### 8.5 Ledger transfer (Wall #2)

Request → a `LedgerTransfer` row in PENDING with `executesAt = now + 24h` → the executor job every 60 s selects due rows `FOR UPDATE SKIP LOCKED` → **one transaction**: mark EXECUTED, update the `TradingCorpus` balance (concurrency token), write the audit and outbox → commit. Cancel is allowed only while PENDING and before `executesAt`.

---

## 9. Database schema (PostgreSQL)

Schemas per module: `identity`, `market`, `signals`, `execution`, `research`, `ledger`, `app`.

Key tables (DDL abridged; EF Core migrations are authoritative):

```sql
-- market
create table market.instrument (token bigint primary key, exchange text, tradingsymbol text, underlying text,
  kind text, strike numeric, expiry date, lot_size int, tick_size numeric, as_of date not null);
create table market.candle (underlying text, tf text, open_time timestamptz, o numeric, h numeric, l numeric,
  c numeric, volume bigint, oi bigint, primary key (underlying, tf, open_time)) partition by range (open_time);
create table market.factor_cycle (session_id uuid, as_of timestamptz, underlying text, spot numeric,
  scores jsonb, raw_composite numeric, composite numeric, label text, confidence numeric,
  gamma_risk text, regime text, warm boolean, schema_version int, primary key (underlying, as_of))
  partition by range (as_of);
create table market.oi_snapshot (underlying text, as_of timestamptz, put_oi bigint, call_oi bigint, pcr numeric,
  primary key (underlying, as_of));

-- signals
create table signals.signal (id uuid primary key, session_id uuid, strategy_id text, mode text, source text,
  direction text, instrument jsonb, confidence numeric, reasons jsonb, gate jsonb, invalidation jsonb,
  targets jsonb, status text, emitted_at timestamptz, closed_at timestamptz, outcome jsonb);
create table signals.suppression (id bigserial primary key, session_id uuid, strategy_id text, at timestamptz,
  direction text, reason_code text, detail jsonb);

-- execution
create table execution.order (id uuid primary key, idempotency_key text unique, signal_id uuid null,
  broker_order_id text, tradingsymbol text, side text, qty int, product text, type text, status text,
  avg_fill numeric, origin text, created_at timestamptz, updated_at timestamptz);
create table execution.position (...);  create table execution.risk_day (...);

-- app
create table app.outbox (id bigserial primary key, kind text, payload jsonb, created_at timestamptz,
  attempts int default 0, delivered_at timestamptz null, last_error text);
create table app.audit_event (id bigserial primary key, at timestamptz, actor text, action text, data jsonb);
-- audit_event: INSERT-only role; UPDATE/DELETE revoked
create table app.setting (key text, version int, value jsonb, changed_by text, changed_at timestamptz,
  primary key (key, version));
```

Ledger tables port the legacy EF entities, adding: `unique (symbol, as_of_date)` on `fundamental_snapshot` and `asm_list_entry`; the PostgreSQL `xmin` row-version on `trading_corpus`; FKs with `on delete restrict`.

Retention: candles and cycles kept indefinitely (small); suppressions 2 years; tick Parquet in object storage indefinitely (lifecycle to cold tier after 90 days).

---

## 10. Frontend architecture

- **State:** the server state lives in TanStack Query (REST). The live state is a Zustand store with one slice per underlying, updated only by the SignalR client. Components subscribe with selectors, so a tick re-renders only the widgets that changed.
- **Routing:** `/` cockpit, `/chart/:underlying`, `/options/:underlying`, `/premarket`, `/ai`, `/journal`, `/history`, `/backtest`, `/ledger/*`, `/settings`, `/health`, `/logs`, `/help/*`. Auth guard on the root.
- **Cockpit layout:** a CSS grid with draggable/resizable widgets (`react-grid-layout`); the layout is persisted via `/chart-prefs`-style user settings. A decision strip is pinned on top.
- **Charts:** a wrapper component around Lightweight Charts v5 with typed overlay plugins (VWAP bands, levels, markers, volume profile as a custom series or side pane). Overlays are data-driven from snapshot fields; there is no indicator math in the browser.
- **Order UX:** the ticket opens a confirmation dialog showing guards evaluated by the server (dry-run endpoint `POST /orders?dryRun=true`), then sends. Keyboard shortcuts need a second confirm.
- **Staleness:** every live value carries `asOf`; a shared `<Fresh>` wrapper dims it and shows its age when it is past its cadence (NFR-UX-3).
- **Accessibility:** bull and bear use colour **plus** a glyph (▲/▼); WCAG AA contrast in the dark theme.
- **Mobile:** read-only routes (`/m`) for the decision strip, signals, positions and alerts.

---

## 11. Unified project structure

```
Quorum/
├─ .github/workflows/        ci.yml, deploy.yml, codeql.yml
├─ deploy/                   docker-compose.yml, compose.dev.yml, Caddyfile, bootstrap.sh, backup/
├─ docs/                     prd.md, architecture.md, adr/, help/ (MDX user guides), stories/
├─ proto/                    engine.proto
├─ src/
│  ├─ Quorum.Engine.Core/    pure domain: candles, factors, analytics, structure, voting, regime,
│  │                         strategies (IStrategy), gate, exits, risk rules, IClock, warm-up
│  ├─ Quorum.Engine.Host/    worker: MarketFeed, SessionActor, OrderService, Recorder, gRPC server
│  ├─ Quorum.Broker.Abstractions/  IBroker, IMarketFeed
│  ├─ Quorum.Broker.Kite/    Kite REST/WS adapter
│  ├─ Quorum.Broker.Mock/    simulated fills, slippage, rejections (dev + backtest)
│  ├─ Quorum.Replay/         ParquetReplayFeed, BarTimeClock, FrictionModel, backtest runner
│  ├─ Quorum.Data/           EF Core DbContexts per schema, migrations
│  ├─ Quorum.Ledger.Core/    equity domain (ported Services/Equity, pure where possible)
│  ├─ Quorum.App/            ASP.NET Core: REST, SignalR, Identity, Jobs, Notifications, AI, PreMarket, Ledger API
│  └─ Quorum.Contracts/      DTOs shared by App/Engine (proto-generated + OpenAPI)
├─ tests/
│  ├─ Quorum.Engine.Core.Tests/    unit (ported legacy scenarios)
│  ├─ Quorum.Parity.Tests/         golden-day replays vs recorded/legacy outputs
│  ├─ Quorum.Integration.Tests/    Testcontainers Postgres, mock broker
│  ├─ Quorum.Architecture.Tests/   module boundary rules
│  └─ e2e/                         Playwright
├─ web/                      React SPA (Vite): src/features/*, src/live/, src/api/ (generated), src/ui/
├─ tools/legacy-import/      one-off importer: SQL Server + HistoricalFixtures → Postgres/Parquet
├─ Directory.Packages.props
├─ Quorum.sln
└─ package.json / pnpm-workspace.yaml
```

Boundary rules (enforced by architecture tests): `Engine.Core` references nothing but BCL; `Ledger.Core` does not reference `Engine.*`; only `Engine.Host` references `Broker.Kite`; `App` talks to the Engine only through `Contracts`/gRPC.

---

## 12. Development workflow

- Prereqs: .NET 10 SDK, Node 22 LTS + pnpm, Docker.
- `docker compose -f deploy/compose.dev.yml up` starts Postgres, MinIO and the Grafana/Seq stack.
- `dotnet run --project src/Quorum.Engine.Host -- --broker Mock --feed Replay --day 2026-05-22` runs locally without Kite (replays a recorded day).
- Live feed in dev: `--broker Mock --feed Kite` (market data works from any IP; orders stay mocked).
- `pnpm -C web dev` (proxy to the App at :5080).
- Environment: `.env` (gitignored) for dev; `deploy/.env.prod` lives only on the VPS (mode 600). Required keys: `KITE_API_KEY`, `KITE_API_SECRET`, `ANTHROPIC_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `PG_*`, `S3_*`, `DATAPROTECTION_*`. **No broker password or TOTP secret anywhere** (PRD Q2).

---

## 13. Deployment

- **CI:** on PR: build, test (unit + architecture + integration), web lint/test, gitleaks, and a Playwright smoke test against the mock broker. On main: build images → GHCR.
- **CD:** manual `deploy` workflow (or `bootstrap.sh` over SSH) pulls the images, runs `docker compose up -d app` any time, and **`engine` only outside 09:00–15:45 IST on trading days**. The script refuses an engine restart inside market hours unless `--force`.
- **Containers:** `caddy`, `app`, `engine`, `backtest-worker` (CPU-limited), `postgres`, `otel/grafana` (or `seq`).
- **Network:** the engine's egress must use the VPS's static IP (no NAT gateways or proxies that change the source IP). Document the IP in the runbook. Once-a-week whitelist change rule → migrations are planned.
- **Phase 1 runbook (local Docker):** `docker compose -f deploy/docker-compose.yml up -d` on Docker Desktop. Set Docker Desktop to start at login, and stop Windows from sleeping during 08:30–15:45 IST on trading days (a sleeping machine silently stops the engine). Engine `Broker__Mode=Mock` for orders; market data is live from Kite. The health page warns when the machine resumed from sleep mid-session.
- **Phase 2 move:** the same images and Compose file; switch Postgres to a managed instance if wanted; register the cloud static IP in the Kite developer console (remember the once-a-week change limit); flip `Broker__Mode=Kite`.
- **Environments:** `dev` (local, mock broker), `local-prod` (phase 1, Docker Desktop, mock orders), `prod` (phase 2, cloud). A staging VPS is optional, but it can't place orders without its own whitelisted IP, so it is mock-only.

---

## 14. Security and performance

**Security**
- App login with TOTP 2FA, lockout, secure SameSite=Strict cookies, CSRF tokens on mutating REST, strict CSP (no inline scripts), HSTS via Caddy.
- The Kite access token is encrypted with Data Protection; it is never logged and never sent to the browser.
- The order endpoint requires `confirm=true` + `Idempotency-Key` + a recent re-authentication (≤12 h) for live mode.
- The audit log is insert-only (DB role grants). Settings changes are versioned.
- AI prompts exclude account identifiers; positions are sent only as relative sizes [configurable].
- gitleaks in CI, Dependabot, and CodeQL for C# and TS.
- Single-user, but authorisation is still checked per request (to be ready for a viewer role later).

**Performance budgets** (from NFR-PERF)
- Engine cycle ≤500 ms p95 per underlying (target; the 3 s NFR is a ceiling). Measured with OTel histograms.
- Tick → browser ≤1 s p95. SignalR payload ≤20 KB per update after diffing.
- Initial SPA load ≤300 KB gzipped for the cockpit route (charts lazy-loaded).

---

## 15. Testing strategy

| Layer | What | Tooling |
|---|---|---|
| Unit (Engine.Core) | Every calculator, detector, gate check, exit rule; port the legacy xUnit scenarios that cover **pure** services first (Structure, Voting, Regime, Crt helpers, Tpo, SignalConfidence, EntryCooldown, OptionMath) | xUnit v3, Verify |
| Gate semantics | PASS/FAIL/ABSTAIN tables; fail-closed warm-up; a suppression code for every branch | xUnit theories |
| Determinism | Same day replayed twice → identical cycle and signal hashes | Parity tests |
| Parity | Recorded live day → replay reproduces live output; selected legacy fixtures → composite within tolerance (document where the legacy defects are intentionally *not* reproduced) | Parity tests + golden files |
| Integration | EF migrations, outbox dispatch, ledger transactions under concurrency, mock broker order lifecycle | Testcontainers |
| Contract | gRPC/OpenAPI compatibility; generated TS client compiles | buf breaking, openapi-diff |
| E2E | Login + 2FA, Kite connect (mocked), place/confirm order, kill switch blocks, ledger transfer cool-off, SIP activation ritual | Playwright |
| Chaos-lite | WS disconnect/reconnect, DB unavailable for 30 s, broker rejection | Integration |

---

## 16. Coding standards (critical rules for Dev agents)

1. **Never call `DateTime.Now/UtcNow/Today`** in `Engine.Core`, `Engine.Host`, `Replay` or `Ledger.Core`. Inject `IClock`. Enforced by an analyzer/architecture test.
2. **All market state mutation happens inside a `SessionActor` message handler.** No shared mutable state, no locks in engine code.
3. **Signals are created only by `EmissionGate`.** Strategies return candidates; they never alert, persist or order.
4. **Every gate check returns PASS, FAIL or ABSTAIN.** Missing data is ABSTAIN, never PASS.
5. **Every component with intraday state implements `IResettable.ResetForNewSession()`** and declares its `WarmupRequirement`.
6. **Money and prices use `decimal` in Execution and Ledger;** `double` is allowed in analytics only.
7. **No absolute file paths.** Storage goes through `IObjectStore`/DB only.
8. **Writes that change balances or orders use one DB transaction plus the outbox.** Never fire-and-forget I/O.
9. **Config is read through typed, validated options** (`ValidateOnStart`). A config key nothing reads fails the build (options-schema test).
10. **Frontend:** no trading math in TypeScript; render server values only. Every live widget handles loading, stale, error and empty states.
11. **Times:** store UTC; display IST (`Asia/Kolkata`) through one formatter.

---

## 17. Error handling

- Domain errors are typed (`RiskRejected`, `WallViolation`, `BrokerRejected`, `NotWarm`, …) and map to problem+json codes.
- Engine: an exception in one strategy is caught and logged, and that strategy is disabled for the session (circuit breaker). The actor continues. An exception in core calculators marks the cycle `degraded` and emits nothing.
- Broker errors: retry only idempotent reads; **never auto-retry an order placement**. Surface it to the user with the broker's message.
- External scrapes: timeouts, cached last-good value, `stale` flag on the UI.
- The outbox retries with exponential backoff, up to 24 h; after that it goes to the dead-letter list in the Health page.

---

## 18. Monitoring

Metrics: tick lag, cycle duration, emissions/suppressions by reason, gate ABSTAIN rate per check, order latency and rejection rate, outbox backlog, external-source freshness, DB size, backup age. Alerts go to Telegram (ops channel): feed down for more than 60 s in market hours, no valid broker token at 09:05, cycle p95 over 2 s, outbox backlog over 50, backup older than 26 h. Dashboards are provisioned as code in `deploy/grafana/`.

---

## 19. ADR index (to be written in `docs/adr/`)

1. ADR-001 Two-process modular monolith (Engine/App) over gRPC
2. ADR-002 Session actor per underlying; injected clock; replay = live engine
3. ADR-003 PostgreSQL first; TimescaleDB deferred; ticks in Parquet
4. ADR-004 .NET 10 LTS + React 19
5. ADR-005 Manual daily Kite OAuth; no stored broker password/TOTP
6. ADR-006 Static-IP VPS; orders only from the Engine
7. ADR-007 Strategy plug-in contract with shadow mode
8. ADR-008 Outbox for notifications and audit

---

## 20. Risks and open items

| Risk | Impact | Mitigation |
|---|---|---|
| The Kite .NET SDK lags .NET 10 or API changes | Blocks the engine | Spike in Epic 1. Thin own REST/WS client as a fallback (protocol is documented) |
| WebSocket instrument cap vs ALL mode + chains + sectors | Missing data | Measure in the spike. Shrink chain windows in ALL mode; second connection if allowed |
| NSE flows blocked from the datacentre IP | Factor goes ABSTAIN | Manual entry in the UI + an alternative source (PRD Q7) |
| Porting effort for `PriceActionService` (≈5.7k lines) | Schedule | Port only what the v1 strategies consume; the rest goes to the plug-in backlog |
| Single VPS = single point of failure | Missed session | Daily backup; a documented 30-min rebuild runbook; the broker's own app is the manual fallback for exits |
| Parity with legacy is impossible where legacy is wrong | Confusing test results | Parity is measured against **recorded Quorum days**. Legacy parity is used only on audited-correct components |

**Owner inputs:** none blocking. The cloud provider and domain are deferred to phase 2 (owner decision 2026-12-11). Live API orders stay off until then.

---

## 21. Next steps

1. Owner reviews this document. Then the PO runs the BMAD master checklist across `prd.md` + `architecture.md`.
2. Shard both documents (`docs/prd/`, `docs/architecture/`) for the SM agent.
3. **Spike story 0.1 (before Epic 1):** Kite SDK on .NET 10; WebSocket instrument cap; order placement is **deferred to phase 2** (no static IP locally); the spike covers the SDK and the WebSocket cap only. This validates the riskiest assumptions in one or two days.
4. UX Expert produces `docs/front-end-spec.md` from PRD §9 and this document's §10.
