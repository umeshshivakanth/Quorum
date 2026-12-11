---
tracker_id: "KAN-20"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-20"
type: epic
title: "Trade Setups"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: ["epic-14-equity-walls"]
refined: false
risk: medium
---

# Trade Setups

## Description

FR-TS-1..7.

Release: **Track 2 (Quorum Ledger)**. PRD epic number: **16**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 16.1 Corpus banner + loss caps + resets |
| **S2** | 16.2 Scanner (5 setups + stage-1 rejects) |
| **S3** | 16.3 Entry form + rule strip + write-time walls |
| **S4** | 16.4 Open cards + stop-only-favourable + time-stop |
| **S5** | 16.5 Close + P&L + counters |
| **S6** | 16.6 SQL Server to Ledger tables import (split from 13.1) |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 14 (wall enforcer, ledger and corpus); declared after tree validation.
- Decision (2026-12-11): Story 16.6 imports the legacy SQL Server equity data into the Ledger tables; split from 13.1. It waits on 16.5 and on Epic 15 (SIP-Worthy tables).
