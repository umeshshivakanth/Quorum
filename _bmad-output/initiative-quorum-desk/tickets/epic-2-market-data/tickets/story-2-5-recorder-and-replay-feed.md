---
tracker_id: "KAN-34"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-34"
id: 5
type: story
title: "Recorder and replay feed"
parent: "epic-2-market-data"
covers: []
okrs: []
invariants: []
context: []
after: []
refined: false
tracker_status: backlog
hitl: false
risk: high
---

# Recorder and replay feed

## Description

As the researcher, I want everything the engine sees recorded, and the ability to replay a day through the same actor, so that live and backtest can never drift apart (FR-MD-9, NFR-DET-2).

## Requirements

- **AC1:** Raw ticks are buffered and written per underlying per day to Parquet in object storage (MinIO locally). Candles go to `market.candle`.
- **AC2:** `ParquetReplayFeed` + `BarTimeClock` implement `IMarketFeed` and `IClock`. `ReplayHost` builds the same `SessionActor` used live.
- **AC3:** Determinism test: replaying the same day twice yields an identical hash of all candles and actor-state snapshots.
- **AC4:** Replay runs faster than real time (target ≥50× for a full day on the owner's machine) and can be paused or stepped in tests.
- **AC5:** CLI: `Quorum.Engine.Host --feed Replay --day YYYY-MM-DD --underlying NIFTY`.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-2-market-data/epic-2-market-data.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-2-market-data-engine.md
