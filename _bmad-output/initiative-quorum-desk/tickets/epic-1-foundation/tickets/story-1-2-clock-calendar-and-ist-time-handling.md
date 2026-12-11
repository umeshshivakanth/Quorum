---
tracker_id: "KAN-25"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-25"
id: 2
type: story
title: "Clock, calendar and IST time handling"
parent: "epic-1-foundation"
covers: []
okrs: []
invariants: []
context: []
after: []
refined: false
tracker_status: backlog
hitl: false
risk: medium
---

# Clock, calendar and IST time handling

## Description

As the developer, I want one injected clock and an authoritative market calendar, so that the engine is deterministic and knows trading days, sessions and expiries (NFR-DET-1, FR-MD-8).

## Requirements

- **AC1:** `IClock` (`UtcNow`) lives in `Engine.Core`, with `SystemClock` and a `ManualClock` for tests. An analyzer or architecture test fails the build on `DateTime.Now`, `DateTime.UtcNow` or `DateTime.Today` in Engine, Replay or Ledger projects.
- **AC2:** `MarketCalendar` answers: is a trading day, session phase (pre-open, open 09:15–15:30 IST, closed), next/previous trading day, and the weekly and monthly expiry date per underlying. It is backed by a versioned holiday/expiry data file in the repo that the owner can update.
- **AC3:** All timestamps are stored in UTC. One shared IST formatter is used for display (C# and TS).
- **AC4:** Unit tests cover: a holiday, a weekend, an expiry moved because of a holiday, and the DST-free IST offset.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-1-foundation/epic-1-foundation.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-1-foundation.md
