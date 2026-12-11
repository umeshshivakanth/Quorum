# 11. Unified project structure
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
