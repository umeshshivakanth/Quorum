---
tracker_id: "KAN-8"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-8"
type: epic
title: "Live cockpit UI"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md"]
companions: []
after: ["epic-3-composite-analytics"]
refined: false
risk: medium
---

# Live cockpit UI

## Description

Dashboard widgets, realtime transport, staleness indicators, layout customisation, logs panel.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **4**.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 4.1 Realtime channel + client store |
| **S2** | 4.2 Decision strip + header |
| **S3** | 4.3 Factor / composite / recommendation widgets |
| **S4** | 4.4 Options analytics widgets (OI, OI change, gamma heatmap) |
| **S5** | 4.5 Information strip (global cues ticker moved to 10.1) |
| **S6** | 4.6 Layout customisation |
| **S7** | 4.7 Logs and history panels |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 3 (the FactorCycle stream the cockpit renders); declared after tree validation.
- Decision (2026-12-11): Story 4.5 is the information strip only. The global cues ticker moved to Story 10.1 (v1.1) to ship with its data source; MVP does not depend on unofficial Yahoo scraping or the GIFT Nifty fix (FR-PM-6).
