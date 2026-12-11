<!-- bmad:context -->
<!-- Verified 2026-12-11 against 89a2884. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## Quorum

Web rebuild of the OptionsTrendDesk WPF app: Quorum Desk (intraday NIFTY/BANKNIFTY/SENSEX options desk) and Quorum Ledger (equity SIP-Worthy and Trade Setups). Planned stack: .NET 10 engine + ASP.NET Core app over gRPC, PostgreSQL 18, React 19 SPA, local Docker first. Planning only so far — no code yet. Requirements start at `docs/prd/index.md`, architecture at `docs/architecture/index.md`, work items in `_bmad-output/initiative-quorum-desk/`.

## Policy

- Never commit to `main`. Branch per ticket as `KAN-<nn>-<short-slug>`; planning work stays on `docs/architecture` until every epic and story is refined, then merges to `main`.
- Start every commit message and PR title with `KAN-<nn>: ` — Jira links branches, commits and PRs only when the key is present.
- Commit, never push; the owner pushes.
- Edit requirements and architecture only in the shards under `docs/prd/` and `docs/architecture/`. Never edit `docs/prd.md` (v0.4) or `docs/architecture.md` (v0.2) — frozen snapshots.
- For epics and stories, the ticket tree in `_bmad-output/initiative-quorum-desk/` wins over `docs/prd/epic-*.md` and `docs/prd/epic-list.md`.
- Never hand-edit `tracker_id`, `remote` or `tracker_status`, and never change Jira directly. Move status and change story content through Sofia (`bmad-agent-po`, "refine" for content); build skills may update plan files.
- The legacy repo `../OptionsTrendDesk` (`D:\GitHub\OptionsTrendDesk`) is read-only: read it for porting and parity, never write to it — not even docs or plans.
- Never copy legacy code or `HistoricalFixtures/` into this repo wholesale; fixture days enter only through the Story 2.7 importer, as Parquet.
- Never open or copy the legacy `.env.example` — it holds real credentials.
- Ignore `OptionsTrendDeskDocker`; its plan is folded into the architecture.
- Never store a broker password or TOTP secret anywhere; Kite login is the daily manual OAuth. Other secrets go in `.env` (gitignored), never in git.
- Orders stay on the mock broker (`Broker__Mode=Mock`) until phase 2 (Story 8.8); never enable live Kite orders, and never auto-retry an order placement.

## Where things are

- Before writing code under `src/`, `tests/` or `web/`: read `docs/architecture/coding-standards.md` (injected `IClock`, `decimal` money, PASS/FAIL/ABSTAIN gates, no trading math in TypeScript) and the boundary rules at the end of `docs/architecture/source-tree.md`.
- Before porting any legacy service: read `docs/prd/do-not-port-list.md` — known legacy defects the rebuild must make impossible.
- Jira keys for every epic and story: `_bmad-output/initiative-quorum-desk/jira-board.md`; store config: `_bmad/custom/ticketing-store-config.toml`.
- Trading terms (CRT, GEX, Wall #n, TripleGreen…): `docs/prd/glossary.md`.

## Running and verifying

- TODO (Story 1.1 scaffold): .NET 10 SDK, Node 22 LTS + pnpm, Docker. Record the real build, test and dev-stack commands here once they exist.
- Target .NET 10 LTS, never .NET 8 — end of support Nov 2026.

## Conventions that differ from defaults

- BMAD here is v7: ticket tree, Sofia writes stories, Amelia builds. Never use v4 roles (Scrum Master, QA) or the v4 config in `docs/bmad-setup.md`.
- Credit planning documents to the owner. No BMAD agent wrote the PRD, architecture or checklists — never call them "John's PRD" or "Sofia's checklist".

## Known pitfalls

- Legacy docs drift from legacy code (docs say the composite runs every 5 min; code runs every 30 s). Verify legacy behaviour against the code, never the docs.
- The ticket tree and Jira issues were built by hand, outside BMAD's `tickets.py`. Have Sofia validate them before relying on their structure or status.
- Some story numbers are unconfirmed owner-assumptions — replay ≥50× real time (2.5), ≥20 imported days (2.7), ATM ± 15 strikes (0.2). Flag them for confirmation; never treat them as fixed requirements.

<!-- /bmad:context -->
