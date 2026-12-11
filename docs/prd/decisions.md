# 13. Decisions (accepted by the owner on 2026-12-11)
The owner accepted the recommendation column for Q1–Q11 as decisions. Q12 is decided: the product is **Quorum** (Quorum Desk / Quorum Ledger). Treat the "My recommendation" column as binding unless it is revisited. Still to do: check the IP India trademark registry and domain availability for "Quorum" before any public use. The name is used by other software products, so a qualifier (e.g. Quorum Desk) is advised.

| # | Question | Why it matters | My recommendation |
|---|---|---|---|
| Q1 | Single user (self-hosted) or multi-user product? | Drives auth, tenancy, licensing, SEBI advisory exposure, cost | Single-user, self-hosted v1 |
| Q2 | Keep automated TOTP broker login? | Credential and ToS risk on a server | Drop it. Do a daily one-click OAuth with a reminder notification |
| Q3 | Is automated order *entry* ever in scope? | SEBI algo framework and broker approvals | No for v1. Keep auto-exits only |
| Q4 | Options desk and Equity framework: one app or two? | Halves v1 scope if split | One platform, two apps/tracks; Equity after the options core |
| Q5 | Which detectors are v1? | Budget | Composite + options analytics + 4 voters + MTF + rules/PA/non-directional signals; everything else shadow plug-ins later |
| Q6 | Engine language? | Reuse vs rewrite | .NET engine (port the pure services + tests), TS web front end |
| Q7 | Licensed replacements for NSE FII/DII, Screener.in and Yahoo? | Cloud IP blocking, ToS | Budget a data vendor, or accept degraded/manual input |
| Q8 | Hosting location and static IP? | Kite order compliance, latency | **Decided:** local Docker now (mock orders); cloud (Azure or other) with a static IP later for live orders |
| Q9 | Lot sizes and expiry weekdays? | Hard-coded qty 50 is wrong for some contracts | Always from instruments + calendar |
| Q10 | Fate of the existing Docker/Avalonia migration plan (`docs/docker-migration.md`, `claude/docker-migration` branch, separate `OptionsTrendDeskDocker` remote)? | Two parallel rewrites would compete | Fold its Sprint 1 (audit fixes) and Sprint 2 (headless engine) into Epics 1–3; drop the Avalonia sprint in favour of web |
| Q11 | AI Auto mode cadence and monthly budget? | About 750 calls/session at 30 s | Trigger on state change, with a cap |
| Q12 | Branding / name for the web product? | UX | **Decided: Quorum** (Quorum Desk, Quorum Ledger) |
