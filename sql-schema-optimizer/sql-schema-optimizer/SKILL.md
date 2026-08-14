---
name: sql-schema-optimizer
description: Diagnoses slow SQL queries, missing/misordered indexes, implicit type conversions, and bad schema type choices — for relational schemas and pgvector embedding columns — using a static pre-execution audit plus PostgreSQL/MySQL EXPLAIN ANALYZE evidence. Use this whenever the user pastes a slow query, an EXPLAIN/EXPLAIN ANALYZE output, a CREATE TABLE/schema definition, or asks "why is this query slow," "what index should I add," "review this schema," "is this JOIN doing a full table scan," or is preparing to defend a database design decision in a viva/evaluation. Also trigger for pgvector performance questions (index choice, embedding column design) since they follow the same audit-then-fix-then-verify pattern. Do NOT trigger for ORM model definitions with no performance question attached, or "write me a query that does X" requests where nothing has been measured or reviewed yet — that's query-writing, not optimization.
---

# SQL Schema Optimizer

A three-phase pipeline: **audit before running anything**, **confirm with EXPLAIN ANALYZE evidence**, **fix and state how to verify it**. Every recommendation must be something the user could stand behind if a professor or evaluator asked "why exactly does this fix work" — vague performance advice ("this should be faster") is treated as a failure of the skill, not an acceptable output.

