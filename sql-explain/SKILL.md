---
name: sql-explain
description: Use when analyzing slow SQL queries with EXPLAIN/EXPLAIN ANALYZE output - identifies bottlenecks (full scans, N+1, missing indexes, type issues) and proposes specific optimizations
---

# SQL Explain Analyzer

## Overview

Analyze EXPLAIN / EXPLAIN ANALYZE output to identify query bottlenecks.
Look at access type, rows examined, key usage, and propose specific
fixes — not vague "add an index" suggestions.

## When to Use

- A query is slow in production or load testing
- Reviewing query plans before merging
- Diagnosing ISUCON / performance tuning challenges
- Before adding indexes (verify they'll be used)

## How to Run EXPLAIN

| Database | Command |
|----------|---------|
| MySQL | `EXPLAIN ANALYZE <query>` (8.0+) or `EXPLAIN FORMAT=JSON <query>` |
| PostgreSQL | `EXPLAIN (ANALYZE, BUFFERS, VERBOSE) <query>` |
| TiDB | `EXPLAIN ANALYZE <query>` |
| ClickHouse | `EXPLAIN PIPELINE <query>` or `EXPLAIN PLAN <query>` |

## What to Look For (Priority Order)

### 🔴 Red flags (fix immediately)

| Signal | What it means | Fix |
|--------|---------------|-----|
| `type: ALL` | Full table scan | Add index on WHERE/JOIN columns |
| `type: index` (with large rows) | Index full scan | Add covering index or narrower predicate |
| `Using filesort` on large tables | Sort without index | Add index matching ORDER BY |
| `Using temporary` | Temp table created | Rewrite to avoid GROUP BY across joins |
| `rows: 1000000+` examined for small result | Bad index choice | Verify index column order |
| `Extra: Using where; Using join buffer` | Hash join or block nested loop | Add index for join condition |

### 🟡 Yellow flags (review)

| Signal | What it means |
|--------|---------------|
| `type: range` with very large rows | Range scan, may need narrower index |
| `key: NULL` | No index used | Check WHERE/JOIN |
| `rows` estimate vs actual diverges | Stats outdated → ANALYZE TABLE |
| Multiple seq scans in PostgreSQL | Missing indexes |

### 🟢 Good signals

- `type: const`, `eq_ref` — primary key / unique index lookup
- `type: ref` with low rows — secondary index used
- `Using index` — covering index (no row lookup)
- `Using index condition` — ICP (index condition pushdown)

## Workflow

### Step 1: Get the Plan

Run EXPLAIN ANALYZE. For complex queries, use `FORMAT=JSON` for detail.

### Step 2: Identify Hot Operations

Sort operations by `actual time` (PostgreSQL) or estimated cost.
The top 1-3 operations are usually the bottleneck.

### Step 3: Trace Backward

For the slowest operation, ask:
- What index could turn it into a faster type? (`ALL` → `range` → `ref` → `eq_ref`)
- Is the predicate sargable? (no functions on indexed columns)
- Is there a covering index opportunity?

### Step 4: Propose Specific Fixes

NOT: "Add an index"
INSTEAD: "Add `INDEX(user_id, created_at DESC)` to cover WHERE user_id=? ORDER BY created_at DESC"

### Step 5: Verify

After applying the fix:
1. Re-run EXPLAIN — confirm new plan uses the index
2. Re-run ANALYZE — confirm actual time improved
3. Check no regression in other queries (`pt-query-digest`, slow log)

## Common Anti-Patterns

| Pattern | Problem | Fix |
|---------|---------|-----|
| `WHERE DATE(created_at) = ?` | Function on column → no index | `WHERE created_at >= ? AND < ?` |
| `WHERE col LIKE '%foo%'` | Leading wildcard → no index | FULLTEXT or trigram index |
| `WHERE col + 1 = 10` | Math on column | Move math to literal: `col = 9` |
| `OR` across columns | Index union may help | Split into UNION ALL |
| `IN (subquery)` | May materialize | Try EXISTS or JOIN |
| `NOT IN` with NULL | Always returns empty | Use NOT EXISTS or filter NULL |

## Output Format

```
🔍 Query Plan Analysis

Slowest operation: Seq Scan on orders (actual: 3245ms)
Rows examined: 5,200,000 → Rows returned: 12

Root cause:
  WHERE customer_id = 42 AND status = 'pending'
  No index on (customer_id, status)

Recommended fix:
  CREATE INDEX idx_orders_customer_status
    ON orders (customer_id, status);

Expected impact:
  Type: ALL → ref
  Rows examined: 5.2M → ~12
  Estimated time: 3245ms → <5ms

Verification steps:
  1. EXPLAIN ANALYZE the query — confirm "Index Scan using idx_orders_customer_status"
  2. Run actual workload — measure improvement
  3. Check slow log doesn't show new regressions
```

## Rules

1. NEVER suggest "add an index" without specifying columns AND order
2. ALWAYS verify the proposed index will be used (re-run EXPLAIN)
3. ALWAYS consider covering indexes for hot read paths
4. ALWAYS check for sargable predicates (no functions on indexed columns)
5. NEVER skip ANALYZE TABLE if stats look stale

## Red Flags — STOP

- "Just add indexes everywhere" → indexes have write cost, be specific
- "The query looks fine, must be hardware" → read the plan first
- "Optimizer should figure it out" → it can't if predicates aren't sargable
- "Skip the verification, the plan looks better" → measure actual time
