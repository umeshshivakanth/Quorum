# Quorum — Product Requirements Document (PRD)

_Web rebuild of OptionsTrendDesk. Product family: **Quorum Desk** (intraday index options) and **Quorum Ledger** (equity SIP-Worthy + Trade Setups)._

| Field | Value |
|---|---|
| Version | 0.4 (PO checklist fixes; sharded into docs/prd/) |
| Date | 2026-12-11 |
| Author | Claude (from a read-only analysis of `D:\GitHub\OptionsTrendDesk`, `master` @ `623910a`) |
| Source app | OptionsTrendDesk — WPF / .NET 8 Windows desktop app (`net8.0-windows10.0.26100.0`) |
| Target | A web application with equivalent (or deliberately reduced) functionality, built with the BMAD method |
| Status | Owner accepted all §13 recommendations on 2026-12-11. Product name: **Quorum** |

### How to read the confidence tags

Each requirement says where it came from, so the PM and Architect know how much to trust it:

- **[C] Confirmed**: read directly in the source code on `master`.
- **[D] Docs**: taken from the repository's own docs (`docs/*.md`, in-app help). Not re-verified line by line. The docs lag the code in several places (see §12).
- **[I] Inferred**: my reading of intent from names, comments or the UI layout. Verify it before building.
- **[GAP]**: ambiguous, contradictory or missing behaviour. It needs an owner decision.

Rebuild disposition per feature: **CORE** (must have for v1), **PORT+FIX** (rebuild, but fix the known defect first), **DEFER** (experimental or shadow-only today, so not v1), **DROP** (recommend not rebuilding).

---

## Sections

- [0. Read this first: candid assessment](./read-this-first-candid-assessment.md)
- [1. Goals and background context](./goals-and-background-context.md)
- [2. Personas](./personas.md)
- [3. Glossary (domain)](./glossary.md)
- [4. Module map and rebuild disposition](./module-map-and-rebuild-disposition.md)
- [5. Functional requirements](./functional-requirements.md)
- [6. Data model (current, to migrate) [C]](./data-model.md)
- [7. External integrations](./external-integrations.md)
- [8. Non-functional requirements](./non-functional-requirements.md)
- [9. UI design goals (for the UX Expert)](./ui-design-goals.md)
- [10. Technical assumptions (recommendations, for the Architect to challenge)](./technical-assumptions.md)
- [11. Epics (BMAD)](./epic-list.md)
- [12. Do-not-port list (known defects on `master`)](./do-not-port-list.md)
- [13. Decisions (accepted by the owner on 2026-12-11)](./decisions.md)
- [14. Next steps](./next-steps.md)
- [Appendix A — Evidence index (where things live in the source)](./appendix-a-evidence-index.md)
- [Appendix B — What I did not verify](./appendix-b-what-i-did-not-verify.md)

## Epic files (stories with acceptance criteria)

- [Epic 0 — Spike: de-risk the broker integration](./epic-0-spike-broker-integration.md)
- [Epic 1 — Foundation, app auth and broker connectivity](./epic-1-foundation.md)
- [Epic 2 — Market data engine](./epic-2-market-data-engine.md)
- [Epic 3 — Composite engine and options analytics](./epic-3-composite-and-analytics.md)
- Epics 4–17: story lists in [epic-list.md](./epic-list.md). Acceptance criteria are written one epic ahead of development.
