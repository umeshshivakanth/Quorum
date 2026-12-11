# 7. External APIs
| API | Base | Auth | Used by | Limits / notes |
|---|---|---|---|---|
| Kite Connect REST | `api.kite.trade` | API key + daily access token | Engine (orders, quotes, history, positions), App (OAuth, journal import) | Orders only from the whitelisted static IP. Respect the SDK's documented rate limits. Historical calls are rate-limited, so queue them |
| Kite WebSocket | `ws.kite.trade` | same | Engine | Instrument cap per connection: keep the chain window plus held positions plus sectors under it; verify the current cap |
| Kite OAuth | `kite.zerodha.com/connect/login` | API key | App | Redirect URL `https://app.<domain>/api/v1/broker/callback`, registered in the Kite developer console |
| NSE FII/DII | `nseindia.com/api/fiidiiTradeReact` | cookie warm-up | App job | Unofficial; likely blocked from datacentre IPs → `IFlowsSource` with manual-entry fallback (PRD Q7) |
| NSE ASM CSV | `nsearchives.nseindia.com/...` | none | App job | Fallback to the older domain; cache last good |
| niftyindices CSVs | `niftyindices.com/IndexConstituent/*` | none | App job | Weekly refresh is enough |
| Screener.in | `screener.in/company/{sym}` | none (scrape) | App (Ledger) | ToS risk; concurrency 2, cache 7 days; behind `IFundamentalsSource` |
| Yahoo Finance | `query1/2.finance.yahoo.com` | crumb | App | Unofficial; global cues only; degrade gracefully |
| Anthropic Messages | `api.anthropic.com` | API key | App | Model id in settings; prompt caching for the system prompt |
| Telegram Bot | `api.telegram.org` | bot token | App outbox | Retries with backoff |
