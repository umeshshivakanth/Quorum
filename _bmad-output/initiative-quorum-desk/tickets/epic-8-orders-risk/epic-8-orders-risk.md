---
tracker_id: ""
remote: ""
type: epic
title: "Orders, positions and risk"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: []
refined: false
risk: high
---

# Orders, positions and risk

## Description

FR-ORD-1..11.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **8**.

## Outcome

The owner can rely on this capability in the running product.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | 8.1 Broker mock + order service (market, DAY, NFO) with fill reconciliation | | | |
| **S2** | 8.2 Order ticket + confirmation UX | | | |
| **S3** | 8.3 Pre-trade guards (time, kill switch, VIX, risk cap) | | | |
| **S4** | 8.4 Trade book + broker sync | | | |
| **S5** | 8.5 Auto exits (SL, target, trail, MIS 15:15, close-all) | | | |
| **S6** | 8.6 Multi-leg strategies with leg-failure handling | | | |
| **S7** | 8.7 Risk panel + kill-switch reset audit | | | |
| **S8** | 8.8 Phase 2 only: live Kite orders from the static IP, algo tagging if required, first live order approved by the owner (O5). Until then, orders use `MockBroker` | | | |

## References

- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
