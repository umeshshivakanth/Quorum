# 7. External integrations
| Integration | Use | Type | Web risk |
|---|---|---|---|
| Zerodha **Kite Connect** REST + WebSocket | Auth, instruments, quotes, historical, ticks (full mode, depth), positions, orders, order trades | Official, paid API | Daily login; SEBI retail-algo rules for API orders (static IP, algo id); one WebSocket per API key, limited instruments per connection [I: verify current limits] |
| Kite login form (`/api/login`, `/api/twofa`) | Headless TOTP login | **Unofficial** | ToS and credential risk. Recommend DROP |
| NSE `api/fiidiiTradeReact` | FII/DII daily flows | Unofficial (cookie-warmed scrape) | Blocks cloud IPs. Need a licensed or alternative source |
| NSE archives `Equity_ASM.csv` | ASM/GSM list | Public file | Low–medium |
| niftyindices.com constituent CSVs | Sector universes | Public file | Low–medium |
| Screener.in company pages | Fundamentals (HTML parse) | **Scrape** | ToS / rate limits; breaks on HTML changes |
| Yahoo Finance chart + quoteSummary (crumb) | Global cues, fundamentals | **Unofficial** | Frequently breaks; ToS |
| Anthropic Messages API | AI advisor, morning brief | Official | Cost control, data-sharing policy |
| Telegram Bot API | Alerts | Official | Low |
| Twilio SMS / WhatsApp | Alerts (disabled) | Official | Cost |
