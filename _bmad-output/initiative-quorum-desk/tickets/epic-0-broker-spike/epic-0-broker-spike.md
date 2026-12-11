---
tracker_id: ""
remote: ""
type: epic
title: "Spike: de-risk the broker integration"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md", "docs/prd/epic-0-spike-broker-integration.md"]
companions: []
after: []
refined: false
risk: high
---

# Spike: de-risk the broker integration

## Description

prove, in 1–2 days and before any production code, that the riskiest external assumptions hold: the Kite .NET SDK works on .NET 10, OAuth works with a localhost redirect, and the WebSocket can carry the instruments Quorum needs. The output is evidence, not product code. Spike code lives in `spikes/` and is deleted after the report is accepted.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **0**.

## Outcome

prove, in 1–2 days and before any production code, that the riskiest external assumptions hold: the Kite .NET SDK works on .NET 10, OAuth works with a localhost redirect, and the WebSocket can carry the instruments Quorum needs. The output is evidence, not product code. Spike code lives in `spikes/` and is deleted after the report is accepted.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | 0.1 Kite SDK, OAuth and REST smoke test on .NET 10 | | | |
| **S2** | 0.2 WebSocket capacity and tick-shape measurement | | | |

## References

- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-0-spike-broker-integration.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
