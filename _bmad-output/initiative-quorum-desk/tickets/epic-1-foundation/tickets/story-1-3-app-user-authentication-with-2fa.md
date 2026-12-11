---
tracker_id: "KAN-26"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-26"
id: 3
type: story
title: "App user authentication with 2FA"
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

# App user authentication with 2FA

## Description

As the owner, I want to log in to Quorum with a password and an authenticator code, so that nobody else on my network can reach the trading cockpit (FR-AUTH-5, NFR-SEC-2).

## Requirements

- **AC1:** ASP.NET Core Identity with a single seeded user (created by a first-run setup page that disappears afterwards).
- **AC2:** TOTP 2FA is mandatory. Enrolment shows a QR code and recovery codes.
- **AC3:** Cookie auth, SameSite=Strict, CSRF protection on all mutating endpoints, lockout after 5 failed attempts.
- **AC4:** Every API route and the SignalR hub require authentication (an integration test enumerates the routes).
- **AC5:** The login and 2FA screens work in the SPA, with clear error states.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-1-foundation/epic-1-foundation.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-1-foundation.md
