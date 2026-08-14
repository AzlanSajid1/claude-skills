# Indexing Strategies, Schema Type Correctness & Reading EXPLAIN ANALYZE

Use this in Phase 0 to catch schema/index/type issues before anything runs, in Phase 1 to interpret a query plan correctly, and in Phase 2 to pick the right index type and corrected column type — never just "add an index" or "fix the type" without specifying exactly which one and why.

---

## 1. Reading EXPLAIN ANALYZE (Postgres-flavored, concepts transfer to MySQL's EXPLAIN)

- **Seq Scan**: reads every row in the table. Fine for small tables; a red flag on a large table being filtered by a selective condition — usually means a missing or unused index.
- **Index Scan**: uses an index to find matching rows, then fetches the full row from the table. Good — means an index is being used.
- **Index Only Scan**: the index alone has every column the query needs, so it never touches the table itself. Fastest option; achievable by including extra columns in the index (`CREATE INDEX ... INCLUDE (col)` in Postgres) if the query only reads a few columns.
- **Bitmap Heap Scan / Bitmap Index Scan pair**: Postgres's middle ground when a plain index scan would touch too many scattered rows — not inherently bad, but if it's happening on a query that should be highly selective, it can hint the index isn't selective enough.
- **rows=X (actual rows=Y)**: the planner's row estimate vs. what actually happened. A large mismatch usually means outdated table statistics — run `ANALYZE table_name;` before trusting the plan further.
- **Nested Loop / Hash Join / Merge Join**: how the join is executed. Nested Loop is fine for small outer sets but degrades badly if the outer set turns out large (row estimate mismatch strikes again here). Hash Join is generally fine for larger unsorted sets. Merge Join is efficient when both sides are already sorted on the join key (e.g. both indexed on it).
- **Cost values (`cost=0.00..123.45`)**: relative planner cost estimates, not real time — useful for comparing two plans for the *same* query, not for comparing across different queries.
- **Actual Total Time**: this is the real number to optimize against — the top-level node's actual total time is the query's real execution time, and the number to quote in a "Verified Performance Outcome."

**Defense tip:** if asked "how do you know it's actually using the index," the answer is always to point at the plan node type (`Index Scan` / `Index Only Scan` vs `Seq Scan`) — never argue from the query text alone once a plan is available.

---

## 2. Implicit Type Conversions (a primary silent-bottleneck cause)

These are index-defeating bugs that produce no error — the query still returns correct results, just slowly, because the planner must convert every row's value before it can compare, which rules out using an index that would otherwise apply.

### 2.1 Text-to-number comparison
```sql
-- users.id is INTEGER, indexed
SELECT * FROM orders WHERE user_id = '1024';   -- '1024' is a string literal
```
Postgres will usually still cast the literal (not the column) here, so this specific case is often fine — but the direction of the cast matters. The dangerous version is casting the *column*:
```sql
SELECT * FROM orders WHERE CAST(user_id AS TEXT) = '1024';   -- forces a per-row cast, defeats the index
```
**Fix:** never wrap the indexed column in a cast/function; cast the literal side instead, or better, keep types consistent at the schema level so no cast is needed at all.

### 2.2 VARCHAR dates compared to DATE/TIMESTAMP
```sql
-- created_at stored as VARCHAR '2026-08-14', not DATE
SELECT * FROM events WHERE created_at > '2026-01-01';
```
String comparison on a `VARCHAR` date column is lexicographic, not chronological — it happens to work for zero-padded ISO-format strings but breaks range logic the moment format is inconsistent (`'2026-8-1'` vs `'2026-08-01'`), and no B-tree range index behaves the way a real `DATE`/`TIMESTAMP` index would for range queries.
**Fix:** `ALTER TABLE events ALTER COLUMN created_at TYPE TIMESTAMP USING created_at::timestamp;` then index the real timestamp column.

