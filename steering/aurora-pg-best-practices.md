# Aurora PostgreSQL Best Practices

Post-migration best practices for operating on Aurora PostgreSQL. Sourced from the `amazon-aurora-postgresql` Kiro power steering files (`aurora-postgres.md` and `aurora-postgres-mcp.md`).

## MCP Tool Usage Policy

- Default to read-only. Refuse writes unless user authorizes with "RUN IT".
- Dry-run first: request `EXPLAIN` plan before heavy queries (>5s or large scans).
- Bound queries: always include `LIMIT 50` on browsing, narrow with `WHERE` predicates.
- Error handling: surface error message, then propose a fixed query.
- Privacy: redact emails/phones; aggregate where possible. Never echo secrets or full PII.

## SQL Style Guide

- Use ANSI SQL compatible with Aurora PostgreSQL.
- Qualify tables as `schema.table`.
- Use CTEs for clarity; prefer window functions over correlated subqueries.
- Timestamps: treat as UTC unless column or prompt says otherwise.
- Avoid `SELECT *`; target only needed columns; push down filters; avoid functions on indexed columns in WHERE.

## Schema Design Rules

- Normalize to 3NF; denormalize only when proven necessary.
- Use precise types: `INT` over `BIGINT`, `VARCHAR(50)` over `VARCHAR(255)`.
- Apply `NOT NULL` where required; use `CHECK` for limited value sets.
- Use `TIMESTAMPTZ` for all timestamps.
- Include `created_at`/`updated_at` columns.
- Primary keys: `SERIAL`/`BIGSERIAL` default, UUID only when needed.
- Foreign keys: always define FKs, choose `ON DELETE` behavior, index all FK columns.

## Index Strategy

### Always Index
- Foreign keys (not auto-indexed in PostgreSQL)
- `WHERE`, `ORDER BY`, `GROUP BY`, `JOIN` columns

### Index Patterns
- Composite: order by selectivity (most selective first)
- Covering: use `INCLUDE` for SELECT columns
- Partial: for common filters (`WHERE status = 'active'`)
- Expression: for computed columns

### Never Index
- Low-cardinality columns alone (unless in composite)
- Every column (write overhead)
- Redundant indexes (`(a,b)` already covers `(a)`)
- Small tables (< 1000 rows)

### Finding Missing Indexes
```sql
-- Sequential scans (no extension needed)
SELECT schemaname, tablename, seq_scan, seq_tup_read, idx_scan,
    seq_tup_read / NULLIF(seq_scan, 0) AS avg_seq_tup,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_stat_user_tables
WHERE seq_scan > 0
ORDER BY seq_tup_read DESC LIMIT 20;
```

### Unused Indexes
```sql
SELECT schemaname, tablename, indexname, idx_scan,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0 AND indexrelname NOT LIKE '%_pkey'
ORDER BY pg_relation_size(indexrelid) DESC;
```

## Query Development

### Always
- `WHERE` with indexed columns
- `LIMIT` for large result sets
- Batch large operations
- Specify column names explicitly
- Use `INSERT ... ON CONFLICT` for upserts
- Wrap multi-statement ops in transactions
- Use `RETURNING` for inserted/updated data

### Never
- Full table scans without `WHERE` on production
- `SELECT *` in application code
- Unbounded queries without `LIMIT`
- Deploy without `EXPLAIN ANALYZE`
- Long transactions (blocks autovacuum)

## Safe Schema Changes

### Low-Risk (Fast/Instant)
- Adding nullable columns
- Adding columns with defaults (PG 11+)
- Changing defaults (metadata only)
- Renaming tables/columns (metadata only)
- `CONCURRENTLY` index operations
- Dropping columns (PG 11+, metadata only)

### Non-Blocking Patterns
```sql
-- Add nullable column (instant)
ALTER TABLE users ADD COLUMN last_login TIMESTAMPTZ;

-- Add column with default (PG 11+, instant)
ALTER TABLE users ADD COLUMN status VARCHAR(20) DEFAULT 'active';

-- Add check constraint safely
ALTER TABLE users ADD CONSTRAINT check_age CHECK (age >= 18) NOT VALID;
ALTER TABLE users VALIDATE CONSTRAINT check_age;

-- Create index without blocking writes
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);

-- Add foreign key safely
ALTER TABLE orders ADD CONSTRAINT fk_customer
  FOREIGN KEY (customer_id) REFERENCES customers(id) NOT VALID;
ALTER TABLE orders VALIDATE CONSTRAINT fk_customer;
```

### Changing Column Type (Shadow Column)
```sql
ALTER TABLE orders ADD COLUMN amount_new DECIMAL(12,2);
UPDATE orders SET amount_new = amount WHERE amount_new IS NULL LIMIT 10000;
-- Repeat in batches, deploy dual-write code, verify, then swap:
BEGIN;
ALTER TABLE orders DROP COLUMN amount;
ALTER TABLE orders RENAME COLUMN amount_new TO amount;
COMMIT;
```

## Connection Management

### This Project's Pattern (Node.js pg Pool)
The app uses `pg.Pool` in `lib/db.ts` with:
- `max: 20` connections
- `idleTimeoutMillis: 30000`
- `connectionTimeoutMillis: 2000`
- SSL when `PGSSLMODE=require`

### Best Practices
- Writer endpoint for writes, reader endpoint for reads
- DNS TTL < 30s
- Consider RDS Proxy for high-concurrency or Lambda
- Test failover before production

## Monitoring & Maintenance

### Statistics
```sql
VACUUM ANALYZE table_name;  -- After migrations or bulk loads
ANALYZE;                     -- Entire database
```

### Bloat Detection
```sql
SELECT schemaname, relname AS tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||relname)) AS size,
    n_dead_tup, n_live_tup,
    round(100.0 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 2) AS dead_pct
FROM pg_stat_user_tables
WHERE n_dead_tup > 1000
ORDER BY n_dead_tup DESC LIMIT 20;
```

### Autovacuum Tuning (High-Churn Tables)
```sql
ALTER TABLE high_churn_table SET (
    autovacuum_vacuum_scale_factor = 0.05,
    autovacuum_analyze_scale_factor = 0.05
);
```

### Slow Query Logging
```sql
ALTER SYSTEM SET log_min_duration_statement = 1000;  -- 1 second
SELECT pg_reload_conf();
```

### CloudWatch Alerts to Configure
- CPUUtilization > 80%
- DatabaseConnections approaching max
- FreeableMemory low
- ReadLatency/WriteLatency spikes
- BufferCacheHitRatio < 95%

## Post-Migration Checklist

After migrating from Heroku to Aurora:
1. Run `ANALYZE VERBOSE;` to gather fresh statistics
2. Verify all indexes exist and are being used
3. Enable Performance Insights
4. Configure CloudWatch alarms
5. Enable slow query logging
6. Test failover behavior
7. Set backup retention to 7+ days for production
8. Enable encryption at rest (KMS)
9. Review and tune connection pool settings for Aurora
10. Consider enabling `pg_stat_statements` extension for query analysis
