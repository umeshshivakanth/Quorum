---
tracker_id: "KAN-9"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-9"
type: epic
title: "Chart workspace"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: ["epic-2-market-data"]
refined: false
risk: medium
---

# Chart workspace

## Description

FR-CH-1..11.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **5**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 5.1 Candles + intervals + history paging |
| **S2** | 5.2 VWAP bands, pivots, levels, walls, max pain |
| **S3** | 5.3 Volume profile panel + naked POCs + persistence |
| **S4** | 5.4 Volume / CVD sub-chart |
| **S6** | 5.6 Price alerts + prefs |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 2 (candles and history paging); declared after tree validation.
- Decision (2026-12-11): 5.5 (structure overlays) moved to Epic 6 as 6.6, after 6.3; 5.7 (markers) moved to Epic 8 as 8.9, after 8.4 and 7.1. Epic 5 keeps its early slot with no order conflicts.
