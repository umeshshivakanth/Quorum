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
after: ["epic-2-market-data", "epic-11-journal-history"]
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
| **S1** | 13.1 SQL Server → new DB import (Desk tables; Ledger tables are 16.6) |
| **S2** | 13.2 Bulk HistoricalFixtures import (validated, deduped; extends the curated importer from 2.7) |
| **S3** | 13.3 File stores (prefs, schedules, outcomes, ledgers) import |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 2 (the curated importer (2.7) that 13.2 extends); declared after tree validation.
- Decision (2026-12-11): 13.1 imports the Desk tables only, and Epic 13 waits on Epic 11 for the journal tables. The Ledger tables import is Story 16.6 in the Ledger track, so v1.1 does not wait on Epics 14–16.
- Decision (2026-12-11): waits on Epic 11 (journal and trade-history tables for the Desk import); declared with the 13.1 split.
