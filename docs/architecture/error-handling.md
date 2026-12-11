# 17. Error handling
- Domain errors are typed (`RiskRejected`, `WallViolation`, `BrokerRejected`, `NotWarm`, …) and map to problem+json codes.
- Engine: an exception in one strategy is caught and logged, and that strategy is disabled for the session (circuit breaker). The actor continues. An exception in core calculators marks the cycle `degraded` and emits nothing.
- Broker errors: retry only idempotent reads; **never auto-retry an order placement**. Surface it to the user with the broker's message.
- External scrapes: timeouts, cached last-good value, `stale` flag on the UI.
- The outbox retries with exponential backoff, up to 24 h; after that it goes to the dead-letter list in the Health page.
