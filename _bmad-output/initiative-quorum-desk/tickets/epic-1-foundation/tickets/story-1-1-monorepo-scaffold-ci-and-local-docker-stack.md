---
tracker_id: "KAN-24"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-24"
id: 1
type: story
title: "Monorepo scaffold, CI and local Docker stack"
parent: "epic-1-foundation"
covers: []
okrs: []
invariants: []
context: []
after: []
refined: false
tracker_status: backlog
hitl: false
risk: medium
---

# Monorepo scaffold, CI and local Docker stack

## Description

As the developer, I want the solution, web app, Compose stack and CI in place, so that every later story has a working build, test and run loop.

## Requirements

- **AC1:** The repo layout matches `docs/architecture/source-tree.md`: .NET 10 solution with `Quorum.Engine.Core`, `Quorum.Engine.Host`, `Quorum.Broker.Abstractions`, `Quorum.Broker.Mock`, `Quorum.Data`, `Quorum.App`, `Quorum.Contracts`, plus test projects; `web/` with React 19 + Vite + TypeScript; `Directory.Packages.props` pins versions.
- **AC2:** `docker compose -f deploy/docker-compose.yml up -d` on Docker Desktop starts `caddy`, `app`, `engine`, `postgres` (18) and `minio`. `https://localhost` serves a placeholder SPA through Caddy's internal CA.
- **AC3:** GitHub Actions on every PR: `dotnet build`, `dotnet test`, `pnpm lint`, `pnpm test`, **gitleaks** (fails the build on any secret), and an architecture test that enforces the boundary rules (Engine.Core references only the BCL).
- **AC4:** `.env.example.template` lists every required variable without values; `.env` is gitignored (checked by a test).
- **AC5:** The README has the local run instructions, including the Docker Desktop autostart and no-sleep note (owner task O4).

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-1-foundation/epic-1-foundation.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-1-foundation.md
