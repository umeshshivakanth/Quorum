---
tracker_id: "KAN-29"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-29"
id: 6
type: story
title: "Settings store and health page v1"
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

# Settings store and health page v1

## Description

As the owner, I want versioned settings and one page that shows whether everything is working, so that I can trust the system before market open (FR-SET-1, FR-SET-2, FR-SET-4).

## Requirements

- **AC1:** Typed options with `ValidateOnStart` for the Engine, Risk, Alerts and AI sections. Default values come from the legacy `appsettings.json`, with the audit corrections (e.g. `Mtf.Enforce=true`, ReversalEntry shadow on).
- **AC2:** Settings are stored in `app.setting` with a version history, who changed them and when. There is a settings screen for viewing and editing them. Risk-section edits during market hours require an extra confirmation.
- **AC3:** A health page shows: broker status, Engine status (gRPC `GetStatus`), DB status, last instrument sync, calendar status for today, and container uptime. It auto-refreshes.
- **AC4:** An options-schema test fails the build if a configuration key exists that no code reads (lesson from the unused `Trading:AutoTrade`).

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-1-foundation/epic-1-foundation.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-1-foundation.md
