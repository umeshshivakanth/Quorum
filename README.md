# Quorum

Web rebuild of the OptionsTrendDesk desktop app, built with the BMAD method.

- **Quorum Desk**: intraday index-options decision desk (NIFTY / BANKNIFTY / SENSEX)
- **Quorum Ledger**: equity SIP-Worthy and Trade Setups framework

Status: planning. Start with [`docs/prd.md`](docs/prd.md). The architecture comes next.

The legacy `OptionsTrendDesk` repository is a read-only reference, used for parity tests and fixtures. Do not copy its code or `HistoricalFixtures/` in here wholesale.

## Secrets
Never commit credentials. Use a secret manager or a local `.env` file, which is gitignored.
