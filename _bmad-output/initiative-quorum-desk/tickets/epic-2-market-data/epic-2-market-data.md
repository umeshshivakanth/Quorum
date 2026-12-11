---
tracker_id: "KAN-6"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-6"
type: epic
title: "Market data engine"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md", "docs/prd/epic-2-market-data-engine.md"]
companions: []
after: ["epic-1-foundation"]
refined: false
risk: high
---

# Market data engine

## Description

A stateful engine that streams live data, builds candles across timeframes, manages session lifecycle (seed, warm-up, day reset), records what it saw, and can replay a recorded day through the same code. After this epic the engine runs all day and its state can be inspected through gRPC and the health page.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **2**.

## Outcome

The engine runs all day and its state can be inspected through gRPC and the health page.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 2.1 Market feed: tick ingest and reconnect |
| **S2** | 2.2 Session actor and options-chain window |
| **S3** | 2.3 Candle builder and multi-timeframe aggregation |
| **S4** | 2.4 Session lifecycle: seed, warm-up and day reset |
| **S5** | 2.5 Recorder and replay feed |
| **S6** | 2.6 ALL mode and index switching |
| **S7** | 2.7 Recorded-day importer from the legacy corpus |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-2-market-data-engine.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): waits on Epic 1 (clock (1.2), Kite token store (1.4), instrument catalogue (1.5)); declared after tree validation.
