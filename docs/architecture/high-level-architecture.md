# 2. High-level architecture
## 2.1 Technical summary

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

## 2.2 Platform and infrastructure

| Choice | Decision |
|---|---|
| Host, phase 1 (now) | **Docker Desktop on the owner's Windows machine** (WSL2 backend). Access via `https://localhost` (Caddy internal CA). No provider or domain needed |
| Host, phase 2 (later) | Provider-neutral: any India-region host with a **static public IPv4** for egress. Azure option: Central India region, a Linux VM (or Azure Container Apps with a NAT Gateway + static public IP), Azure Database for PostgreSQL Flexible Server, Blob Storage, Key Vault. Not chosen yet |
| Orchestration | Docker Compose (no Kubernetes) |
| Reverse proxy and TLS | Caddy (automatic HTTPS) |
| Object storage | Phase 1: MinIO container (S3 API). Phase 2: Azure Blob (via an S3-compatible adapter or the Azure SDK behind `IObjectStore`) or S3/R2 |
| DNS | Phase 1: none (`localhost`). Phase 2: owner's domain |
| Backups | Phase 1: nightly `pg_dump` to a host folder that the owner's cloud drive syncs. Phase 2: managed DB backups or pgBackRest to object storage |

## 2.3 Repository structure

Monorepo (`umeshshivakanth/Quorum`). .NET solution plus a pnpm workspace for the web app. Contracts are shared by generating TypeScript from protobuf and OpenAPI. See §11 for the tree.

## 2.4 Architecture diagram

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

## 2.5 Architectural patterns

- **Modular monolith (two hosts):** bounded modules (Market, Signals, Execution, Research, Ledger, Identity) with project-level boundaries enforced by architecture tests. *Rationale:* single user, small ops budget, clean seams if a split is ever needed.
- **Actor per market session:** a `System.Threading.Channels` mailbox plus a single consumer loop. *Rationale:* removes the race class found by the audit (#10) and makes replay deterministic.
- **Pure functional core, imperative shell:** factor calculators, detectors, gates and resolvers are pure functions over an immutable `SessionSnapshot`. I/O lives only in hosts and adapters. *Rationale:* testability, parity with backtest, easy porting of legacy pure services.
- **Ports and adapters:** `IBroker`, `IMarketFeed`, `IClock`, `INotifier`, `IFundamentalsSource`, `IFlowsSource`, `ILlm`. *Rationale:* mock broker for dev, swappable scraped sources.
- **Strategy plug-ins:** `IStrategy` returns candidates, never side effects; shadow or live mode is set per strategy. *Rationale:* PRD FR-SIG-20; defers research engines safely.
- **Outbox pattern** for alerts and audit: events are written to the DB in the same transaction as state, and a dispatcher delivers them with retries. *Rationale:* fixes swallowed Telegram failures (audit #19).
- **Server-driven UI state:** the engine is the source of truth, and the browser holds a projection updated from snapshots and diffs. *Rationale:* no business logic duplicated in TypeScript.
