---
tracker_id: "KAN-12"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-12"
type: epic
title: "Orders, positions and risk"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: ["epic-1-foundation", "epic-2-market-data"]
refined: false
risk: high
---

# Orders, positions and risk

## Description

FR-ORD-1..11.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **8**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 8.1 Broker mock + order service (market, DAY, NFO) with fill reconciliation |
| **S2** | 8.2 Order ticket + confirmation UX |
| **S3** | 8.3 Pre-trade guards (time, kill switch, VIX, risk cap) |
| **S4** | 8.4 Trade book + broker sync |
| **S5** | 8.5 Auto exits (SL, target, trail, MIS 15:15, close-all) |
| **S6** | 8.6 Multi-leg strategies with leg-failure handling |
| **S7** | 8.7 Risk panel + kill-switch reset audit |
| **S9** | 8.9 Markers (trades, signals) (moved from 5.7; built before 8.8) |
| **S8** | 8.8 Phase 2 only: live Kite orders from the static IP, algo tagging if required, first live order approved by the owner (O5). Until then, orders use `MockBroker` |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 1 (Kite connect and instrument catalogue); declared after tree validation.
- Decision (2026-12-11): waits on Epic 2 (live prices and session lifecycle); declared after tree validation.
- Decision (2026-12-11): Story 8.9 (chart markers for trades and signals) moved here from Epic 5 (was 5.7); it waits on 8.4 and 7.1 and builds before 8.8.
- Decision (2026-12-11): partially waits on Epic 7 (Story 7.1 before 8.9); declared with the 5.7 move.
