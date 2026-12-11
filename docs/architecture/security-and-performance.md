# 14. Security and performance
**Security**
- App login with TOTP 2FA, lockout, secure SameSite=Strict cookies, CSRF tokens on mutating REST, strict CSP (no inline scripts), HSTS via Caddy.
- The Kite access token is encrypted with Data Protection; it is never logged and never sent to the browser.
- The order endpoint requires `confirm=true` + `Idempotency-Key` + a recent re-authentication (≤12 h) for live mode.
- The audit log is insert-only (DB role grants). Settings changes are versioned.
- AI prompts exclude account identifiers; positions are sent only as relative sizes [configurable].
- gitleaks in CI, Dependabot, and CodeQL for C# and TS.
- Single-user, but authorisation is still checked per request (to be ready for a viewer role later).

**Performance budgets** (from NFR-PERF)
- Engine cycle ≤500 ms p95 per underlying (target; the 3 s NFR is a ceiling). Measured with OTel histograms.
- Tick → browser ≤1 s p95. SignalR payload ≤20 KB per update after diffing.
- Initial SPA load ≤300 KB gzipped for the cockpit route (charts lazy-loaded).
