---
tracker_id: "KAN-10"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-10"
type: epic
title: "Price action and structure"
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

# Price action and structure

## Description

FR-PA (core subset), FR-MTF-1..4, voting panel.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **6**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 6.1 PA primitives library (levels, indicators, patterns) |
| **S2** | 6.2 Brooks / Coulling / Natenberg / Connors voters |
| **S3** | 6.3 Swing / structure / MTF cascade (enforced) |
| **S4** | 6.4 HTF targets + liquidity stops |
| **S5** | 6.5 PA display panels |
| **S6** | 6.6 MTF strip + structure overlays (swings, trendlines, liquidity pools) (moved from 5.5) |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 2 (candles and multi-timeframe aggregation); declared after tree validation.
- Decision (2026-12-11): Story 6.6 (structure overlays) moved here from Epic 5 (was 5.5); it draws what 6.3 produces.
