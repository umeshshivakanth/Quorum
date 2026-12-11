---
tracker_id: "KAN-16"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-16"
type: epic
title: "Backtest lab (parity-first)"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: ["epic-2-market-data", "epic-3-composite-analytics", "epic-7-signal-engine"]
refined: false
risk: medium
---

# Backtest lab (parity-first)

## Description

FR-BT-1..6.

Release: **v1.1**. PRD epic number: **12**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 12.1 Historical fetch + corpus integrity check (gaps, folder typos) |
| **S2** | 12.2 Replay runner on the live engine with injected clock |
| **S3** | 12.3 Premium-plane P&L + friction model |
| **S4** | 12.4 Results UI (cards, equity curve, trades) + export |
| **S5** | 12.5 Variants (ticks, edge filter, VPA) |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 2 (replay feed (2.5)); declared after tree validation.
- Decision (2026-12-11): waits on Epic 3 (composite and analytics); declared after tree validation.
- Decision (2026-12-11): waits on Epic 7 (signal engine and gate); declared after tree validation.
