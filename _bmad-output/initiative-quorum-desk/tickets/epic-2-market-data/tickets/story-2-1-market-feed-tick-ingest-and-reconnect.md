---
tracker_id: "KAN-30"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-30"
id: 1
type: story
title: "Market feed: tick ingest and reconnect"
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

# Market feed: tick ingest and reconnect

## Description

As the engine, I want a resilient Kite WebSocket feed, so that ticks reach the session actors even after network blips (FR-MD-3, NFR-REL-1).

## Requirements

- **AC1:** `IMarketFeed` has a `KiteMarketFeed` implementation that connects with the current token, subscribes the requested instruments in the right mode (full for futures and the chain, LTP or quote for the rest), and publishes typed ticks.
- **AC2:** Reconnect uses exponential backoff with jitter. All subscriptions are restored after reconnect. Tick gaps longer than 5 s during market hours are recorded as feed-gap events.
- **AC3:** Ticks are routed to the mailbox of the owning `SessionActor`. The feed thread never touches session state.
- **AC4:** Metrics: ticks/s per class, feed lag (exchange timestamp vs receive time), reconnect count.
- **AC5:** Integration test with a fake WebSocket server: disconnect mid-stream, then verify resubscription and no duplicate delivery.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-2-market-data/epic-2-market-data.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-2-market-data-engine.md
