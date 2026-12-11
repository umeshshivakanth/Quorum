# Epic 1 — Foundation, app auth and broker connectivity

**Goal:** a running, secured skeleton. Local Docker stack, CI with secret scanning, app login with 2FA, daily Kite connect, instrument catalogue, market calendar, clock abstraction, settings and a health page. After this epic the owner can log in, connect Kite and see a health page that shows broker status. There are no market features yet.

## Story 1.1 — Monorepo scaffold, CI and local Docker stack

As the developer, I want the solution, web app, Compose stack and CI in place, so that every later story has a working build, test and run loop.

**Acceptance criteria**
1. The repo layout matches `docs/architecture/source-tree.md`: .NET 10 solution with `Quorum.Engine.Core`, `Quorum.Engine.Host`, `Quorum.Broker.Abstractions`, `Quorum.Broker.Mock`, `Quorum.Data`, `Quorum.App`, `Quorum.Contracts`, plus test projects; `web/` with React 19 + Vite + TypeScript; `Directory.Packages.props` pins versions.
2. `docker compose -f deploy/docker-compose.yml up -d` on Docker Desktop starts `caddy`, `app`, `engine`, `postgres` (18) and `minio`. `https://localhost` serves a placeholder SPA through Caddy's internal CA.
3. GitHub Actions on every PR: `dotnet build`, `dotnet test`, `pnpm lint`, `pnpm test`, **gitleaks** (fails the build on any secret), and an architecture test that enforces the boundary rules (Engine.Core references only the BCL).
4. `.env.example.template` lists every required variable without values; `.env` is gitignored (checked by a test).
5. The README has the local run instructions, including the Docker Desktop autostart and no-sleep note (owner task O4).

## Story 1.2 — Clock, calendar and IST time handling

As the developer, I want one injected clock and an authoritative market calendar, so that the engine is deterministic and knows trading days, sessions and expiries (NFR-DET-1, FR-MD-8).

**Acceptance criteria**
1. `IClock` (`UtcNow`) lives in `Engine.Core`, with `SystemClock` and a `ManualClock` for tests. An analyzer or architecture test fails the build on `DateTime.Now`, `DateTime.UtcNow` or `DateTime.Today` in Engine, Replay or Ledger projects.
2. `MarketCalendar` answers: is a trading day, session phase (pre-open, open 09:15–15:30 IST, closed), next/previous trading day, and the weekly and monthly expiry date per underlying. It is backed by a versioned holiday/expiry data file in the repo that the owner can update.
3. All timestamps are stored in UTC. One shared IST formatter is used for display (C# and TS).
4. Unit tests cover: a holiday, a weekend, an expiry moved because of a holiday, and the DST-free IST offset.

## Story 1.3 — App user authentication with 2FA

As the owner, I want to log in to Quorum with a password and an authenticator code, so that nobody else on my network can reach the trading cockpit (FR-AUTH-5, NFR-SEC-2).

**Acceptance criteria**
1. ASP.NET Core Identity with a single seeded user (created by a first-run setup page that disappears afterwards).
2. TOTP 2FA is mandatory. Enrolment shows a QR code and recovery codes.
3. Cookie auth, SameSite=Strict, CSRF protection on all mutating endpoints, lockout after 5 failed attempts.
4. Every API route and the SignalR hub require authentication (an integration test enumerates the routes).
5. The login and 2FA screens work in the SPA, with clear error states.

## Story 1.4 — Daily Kite connect and token store

As the owner, I want a one-click daily Kite login and a reminder when it's needed, so that the engine always has a valid broker session (FR-AUTH-1..3).

**Acceptance criteria**
1. `GET /api/v1/broker/login-url` returns the Kite login URL. `GET /api/v1/broker/callback` exchanges the `request_token` for an access token, using the redirect URL proven in Story 0.1.
2. The token is encrypted with Data Protection, stored in Postgres, never logged, and never returned to the browser.
3. `GET /api/v1/broker/status` reports: connected / expired / missing, user id (masked), and token issue time. The App pushes a new token to the Engine via the gRPC `UpdateBrokerSession` command.
4. A Quartz job at 08:45 IST on trading days sends a reminder (in-app now; Telegram once Epic 9 lands) if there is no valid token.
5. **No broker password or TOTP secret is stored anywhere** (PRD Q2). A test scans the configuration schema for such keys.

## Story 1.5 — Instrument catalogue sync

As the engine, I want an up-to-date instrument catalogue, so that tokens, lot sizes and option chains are never hard-coded (FR-MD-2, PRD Q9).

**Acceptance criteria**
1. A Quartz job at 08:30 IST (and on demand) downloads the Kite instruments dump for NSE, NFO, BSE and BFO, and upserts `market.instrument` with `as_of`.
2. A resolver API returns: the index token for each underlying, the near-month future, the nearest expiry, and the option chain for ATM ± N strikes with lot size and tick size.
3. The SENSEX/BANKEX BSE trading-symbol whitelist rule from the legacy resolver is ported, with tests.
4. If the sync fails, the last good catalogue is used and the health page shows it as stale.

## Story 1.6 — Settings store and health page v1

As the owner, I want versioned settings and one page that shows whether everything is working, so that I can trust the system before market open (FR-SET-1, FR-SET-2, FR-SET-4).

**Acceptance criteria**
1. Typed options with `ValidateOnStart` for the Engine, Risk, Alerts and AI sections. Default values come from the legacy `appsettings.json`, with the audit corrections (e.g. `Mtf.Enforce=true`, ReversalEntry shadow on).
2. Settings are stored in `app.setting` with a version history, who changed them and when. There is a settings screen for viewing and editing them. Risk-section edits during market hours require an extra confirmation.
3. A health page shows: broker status, Engine status (gRPC `GetStatus`), DB status, last instrument sync, calendar status for today, and container uptime. It auto-refreshes.
4. An options-schema test fails the build if a configuration key exists that no code reads (lesson from the unused `Trading:AutoTrade`).
