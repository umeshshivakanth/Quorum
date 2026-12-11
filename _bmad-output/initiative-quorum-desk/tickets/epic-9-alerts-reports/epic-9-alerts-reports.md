---
tracker_id: "KAN-13"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-13"
type: epic
title: "Alerts and reports"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: ["epic-1-foundation"]
refined: false
risk: medium
---

# Alerts and reports

## Description

FR-AL-1..5, EOD daily summary, PA/pivot snapshot. Alerts and reports are delivered through the notification service, Story 1.7.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **9**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S2** | 9.2 Alert rules (min confidence, cooldown, entry-only) |
| **S3** | 9.3 Scheduled reports (5-min snapshot, EOD summary) |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): the notification service (was 9.1) moved to Epic 1 as Story 1.7, because Story 1.4's 08:45 reminder and Story 7.7 need it first. 9.2 and 9.3 keep their ids.
- Decision (2026-12-11): waits on Epic 1 (notification service, 1.7); declared after the move.
