# PO Master Checklist — Quorum (PRD v0.3 + Architecture v0.2)

| Field | Value |
|---|---|
| Date | 2026-12-11 |
| Project type | Greenfield, with UI (web SPA + .NET backend) |
| Documents reviewed | `docs/prd.md` v0.3, `docs/architecture.md` v0.2. **No** `front-end-spec.md` yet |
| Sections skipped | Brownfield-only items (Section 7 risk-to-existing-system, and the brownfield items in 1.2/2/3). Quorum is a new repo; the legacy app keeps running separately and is not modified |
| Reviewer | Claude (BMAD PO role) |

## Verdict: **CONDITIONAL** → **APPROVED after the fixes applied in this same change**

The plan was sound but **not developable as written**. Six issues blocked the SM from drafting stories: no MVP cut, no stories with acceptance criteria, wrong sequencing for fixtures and the spike, a hosting contradiction, an unrealistic availability NFR, and owner tasks that weren't written down. All six are fixed in the documents in this change (see "Fixes applied"). The open items below are **should-fix** and do not block Epics 0–3.

## Category summary

| # | Category | Status | Critical issues found |
|---|---|---|---|
| 1 | Project setup & initialisation | ✅ PASS (after fix) | Spike 0.1 existed only in the architecture, not the epic list → added as **Epic 0** |
| 2 | Infrastructure & deployment | ⚠️ PARTIAL | PRD §10 and Q8 still said "Mumbai VPS with static IP" after the owner chose local Docker → fixed. DB migrations, CI and Compose come before feature work ✅. Backup is weak in phase 1 (pg_dump to a synced folder) — acceptable for single-user |
| 3 | External dependencies & integrations | ⚠️ PARTIAL | The Kite OAuth redirect URL for `https://localhost` must be registered by the owner and **verified** in the spike (legacy used `http://127.0.0.1:8000`). NSE flows have no fallback until FR for manual entry is built (Epic 10). Licensed data (Q7) is undecided but not blocking v1 single-user |
| 4 | UI/UX | ⚠️ PARTIAL | No front-end spec. **Not blocking Epics 0–3** (no cockpit UI before Epic 4). Must exist before Epic 4 starts |
| 5 | User / agent responsibility | ❌ → ✅ | Owner-only tasks were never written down (Kite dev-console setup, rotating leaked keys, Telegram bot, Anthropic key, Docker Desktop power settings) → added PRD §11.0 "Owner tasks" |
| 6 | Feature sequencing & dependencies | ❌ → ✅ | (a) Parity and replay tests in Epics 2/3 need recorded or imported market days, but the fixture importer was in **Epic 13** (last) → moved to **Story 2.7**. (b) Epic 8 assumed live orders; local Docker has no static IP → live-order story moved to phase 2 (8.8), mock broker first. (c) Epic 9 alerts are needed by Epic 7's reversal watch; dependency now explicit |
| 7 | Risk management (brownfield) | N/A | — |
| 8 | MVP scope alignment | ❌ → ✅ | The PRD listed 17 epics with **no MVP line**. Added §11.1: **MVP = Epics 0–9 + 11**; v1.1 = 10, 12, 13; Track 2 (Ledger) = 14–16; post-v1 = 17 |
| 9 | Documentation & handoff | ⚠️ PARTIAL | No ADR files yet (index only). The sharded docs and epic files are now in place. Help content (MDX) is not yet planned in a story |
| 10 | Post-MVP considerations | ✅ PASS | Plug-in contract, phase-2 cloud move and Ledger track are clearly separated |

## Fixes applied in this change

1. **PRD §11.0 Owner tasks** (new): Kite developer app + redirect URL, rotate the leaked legacy secrets, Telegram bot + chat id, Anthropic key, Docker Desktop autostart and no-sleep, choose the trading days to run.
2. **PRD §11.1 MVP definition** (new) and a re-sequenced epic list with **Epic 0 (spike)** and **Story 2.7 (recorded-day importer)**.
3. **PRD §10 and Q8** now match the local-Docker decision.
4. **NFR-REL-4** split: phase 1 (local) "best effort; health page shows gaps"; phase 2 keeps ≥99.5% during market hours.
5. **Epic files with stories and acceptance criteria** for Epics 0–3 (`docs/prd/epic-0-…` to `epic-3-…`). Epics 4–17 keep story lists; their ACs must be written before each epic starts (SM task).
6. **Sharded** both documents for the SM/Dev agents (`docs/prd/`, `docs/architecture/`), with BMAD-standard file names (`tech-stack.md`, `coding-standards.md`, `source-tree.md`).

## Should-fix (not blocking Epics 0–3)

| # | Item | Owner | When |
|---|---|---|---|
| S1 | Front-end spec (UX Expert) | UX | Before Epic 4 |
| S2 | Write ADR-001..008 as files | Architect | During Epic 1 |
| S3 | Decide the FII/DII fallback (manual entry vs alternative source) | Owner | Before Epic 10 |
| S4 | Acceptance criteria for Epics 4–9, 11 | SM/PO | One epic ahead of development |
| S5 | Help content plan (port the legacy user guides to MDX) | PM | Before Epic 4 |
| S6 | Decide which legacy pure services to port verbatim vs rewrite (list per story) | Architect/Dev | Per story |

## Risks the reviewer wants on record

- **The scope is still large for one developer working with AI agents.** MVP is 11 epics, about 60 stories. Expect months, not weeks. The single biggest de-risking lever is Epic 0. If the Kite SDK doesn't work on .NET 10, the engine adapter story grows a lot.
- **Running locally means signals only, no live API orders.** Make sure that is acceptable for the length of phase 1. If phase 1 runs for months, live orders will be manual in Kite the whole time.
- **Parity tests depend on good recorded days.** The legacy corpus has known holes (the `Sept` folder typo, TICKS pollution, missing Sensex days). Story 2.7 must validate the corpus before import, not after.