### 2.3 UUID column compared to a bare string without cast
```sql
-- id is UUID
SELECT * FROM sessions WHERE id = 'a1b2c3d4-...';
```
Usually Postgres implicitly casts the literal to `uuid` here and the index is used — but if the column was mistakenly typed as `TEXT` instead of `UUID` (a common student schema mistake when a UUID is generated in application code and just inserted as a string), you lose UUID-specific storage/comparison efficiency and risk format-inconsistent values (mixed case, missing hyphens) silently causing duplicate-looking rows.
**Fix:** type the column as native `UUID`, not `TEXT`/`VARCHAR(36)`, and generate/cast at the application boundary.

### 2.4 How to spot this in EXPLAIN
An implicit conversion often shows up as a `Seq Scan` on a table that clearly has a relevant index defined — that mismatch (index exists, plan doesn't use it) is the tell. Confirm by checking the `Filter:` line in the plan output; if it shows a cast function wrapped around the column, that's the cause.

---

## 3. Bad Schema Type Choices (checkable from `CREATE TABLE` alone, before any query runs)

| Bad choice | Why it's a problem | Fix |
|---|---|---|
| `price FLOAT` / `price REAL` | Binary floating point can't represent most decimal fractions exactly; rounding errors compound across aggregations (`SUM`, `AVG`) — a real problem for anything financial (e.g. churn/revenue calculations) | `price NUMERIC(10,2)` (or `DECIMAL`) — exact decimal arithmetic |
| `created_at VARCHAR(50)` | Breaks range queries, sorting, and date-arithmetic functions; invites inconsistent formats (see 2.2) | `created_at TIMESTAMP` (or `TIMESTAMPTZ` if timezone matters) |
| `status VARCHAR(20)` with no constraint | Nothing stops `'actve'`, `'Active'`, `'ACTIVE '` (trailing space) all being inserted as distinct "valid" values, silently corrupting `GROUP BY`/`WHERE` logic | `CHECK (status IN ('active','inactive','pending'))`, a Postgres `ENUM` type, or a normalized lookup table if the value set will grow |
| Nullable columns that are never actually supposed to be null | Lets bad data in silently (`NULL` where a real value was expected) rather than failing loudly at insert time | Add `NOT NULL` at the column definition once the business rule is confirmed |
| Foreign key type mismatch across tables (`user_id INT` referencing `users.id BIGINT`) | Can silently work on small data then fail or truncate at scale; also prevents some planner optimizations that assume matching types on join keys | Match FK column type exactly to the referenced PK type |
| `JSON`/`JSONB` column used for data that's actually relational (fixed, queryable fields known in advance) | Loses type constraints, foreign key integrity, and query-plan-friendly indexing for those fields; `JSONB` GIN indexes help containment queries but don't replace proper column typing for structured, frequently-filtered fields | Normalize known, frequently-queried fields into real columns; reserve JSON/JSONB for genuinely variable/sparse attributes |
| Auto-increment `SERIAL`/`INT` PK on a table intended for distributed/merged datasets (e.g. combining two research team's data, as in a `pgvector` merge scenario) | Colliding IDs when merging datasets from separate sources — an easy problem to hit in a two-person research project with two separately-seeded databases | `UUID` (or `BIGINT` with a coordinated ID-space split) for PKs on tables that may need to merge with data from another source |

---

## 4. Composite Index Column Ordering — Worked Example

Composite (multi-column) B-tree indexes are ordered left-to-right, and only support efficient lookups on a **prefix** of that order.

```sql
CREATE INDEX idx_orders_user_status ON orders (user_id, status);
```

This index can efficiently serve:
- `WHERE user_id = 42` (uses the first column alone)
- `WHERE user_id = 42 AND status = 'shipped'` (uses both, in order)

It **cannot** efficiently serve:
- `WHERE status = 'shipped'` alone (skips the first column — this falls back to a Seq Scan or a full index scan, not an efficient index lookup)

**Ordering rule:** put the column used most often *alone or as the first filter* leftmost. If both columns are always queried together with equal selectivity, put the more selective one (the one that narrows the row set more) first, since that minimizes the number of rows the second condition has to check.

**Common student mistake:** building `(status, user_id)` because "status is the interesting business column," when in practice every query in the application already scopes by `user_id` first (e.g., "this user's orders with this status") — the ordering should follow actual query patterns, not perceived business importance.

**How to defend this under questioning:** be ready to point at the actual `WHERE` clauses in the application's real queries (not hypothetical ones) as the evidence for the chosen order — "I ordered it `(user_id, status)` because every query in the RetainIQ/RAG-agent pipeline filters by user/session first" is a defensible, specific answer; "composite indexes should have selective columns first" alone is theory without grounding.

---

## 5. Index Type Selection

- **B-tree** (Postgres/MySQL default): equality and range comparisons (`=`, `<`, `>`, `BETWEEN`, sorting). The default choice for most foreign keys and filter columns.
- **Composite (multi-column) B-tree**: see Section 4 for ordering logic.
- **GIN**: full-text search (`tsvector`), JSONB containment (`@>`), array containment. Slower to write to than B-tree, but much faster for these containment-style lookups than a B-tree could ever be.
- **GiST**: geometric/range types, and also usable for full-text search with different tradeoffs than GIN (faster build/update, slightly slower lookup).
- **Hash**: pure equality only, no range/sort support. Rarely the right choice over B-tree unless the workload is exclusively equality lookups at very large scale.
- **Partial index** (`CREATE INDEX ... WHERE condition`): when queries consistently filter to a subset of rows (e.g. `WHERE status = 'active'`), indexing only that subset keeps the index smaller and faster than a full-table index.

## 6. pgvector-specific (embedding / similarity search columns)

- **No index at all**: pgvector will still run similarity queries (`<->`, `<=>` operators) correctly, but as an exact brute-force sequential scan over every row — fine for a few thousand rows, unacceptable at real scale.
- **IVFFlat**: approximate nearest-neighbor index; needs a `lists` parameter tuned to table size (rough rule of thumb: `lists ≈ rows / 1000` for up to ~1M rows, adjust from there) and needs `SET ivfflat.probes = N` at query time to trade recall for speed. Must be built *after* the table has representative data — building it on an empty/small table gives a poor index.
- **HNSW**: newer, generally better recall/speed tradeoff than IVFFlat and doesn't require the same "build after data exists" caveat, but has higher build time and memory cost. Prefer this over IVFFlat unless build time or memory is the binding constraint.
- **Distance operator must match the index's opclass**: an index built with `vector_l2_ops` won't be used by a query using the cosine distance operator (`<=>`) — mismatched operator/opclass is a common silent reason a vector index isn't being used at all, and it won't show as an error, just as a fallback to sequential scan. This is a real recurring risk in any pgvector + CLIP-embedding project where embeddings are generated by an external model and the distance metric convention has to be matched deliberately, not assumed.
- **Dimensionality matters for index build time/memory**: very high-dimensional embeddings (1536+ dims, e.g. some OpenAI/CLIP embeddings) make HNSW index builds meaningfully slower and memory-heavier than smaller (384/768-dim) embeddings — worth checking `EXPLAIN` even after adding an index to confirm it's actually being chosen by the planner.

## 7. Common Anti-Patterns to Flag Regardless of Query Specifics

- Foreign key column with no index on it — every join or cascade delete on that FK does a full scan of the referencing table.
- Function wrapped around an indexed column in `WHERE` (`WHERE LOWER(email) = ...`) — prevents the index from being used unless a matching functional/expression index exists.
- `SELECT *` in a query that's joined into a larger pipeline — pulls unnecessary columns across the network and defeats index-only scans.
- Over-indexing a write-heavy table — every index adds insert/update overhead; don't recommend an index without weighing this against the table's write frequency.
- Implicit type conversions defeating an otherwise-correct index (Section 2).
- Schema-level type choices that cause the above rather than one-off query mistakes (Section 3) — fixing the query without fixing the underlying type just moves the same bug to the next query written against that column.

## 8. Defense-Readiness Checklist (self-check before presenting a fix)

For any recommendation, be able to answer, in one sentence each:
1. What specific evidence (query text pattern, or plan node) shows this is actually the problem?
2. Why does the proposed fix address that specific mechanism, not just "indexes make things faster" in general?
3. What does this fix cost (write overhead, storage, migration effort on existing data)?
4. Is the stated performance outcome measured or projected — and is that distinction stated out loud?

If any of these four can't be answered specifically for the case at hand, the analysis isn't finished yet.
