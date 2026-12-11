---
tracker_id: "KAN-7"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-7"
type: epic
title: "Composite engine and options analytics"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md", "docs/prd/epic-3-composite-and-analytics.md"]
companions: []
after: ["epic-2-market-data"]
refined: false
risk: high
---

# Composite engine and options analytics

## Description

Compute the full trend composite, confidence, gamma risk, regime and options analytics every 30 s per underlying, with the legacy behaviour reproduced where it was right and corrected where the audit showed it was wrong. After this epic, every number the cockpit will show exists in the engine's `FactorCycle` stream.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **3**.

## Outcome

Every number the cockpit will show exists in the engine's `FactorCycle` stream.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 3.1 Eight factor calculators with explicit weights |
| **S2** | 3.2 Composite, EMA smoothing and labels |
| **S3** | 3.3 Signal confidence calculator |
| **S4** | 3.4 OI, PCR, max pain, walls and divergence |
| **S5** | 3.5 Gamma exposure, gamma risk and position Greeks |
| **S6** | 3.6 IV rank, expected move, pin risk, relative strength and correlation |
| **S7** | 3.7 Regime classifier with hysteresis and recommendation text |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-3-composite-and-analytics.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 2 (engine candles and replay; golden tests use days imported by 2.7); declared after tree validation.
