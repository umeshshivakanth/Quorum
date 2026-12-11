---
tracker_id: ""
remote: ""
type: epic
title: "Data migration"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: []
refined: false
risk: medium
---

# Data migration

## Description

FR-DATA-6.

Release: **v1.1**. PRD epic number: **13**.

## Outcome

The owner can rely on this capability in the running product.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | 13.1 SQL Server → new DB import | | | |
| **S2** | 13.2 Bulk HistoricalFixtures import (validated, deduped; extends the curated importer from 2.7) | | | |
| **S3** | 13.3 File stores (prefs, schedules, outcomes, ledgers) import | | | |

## References

- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
