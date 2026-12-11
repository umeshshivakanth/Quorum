# 3. Tech stack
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
