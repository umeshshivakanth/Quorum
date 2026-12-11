# Appendix A — Evidence index (where things live in the source)
- Startup / DI / timers: `OptionsTrendDesk/App.xaml.cs` (DB migrate, auth modes, service wiring, ledger timer every 1 min, ASM timer every 24 h, scan scheduler).
- Engine cycle: `ViewModels/MainViewModel.cs` `RunEngineCycle` (~line 9079), timers (~4291–4591): engine 30 s, market status 5 s, MIS exit 30 s, broker sync 60 s, outcome 1 min, global cues 5 min, pre-market 60 s, snapshot N min, CSV audit 5 min, log flush 250 ms, live bar 100 ms.
- Composite: `Services/TrendEngine.cs` (`Compute`, lines ~150–300).
- Validation gate: `MainViewModel.cs` `RunValidationGate`.
- Orders: `Services/KiteStreamService.Subscriptions.cs` `PlaceKiteOrder` (market orders on NFO); callers in `MainViewModel.cs` (`ExecuteOrder`, `ExecuteStrategy`, auto-hedge, `ClosePosition`).
- Config: `OptionsTrendDesk/appsettings.json` (secrets are placeholders there; the real ones are in gitignored `appsettings.Local.json`, and also, wrongly, in tracked `.env.example`).
- User guides: `docs/CHARTS_USER_GUIDE.md`, `docs/EQUITY_USER_GUIDE.md`; audit: `docs/AUDIT_REPORT.md`, `docs/CRT_FVG_AUDIT.md`; migration plan: `docs/docker-migration.md`.
- Tests: `OptionsTrendDesk.Tests/` (1,558 `[Fact]`/`[Theory]`), fixtures in `HistoricalFixtures/`.