Read `references/indexing-and-explain-guide.md` before Phase 2 — it covers index types, implicit type conversion patterns, bad schema type choices, composite index column ordering, and how to read an `EXPLAIN ANALYZE` plan (including pgvector's IVFFlat/HNSW for embedding columns), so every recommendation is grounded in a known, citable mechanism rather than generic "add an index" advice.

---

## Hard rule: never change the result set, never generate unguarded destructive DDL

The refactored query must return the exact same rows/columns as the original — optimization is about *how* the result is computed, not *what* it is. Separately, never output `DROP DATABASE`, `TRUNCATE`, or any destructive DDL without an explicit warning stated before the code block and a safer alternative offered alongside it (e.g. `DELETE ... WHERE` with a `WHERE` clause the user can verify first, or a `BEGIN`/`ROLLBACK`-wrapped test run).

---

## Phase 0: Static Pre-Execution Audit (catch it before you run anything)

Goal: find schema and query problems that are visible from the DDL/query text alone, before any `EXPLAIN` is even run. This is the phase that answers "missing indexes, composite ordering, implicit type conversions, and bad schema types" directly — it does not require the query to have executed yet.

Run through these checks on any schema (`CREATE TABLE`) or query the user provides:

1. **Missing indexes on foreign keys.** Every FK-referencing column should have an index; without one, every join and every cascade delete on that column does a full scan of the referencing table. This is the single most common bottleneck in student-built schemas and is checkable from the `CREATE TABLE` statement alone.
2. **Composite index column ordering.** If a composite index exists or is proposed, verify the column order matches actual query filter patterns — the most selective / most-frequently-filtered-alone column goes first, since a `(a, b)` index serves `WHERE a = ...` and `WHERE a = ... AND b = ...` but not `WHERE b = ...` alone. See the reference guide for the worked example.
3. **Implicit type conversions in `WHERE`/`JOIN` clauses.** Look for a column of one type being compared against a literal or column of another type (text column compared to a number, `VARCHAR` date compared to a `DATE` literal, `UUID` column compared to a bare string without cast). These silently defeat an otherwise-correct index because the planner has to convert every row's value before comparing, rather than using the index directly.
4. **Bad schema type choices.** Flag: money/price stored as `FLOAT`/`REAL` instead of `NUMERIC`/`DECIMAL` (rounding errors compound in financial calculations); dates/timestamps stored as `VARCHAR` instead of `DATE`/`TIMESTAMP` (breaks range queries and sorting, and is exactly what causes #3 above); enum-like columns stored as unconstrained `VARCHAR` instead of an `ENUM`/`CHECK` constraint or lookup table (lets invalid values in silently); missing `NOT NULL` on columns that are never actually supposed to be null; ID columns typed inconsistently across a table's own foreign keys (e.g. `user_id INT` in one table referencing `id BIGINT` in another).
5. **Functions wrapped around indexed columns in `WHERE`** (`WHERE DATE(created_at) = ...`, `WHERE LOWER(email) = ...`) — this prevents the index from being used at all unless a matching expression/functional index exists.
6. **`SELECT *` where only specific columns are needed** — flag as a minor issue on its own, but call it out explicitly when it defeats an index-only scan that would otherwise be achievable.

Every issue found in Phase 0 gets logged and carried into the Phase 2 output — Phase 0 is where the *cause* of most issues is actually identified; Phase 1 is where it gets *confirmed*.

## Phase 1: Confirm with EXPLAIN ANALYZE Evidence

Goal: confirm the actual bottleneck with evidence, not just static reading — this is what separates a defensible claim ("the plan shows a Seq Scan on 480k rows because...") from a guess ("this is probably slow because...").

1. If an `EXPLAIN`/`EXPLAIN ANALYZE` output is provided, read it using `references/indexing-and-explain-guide.md` to confirm the bottleneck (sequential scan vs. index scan, planner row estimate vs. actual, expensive sort/hash steps) and connect it back to the specific Phase 0 finding it validates.
2. If no `EXPLAIN` output is available, name the exact command the user should run (`EXPLAIN ANALYZE <query>;` for Postgres, `EXPLAIN ANALYZE <query>;` or `EXPLAIN FORMAT=JSON <query>;` for MySQL 8+) and state clearly that the current recommendation is based on static review only, pending that evidence.
3. For vector/embedding columns (pgvector or similar): check whether a vector index exists at all before assuming a scalar-index fix is what's needed — an un-indexed similarity search does a full sequential scan regardless of how well the rest of the schema is indexed.

## Phase 2: Fix, and State How to Verify It

Goal: produce the fastest version of the *same* query or schema, with the specific fix that resolves what Phase 0/1 identified — and be explicit about whether the improvement is measured or projected.

1. Rewrite using CTEs or restructured `JOIN`s only where it changes the execution plan for the better (e.g. filtering before joining, avoiding a correlated subquery) — don't restructure for style alone.
2. Recommend the specific index: which columns, in which order for composites, and which index type (B-tree for equality/range, GIN for full-text/array/JSONB containment, IVFFlat or HNSW for pgvector similarity search — see reference file for when to use which).
3. For bad schema types, give the exact corrected column definition (`ALTER TABLE ... ALTER COLUMN ... TYPE ...` with any needed `USING` cast) — not just a description of what's wrong.
4. State the tradeoff of the recommended fix explicitly (write/insert overhead, storage cost, migration risk on an existing populated table) — never recommend an index or type change without acknowledging its cost.
5. **Verified Performance Outcome must be honestly labeled:**
   - If the user provides a before/after `EXPLAIN ANALYZE` (i.e., they applied the fix and re-ran it), report the actual measured change (e.g., "Seq Scan, actual time 812ms → Index Scan, actual time 4.3ms").
   - If no after-measurement exists yet, give a directional, mechanism-based estimate (e.g., "sequential scan over ~500k rows → index scan, expect roughly O(n) → O(log n) lookup behavior") and label it explicitly as **projected, not yet verified** — tell the user to re-run `EXPLAIN ANALYZE` after applying the fix to get the real number for their defense.
6. If the query's slowness is actually a schema design issue (no normalization causing duplicate-heavy joins, or over-normalization causing excessive joins for a hot read path), say so even if the user only asked about the query — the query can't be fully fixed without the schema fix in that case.

---

## Modes

| User says something like...                                                | Mode                     | What changes                                                                                          |
| ---------------------------------------------------------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------- |
| "why is this slow" + `EXPLAIN ANALYZE` output provided                      | Standard (full pipeline)  | All three phases, with a real measured "Verified Performance Outcome" if a before/after plan is given  |
| "just tell me what index to add" — in a hurry, no `EXPLAIN` available       | Quick mode                 | Run Phase 0 fully (it needs no execution), skip Phase 1's plan-reading, give the fix with an explicit "projected, unverified" label on the outcome |
| "review my schema" — no specific slow query, whole design review           | Schema-review mode         | Phase 0 in full (FK indexing, type choices, constraints, composite ordering across all tables); skip query refactoring |
| "help me defend this / what will my evaluator ask" — defense prep          | Defense-prep mode          | After the standard output, add an **Anticipated Questions** block (see below) — do not skip this when explicitly requested |
| A destructive-sounding request ("wipe this table", "reset this data")      | Safety-check-only mode     | Skip optimization entirely — output only the hard-rule warning and the safer alternative                |

---

## Quality gate

Before outputting the final response, silently verify:
- Phase 0 was actually run against the schema/query text — issues weren't skipped just because an `EXPLAIN` was available
- The refactored query returns the exact same result set as the original — nothing added, dropped, or reordered in a way that changes meaning
- The index recommendation states type, column order (for composites), and the write/storage tradeoff — not just "add an index"
- Every claim about the bottleneck is grounded in the query/schema text or the provided `EXPLAIN` output — not guessed when a plan was available but unread
- The "Verified Performance Outcome" is honestly labeled as measured (if before/after data exists) or projected/unverified (if it doesn't) — never presented as a real measured number when it isn't
- No destructive DDL appears without the warning and safer alternative stated first
- Every fix could be explained in one or two sentences if an evaluator asked "why does this work" — if it can't, the explanation needs to go deeper, not the recommendation

---

## Output format

```
### 🔍 Issue Identified
[The specific problem — missing index, composite ordering mismatch, implicit type conversion,
bad schema type, etc. — named precisely, not "this query is slow"]

### 🧠 Cause
[Why this happens, mechanistically — e.g. "the planner cannot use the existing index on user_id
because the query compares it to a string literal, forcing an implicit cast on every row before
comparison, which defeats index lookup and forces a Seq Scan"]

### 🛠️ Suggested Schema/Index Fix
[Exact corrected SQL — CREATE INDEX, ALTER TABLE ... ALTER COLUMN ... TYPE ..., or refactored
query, same result set — plus the tradeoff being accepted (write overhead, storage, migration risk)]

### 📈 Verified Performance Outcome
[Either: measured before/after EXPLAIN ANALYZE numbers if the user provided a re-run,
OR: a directional, mechanism-based projection explicitly labeled "Projected — not yet verified,
re-run EXPLAIN ANALYZE after applying the fix to confirm."]
```

If the request involves a destructive DDL operation, output the warning and safer alternative before any code block, not after.

If Defense-prep mode is active, append:

```
### 🎓 Anticipated Questions
- [Likely evaluator question about this fix, e.g. "why B-tree and not GIN here?"] — [one-line answer to defend it]
- [1-3 questions total, only the ones actually likely for this specific fix]
```
