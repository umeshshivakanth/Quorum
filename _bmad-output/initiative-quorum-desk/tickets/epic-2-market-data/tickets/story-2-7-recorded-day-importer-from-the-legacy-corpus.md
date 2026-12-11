---
tracker_id: "KAN-36"
remote: "https://umeshshivakanthprojects.atlassian.net/browse/KAN-36"
id: 7
type: story
title: "Recorded-day importer from the legacy corpus"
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

# Recorded-day importer from the legacy corpus

## Description

As the researcher, I want a curated set of legacy fixture days converted to Quorum's replay format, so that replay, parity and regression tests have real data from day one (moved from Epic 13).

## Requirements

- **AC1:** `tools/legacy-import` reads the legacy `HistoricalFixtures/<Index>/<yyyy>/<MMM>/` day files (read-only; the legacy repo is not modified).
- **AC2:** Before import it **validates** the corpus and reports: the `Sept`/`Sep` folder inconsistency, `TICKS_*` files mixed with candle files, empty or stub files, and missing trading days per the calendar.
- **AC3:** It imports a curated list (at least 20 days, including the 2026-05-22 cold-start day and a mix of trend, range and expiry days) into Parquet in the replay format, plus `market.candle` rows.
- **AC4:** The import is idempotent (re-running changes nothing) and writes a manifest with checksums.
- **AC5:** The validation report is committed to `docs/data/legacy-corpus-report.md`.

Verify: Every acceptance criterion in the story file passes.

## References

- parent — _bmad-output/initiative-quorum-desk/tickets/epic-2-market-data/epic-2-market-data.md
- prd — docs/prd/epic-list.md
- prd — docs/prd/epic-2-market-data-engine.md
