# 9. Database schema (PostgreSQL)
Schemas per module: `identity`, `market`, `signals`, `execution`, `research`, `ledger`, `app`.

Key tables (DDL abridged; EF Core migrations are authoritative):

```sql
-- market
create table market.instrument (token bigint primary key, exchange text, tradingsymbol text, underlying text,
  kind text, strike numeric, expiry date, lot_size int, tick_size numeric, as_of date not null);
create table market.candle (underlying text, tf text, open_time timestamptz, o numeric, h numeric, l numeric,
  c numeric, volume bigint, oi bigint, primary key (underlying, tf, open_time)) partition by range (open_time);
create table market.factor_cycle (session_id uuid, as_of timestamptz, underlying text, spot numeric,
  scores jsonb, raw_composite numeric, composite numeric, label text, confidence numeric,
  gamma_risk text, regime text, warm boolean, schema_version int, primary key (underlying, as_of))
  partition by range (as_of);
create table market.oi_snapshot (underlying text, as_of timestamptz, put_oi bigint, call_oi bigint, pcr numeric,
  primary key (underlying, as_of));

-- signals
create table signals.signal (id uuid primary key, session_id uuid, strategy_id text, mode text, source text,
  direction text, instrument jsonb, confidence numeric, reasons jsonb, gate jsonb, invalidation jsonb,
  targets jsonb, status text, emitted_at timestamptz, closed_at timestamptz, outcome jsonb);
create table signals.suppression (id bigserial primary key, session_id uuid, strategy_id text, at timestamptz,
  direction text, reason_code text, detail jsonb);

-- execution
create table execution.order (id uuid primary key, idempotency_key text unique, signal_id uuid null,
  broker_order_id text, tradingsymbol text, side text, qty int, product text, type text, status text,
  avg_fill numeric, origin text, created_at timestamptz, updated_at timestamptz);
create table execution.position (...);  create table execution.risk_day (...);

-- app
create table app.outbox (id bigserial primary key, kind text, payload jsonb, created_at timestamptz,
  attempts int default 0, delivered_at timestamptz null, last_error text);
create table app.audit_event (id bigserial primary key, at timestamptz, actor text, action text, data jsonb);
-- audit_event: INSERT-only role; UPDATE/DELETE revoked
create table app.setting (key text, version int, value jsonb, changed_by text, changed_at timestamptz,
  primary key (key, version));
```

Ledger tables port the legacy EF entities, adding: `unique (symbol, as_of_date)` on `fundamental_snapshot` and `asm_list_entry`; the PostgreSQL `xmin` row-version on `trading_corpus`; FKs with `on delete restrict`.

Retention: candles and cycles kept indefinitely (small); suppressions 2 years; tick Parquet in object storage indefinitely (lifecycle to cold tier after 90 days).
