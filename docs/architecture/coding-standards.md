# 16. Coding standards (critical rules for Dev agents)
1. **Never call `DateTime.Now/UtcNow/Today`** in `Engine.Core`, `Engine.Host`, `Replay` or `Ledger.Core`. Inject `IClock`. Enforced by an analyzer/architecture test.
2. **All market state mutation happens inside a `SessionActor` message handler.** No shared mutable state, no locks in engine code.
3. **Signals are created only by `EmissionGate`.** Strategies return candidates; they never alert, persist or order.
4. **Every gate check returns PASS, FAIL or ABSTAIN.** Missing data is ABSTAIN, never PASS.
5. **Every component with intraday state implements `IResettable.ResetForNewSession()`** and declares its `WarmupRequirement`.
6. **Money and prices use `decimal` in Execution and Ledger;** `double` is allowed in analytics only.
7. **No absolute file paths.** Storage goes through `IObjectStore`/DB only.
8. **Writes that change balances or orders use one DB transaction plus the outbox.** Never fire-and-forget I/O.
9. **Config is read through typed, validated options** (`ValidateOnStart`). A config key nothing reads fails the build (options-schema test).
10. **Frontend:** no trading math in TypeScript; render server values only. Every live widget handles loading, stale, error and empty states.
11. **Times:** store UTC; display IST (`Asia/Kolkata`) through one formatter.
