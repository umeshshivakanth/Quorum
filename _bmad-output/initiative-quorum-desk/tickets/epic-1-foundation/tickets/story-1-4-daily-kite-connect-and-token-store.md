---
tracker_id: "KAN-27"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-27"
id: 4
type: story
title: "Daily Kite connect and token store"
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

# Daily Kite connect and token store

## Description

As the owner, I want a one-click daily Kite login and a reminder when it's needed, so that the engine always has a valid broker session (FR-AUTH-1..3).

## Requirements

- **AC1:** `GET /api/v1/broker/login-url` returns the Kite login URL. `GET /api/v1/broker/callback` exchanges the `request_token` for an access token, using the redirect URL proven in Story 0.1.
- **AC2:** The token is encrypted with Data Protection, stored in Postgres, never logged, and never returned to the browser.
- **AC3:** `GET /api/v1/broker/status` reports: connected / expired / missing, user id (masked), and token issue time. The App pushes a new token to the Engine via the gRPC `UpdateBrokerSession` command.
- **AC4:** A Quartz job at 08:45 IST on trading days sends a reminder (in-app now; Telegram once Story 1.7 lands) if there is no valid token.
- **AC5:** **No broker password or TOTP secret is stored anywhere** (PRD Q2). A test scans the configuration schema for such keys.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-1-foundation/epic-1-foundation.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-1-foundation.md
