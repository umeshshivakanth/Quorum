# 20. Risks and open items
| Risk | Impact | Mitigation |
|---|---|---|
| The Kite .NET SDK lags .NET 10 or API changes | Blocks the engine | Spike in Epic 1. Thin own REST/WS client as a fallback (protocol is documented) |
| WebSocket instrument cap vs ALL mode + chains + sectors | Missing data | Measure in the spike. Shrink chain windows in ALL mode; second connection if allowed |
| NSE flows blocked from the datacentre IP | Factor goes ABSTAIN | Manual entry in the UI + an alternative source (PRD Q7) |
| Porting effort for `PriceActionService` (≈5.7k lines) | Schedule | Port only what the v1 strategies consume; the rest goes to the plug-in backlog |
| Single VPS = single point of failure | Missed session | Daily backup; a documented 30-min rebuild runbook; the broker's own app is the manual fallback for exits |
| Parity with legacy is impossible where legacy is wrong | Confusing test results | Parity is measured against **recorded Quorum days**. Legacy parity is used only on audited-correct components |

**Owner inputs:** none blocking. The cloud provider and domain are deferred to phase 2 (owner decision 2026-12-11). Live API orders stay off until then.
