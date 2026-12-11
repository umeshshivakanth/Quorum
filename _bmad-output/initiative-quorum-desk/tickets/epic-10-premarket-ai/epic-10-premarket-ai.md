---
tracker_id: "KAN-14"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-14"
type: epic
title: "Pre-market and AI advisor"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: ["epic-4-live-cockpit"]
refined: false
risk: medium
---

# Pre-market and AI advisor

## Description

FR-PM-1..6, FR-AI-1..5.

Release: **v1.1**. PRD epic number: **10**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 10.1 Global cues + FII/DII sources (with fallbacks) + cockpit ticker |
| **S2** | 10.2 Pre-market scorer + risk overrides + conflicts |
| **S3** | 10.3 Morning brief (LLM) + playbook UI |
| **S4** | 10.4 Shadow accuracy tracker |
| **S5** | 10.5 AI advisor (manual + rate-limited auto) + prompt versioning + logs + accuracy |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 4 (the cockpit that hosts the playbook); declared after tree validation.
- Decision (2026-12-11): no longer waits on Epic 9. Morning-brief delivery uses the notification service, now Story 1.7 in Epic 1.
- Decision (2026-12-11): Story 10.1 also owns the cockpit global cues ticker, moved from Story 4.5.
