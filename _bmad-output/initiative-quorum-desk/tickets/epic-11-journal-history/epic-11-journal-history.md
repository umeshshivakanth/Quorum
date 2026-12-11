---
tracker_id: "KAN-15"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-15"
type: epic
title: "Journal, history and analytics"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: ["epic-7-signal-engine", "epic-8-orders-risk"]
refined: false
risk: medium
---

# Journal, history and analytics

## Description

FR-JR-1..4, FR-TH-1..2, exports.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **11**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 11.1 Journal CRUD + tags + context capture |
| **S2** | 11.2 Pull-from-Kite import |
| **S3** | 11.3 Trade history + filters + export |
| **S4** | 11.4 Analytics panel |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 7 (signals to journal); declared after tree validation.
- Decision (2026-12-11): waits on Epic 8 (trades to journal); declared after tree validation.
