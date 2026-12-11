---
tracker_id: ""
remote: ""
type: epic
title: "Signal engine with central gate"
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

# Signal engine with central gate

## Description

FR-SIG-1..14, 16..20. Depends on Epic 9.1 (notification service) for reversal-watch and signal alerts; build 9.1 before 7.7, or stub it.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **7**.

## Outcome

The owner can rely on this capability in the running product.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | 7.1 Signal model + store + ledger | | | |
| **S2** | 7.2 Central emission gate (MTF, reversal block, cooldown, time rules, warm-up, dedup) with suppression log | | | |
| **S3** | 7.3 Validation gate PASS/FAIL/ABSTAIN (shared lib) | | | |
| **S4** | 7.4 Rules signals + direction state machine | | | |
| **S5** | 7.5 PA and non-directional signals + NO_TRADE | | | |
| **S6** | 7.6 Exit manager (precision exits, invalidation, trailing) | | | |
| **S7** | 7.7 Outcome resolution + feedback loop | | | |
| **S8** | 7.8 Strategy plug-in contract + shadow mode | | | |

## References

- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
