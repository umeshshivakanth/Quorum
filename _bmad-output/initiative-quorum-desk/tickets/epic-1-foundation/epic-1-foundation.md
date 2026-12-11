---
tracker_id: "KAN-5"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-5"
type: epic
title: "Foundation, app auth and broker connectivity"
parent: "initiative-quorum-desk"
covers: []
okrs: []
invariants: []
sources: ["docs/prd/epic-list.md", "docs/prd/epic-1-foundation.md"]
companions: []
after: ["epic-0-broker-spike"]
refined: false
risk: medium
---

# Foundation, app auth and broker connectivity

## Description

A running, secured skeleton. Local Docker stack, CI with secret scanning, app login with 2FA, daily Kite connect, instrument catalogue, market calendar, clock abstraction, settings and a health page. After this epic the owner can log in, connect Kite and see a health page that shows broker status. There are no market features yet.

Release: **MVP (Quorum Desk v1, phase 1 local)**. PRD epic number: **1**.

## Outcome

The owner can log in, connect Kite and see a health page that shows broker status. There are no market features yet.

## Story Coverage Matrix

| Story | Slice |
| --- | --- |
| **S1** | 1.1 Monorepo scaffold, CI and local Docker stack |
| **S2** | 1.2 Clock, calendar and IST time handling |
| **S3** | 1.3 App user authentication with 2FA |
| **S4** | 1.4 Daily Kite connect and token store |
| **S5** | 1.5 Instrument catalogue sync |
| **S6** | 1.6 Settings store and health page v1 |
| **S7** | 1.7 Notification service (Telegram, web push, in-app) with retries |

## References

- parent — _bmad-output/initiative-quorum-desk/initiative-quorum-desk.md, section Capabilities
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-1-foundation.md

## Notes

- Assumption: requirements stay as PRD FR ids and story acceptance criteria until Sofia refines this epic into EARS requirements (`refined: false`).
- Decision (2026-12-11): the notification service moved here from Epic 9 (was 9.1) as Story 1.7; Story 1.4's 08:45 reminder and Story 7.7 depend on it.
