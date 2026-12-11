---
tracker_id: "KAN-11"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-11"
type: epic
title: "Signal engine with central gate"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: ["epic-3-composite-analytics", "epic-6-price-action"]
refined: false
risk: high
---

# Signal engine with central gate

## Description

FR-SIG-1..20. Depends on Story 1.7 (notification service) for reversal-watch and signal alerts; 1.7 is built before 7.7.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **7**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 7.1 Signal model + store + ledger |
| **S2** | 7.2 Central emission gate (MTF, reversal block, cooldown, time rules, warm-up, dedup) with suppression log |
| **S3** | 7.3 Validation gate PASS/FAIL/ABSTAIN (shared lib) |
| **S4** | 7.4 Rules signals + direction state machine |
| **S5** | 7.5 PA and non-directional signals + NO_TRADE |
| **S6** | 7.6 Exit manager (precision exits, invalidation, trailing) |
| **S7** | 7.7 Outcome resolution + feedback loop |
| **S8** | 7.8 Strategy plug-in contract + shadow mode |
| **S9** | 7.9 Reversal Watch: banner, 30-minute contrarian block, alert (built after 7.1, before 7.2) |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): build the notification service before Story 7.7; no stub. The service moved from Epic 9 (was 9.1) to Epic 1 as Story 1.7, so it is done before Epic 7 starts.
- Decision (2026-12-11): waits on Epic 3 (composite and confidence); declared after tree validation.
- Decision (2026-12-11): waits on Epic 6 (MTF cascade (6.3) and PA primitives (6.1)); declared after tree validation.
- Decision (2026-12-11): FR-SIG-15 Reversal Watch is in MVP as Story 7.9 (banner, 30-minute contrarian block, alert). The live ReversalEntry trade stays a shadow plug-in in Epic 17. 7.9 builds after 7.1 and before 7.2, whose reversal block consumes it.
