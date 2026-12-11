---
tracker_id: "KAN-17"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-17"
type: epic
title: "Data migration"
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

# Data migration

## Description

FR-DATA-6.

Release: **v1.1**. PRD epic number: **13**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 13.1 SQL Server → new DB import |
| **S2** | 13.2 Bulk HistoricalFixtures import (validated, deduped; extends the curated importer from 2.7) |
| **S3** | 13.3 File stores (prefs, schedules, outcomes, ledgers) import |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 2 (the curated importer (2.7) that 13.2 extends); declared after tree validation.
