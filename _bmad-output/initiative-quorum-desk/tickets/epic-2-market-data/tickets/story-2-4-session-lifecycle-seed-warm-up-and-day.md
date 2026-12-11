---
tracker_id: "KAN-33"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-33"
id: 4
type: story
title: "Session lifecycle: seed, warm-up and day reset"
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

# Session lifecycle: seed, warm-up and day reset

## Description

As the trader, I want the engine to refuse to emit anything until it has enough history, and to start each day clean, so that cold starts and stale state can't produce false signals (FR-MD-10/11, FR-SIG-19, audit #4 and #9).

## Requirements

- **AC1:** On start and after `UpdateBrokerSession`, the actor seeds today's elapsed 1m candles and the last `HistorySessionsOnStartup` sessions from Kite historical data before it reports `READY`.
- **AC2:** `WarmupRegistry`: every stateful component declares its requirement (bars, minutes since open, samples). Engine status shows `SEEDING → WARMING → READY`, with per-component detail.
- **AC3:** Every stateful component implements `IResettable.ResetForNewSession()`. `DayBoundary` resets all of them. A test asserts that every type implementing a stateful marker interface also implements `IResettable`.
- **AC4:** Restored display state (last snapshot) is marked as such and is never used as input to calculations.
- **AC5:** Test: starting the engine at 13:17 IST (the 2026-05-22 cold-start scenario) yields no READY status until the warm-up requirements are met.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-2-market-data/epic-2-market-data.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-2-market-data-engine.md
