# 15. Testing strategy
| Layer | What | Tooling |
|---|---|---|
| Unit (Engine.Core) | Every calculator, detector, gate check, exit rule; port the legacy xUnit scenarios that cover **pure** services first (Structure, Voting, Regime, Crt helpers, Tpo, SignalConfidence, EntryCooldown, OptionMath) | xUnit v3, Verify |
| Gate semantics | PASS/FAIL/ABSTAIN tables; fail-closed warm-up; a suppression code for every branch | xUnit theories |
| Determinism | Same day replayed twice → identical cycle and signal hashes | Parity tests |
| Parity | Recorded live day → replay reproduces live output; selected legacy fixtures → composite within tolerance (document where the legacy defects are intentionally *not* reproduced) | Parity tests + golden files |
| Integration | EF migrations, outbox dispatch, ledger transactions under concurrency, mock broker order lifecycle | Testcontainers |
| Contract | gRPC/OpenAPI compatibility; generated TS client compiles | buf breaking, openapi-diff |
| E2E | Login + 2FA, Kite connect (mocked), place/confirm order, kill switch blocks, ledger transfer cool-off, SIP activation ritual | Playwright |
| Chaos-lite | WS disconnect/reconnect, DB unavailable for 30 s, broker rejection | Integration |
