---
tracker_id: ""
type: initiative
title: "Quorum: options desk and equity ledger as a self-hosted web app"
covers: []
okrs: []
sources: ["docs/prd.md", "docs/prd/epic-list.md", "docs/architecture.md"]
companions: ["docs/architecture/index.md"]
after: []
risk: high
---

# Quorum: options desk and equity ledger as a self-hosted web app

## Description

Rebuild the OptionsTrendDesk WPF app as Quorum, a single-user, self-hosted web app (PRD v0.4, architecture v0.2). This initiative stays local: Jira's free plan has no level above Epic, so the epics publish loose in the Jira project and this file is their parent in the docs only.

## Outcome

The owner runs the full options workflow (live data, composite, signals, paper orders, alerts, journal) in a browser from a local Docker stack, then adds the equity ledger track.

## Capabilities

| ID | Capability / Workstream | Owning Children | Release |
| --- | --- | --- | --- |
| MVP | Quorum Desk v1, phase 1 local | Epics 0–9, 11 | `mvp` |
| V1.1 | Pre-market and AI, backtest lab, data migration | Epics 10, 12, 13 | `v1-1` |
| LEDGER | Quorum Ledger (equity) | Epics 14–16 | `ledger` |
| POST | Research strategies as plug-ins | Epic 17 | `post-v1` |

The release value is also a Jira label on every epic and story.

## Boundaries

- Non-goal: live API orders before a static IP exists (Story 8.8, phase 2).
- Non-goal: storing any broker password or TOTP secret (PRD Q2).

## References

- prd — docs/prd.md
- prd — docs/prd/epic-list.md, section 11.1 MVP definition
- architecture — docs/architecture.md

## Notes

- Decision (2026-12-11): hierarchy is Epic > Story only. No Feature level.
- Decision (2026-12-11): ticket tree is the source of truth; Jira mirrors it (project "Quorum", key KAN).
