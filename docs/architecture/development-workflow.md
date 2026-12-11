# 12. Development workflow
- Prereqs: .NET 10 SDK, Node 22 LTS + pnpm, Docker.
- `docker compose -f deploy/compose.dev.yml up` starts Postgres, MinIO and the Grafana/Seq stack.
- `dotnet run --project src/Quorum.Engine.Host -- --broker Mock --feed Replay --day 2026-05-22` runs locally without Kite (replays a recorded day).
- Live feed in dev: `--broker Mock --feed Kite` (market data works from any IP; orders stay mocked).
- `pnpm -C web dev` (proxy to the App at :5080).
- Environment: `.env` (gitignored) for dev; `deploy/.env.prod` lives only on the VPS (mode 600). Required keys: `KITE_API_KEY`, `KITE_API_SECRET`, `ANTHROPIC_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `PG_*`, `S3_*`, `DATAPROTECTION_*`. **No broker password or TOTP secret anywhere** (PRD Q2).
