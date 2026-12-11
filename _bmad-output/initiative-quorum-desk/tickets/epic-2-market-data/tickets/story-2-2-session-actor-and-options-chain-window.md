---
tracker_id: "KAN-31"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-31"
id: 2
type: story
title: "Session actor and options-chain window"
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

# Session actor and options-chain window

## Description

As the engine, I want one single-writer actor per underlying that owns the chain window, so that all state changes are serialised and races are impossible (architecture §2.5, FR-MD-3/4).

## Requirements

- **AC1:** `SessionActor` processes `Tick`, `CycleTimer`, `SlotBoundary`, `Command` and `DayBoundary` messages from a bounded channel, one at a time.
- **AC2:** The chain window is ATM ± `StrikesAroundATM` at the nearest expiry. It re-centres when spot moves more than 2 strikes from the window centre, then subscribes and unsubscribes the difference.
- **AC3:** Option tokens for held positions outside the window are subscribed and kept until the position closes.
- **AC4:** Mailbox depth and handler latency are exported as metrics. If the mailbox exceeds its bound, ticks for the same instrument are coalesced (latest wins); commands are never dropped.
- **AC5:** Unit tests drive the actor with a `ManualClock` and a scripted tick sequence, and assert its state.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-2-market-data/epic-2-market-data.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-2-market-data-engine.md
