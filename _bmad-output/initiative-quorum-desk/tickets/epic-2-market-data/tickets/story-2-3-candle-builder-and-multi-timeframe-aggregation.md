---
tracker_id: "KAN-32"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-32"
id: 3
type: story
title: "Candle builder and multi-timeframe aggregation"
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

# Candle builder and multi-timeframe aggregation

## Description

As the engine, I want candles at 1m, 5m, 15m, 1h and 1d built from ticks, so that every analytic uses the same bars (FR-PA-1).

## Requirements

- **AC1:** 1-minute candles are built from index ticks. Volume comes from the near-month future (indices have no volume). Higher timeframes roll up from 1m, aligned to 09:15 IST session boundaries.
- **AC2:** A bar closes on the first tick after its end time or on the `SlotBoundary` timer, whichever comes first, so a quiet market still closes bars.
- **AC3:** Each timeframe keeps a ring buffer with configurable depth. Bar-close events are emitted for downstream calculators.
- **AC4:** Golden tests: feeding a recorded tick day produces the same 5m bars as Kite historical data within one tick of tolerance on OHLC, and the volume matches the futures volume.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-2-market-data/epic-2-market-data.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-2-market-data-engine.md
