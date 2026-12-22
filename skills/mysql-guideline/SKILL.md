---
name: mysql-guideline
description: >
  MySQL 8.4/9.7 LTS and Aurora MySQL schema design, DDL, indexes, query tuning, partitioning,
  transactions, connections, security, migrations, and JDBC. Use for CREATE or ALTER TABLE,
  utf8mb4, InnoDB, data types, INET_ATON, UUID_TO_BIN, DATETIME or TIMESTAMP, JSON, UPSERT, PK choice, int vs bigint,
  AUTO_INCREMENT exhaustion, UNSIGNED, normalization, composite or covering indexes, FULLTEXT,
  EXPLAIN and slow logs, subqueries or DEPENDENT SUBQUERY, eq_range_index_dive_limit, semi-joins, Index Merge or OR,
  OFFSET, deferred join or keyset pagination, COUNT(*), stored procedures, SKIP LOCKED queues,
  deadlocks, replica lag and read-after-write, Aurora failover, AWS Advanced JDBC Wrapper,
  Connector/J, pool sizing, GRANT, my.cnf, RANGE partitioning, MariaDB differences, and IoT or
  log tables; caching_sha2_password, mysql_native_password, INSTANT DDL, and GTID waits.
---

# MySQL Database Guideline

## Contents

- When to Activate
- MySQL Version and Defaults
- Naming Rules
- Data Type Guide
  - Integer Ranges — pick from the real value range
  - `UNSIGNED` — use it whenever negatives are impossible
  - Type Selection
- Prohibited Items
- Reference Files
- Choosing a Database
- After Writing the Schema

## When to Activate

- Writing MySQL queries or migrations
- Emitting physical DDL for a model that came through `rdbms-modeling` — **new table design starts
  there, not here**; its Stage 3 loads this skill once the logical model is confirmed
- Troubleshooting slow queries
- Creating partitioned tables
- Setting up connection management

## MySQL Version and Defaults
- **신규 구성의 기본 버전은 배포 형태로 정한다**(기존 DB가 없고 사용자가 버전을 지정하지 않은 경우):
  설치형·Docker와 RDS for MySQL은 최신 LTS(2026-12 기준 **9.7**, 이미지는 `mysql:9.7`로 고정. RDS는 2026-11-18 GA),
  Aurora MySQL은 **8.4.x**(9.7 호환 버전이 아직 없음).
  확인 방법은 `db-select`의 버전 기본값 표를 따른다. 기존 DB는 실제 버전 기준이다.
- 이 가이드의 문서 예제는 **8.4와 9.7 LTS 양쪽**에서 실행해 검증했다. 두 버전이 다른 곳 — change
  buffer 기본값, `mysql_native_password` 제거, `VECTOR` 타입 — 은 `operations.md`의 LTS 점검 표에 있다.
  8.0·MariaDB에 8.4+ SQL/기본값을 그대로 적용하지 않고, Aurora·RDS는 엔진 호환 버전과 파라미터 그룹
  기본값을 따로 확인한다.
- Character set: utf8mb4, collation `utf8mb4_0900_ai_ci` (team standard; `utf8mb4_general_ci` is legacy)
- Engine: InnoDB
- 인증·FK 참조 키 제한·InnoDB 기본값·제거된 옵션은 `operations.md`의 LTS 점검을 따른다.
  `SELECT VERSION()`과 배포 형태를 확인한 뒤 해당 LTS의 최신 패치를 검토한다.

## Naming Rules

Common RDBMS naming conventions (snake_case, singular form, time-column standard, prefix/postfix
rules, abbreviation dictionary, column prefix/suffix system, case-folding, 63-char limit) follow the
**`rdbms-naming` skill as the single source of truth.** Summary:

- Tables/Columns: lowercase snake_case, tables in singular form (e.g. `member`, `member_chat_setting`, `member_id`)
- Time columns: past-participle standard `created_at` / `updated_at` / `deleted_at` (the old active-voice
  `create_date` rule is retired)
- Boolean: `is_`/`has_` prefix + `tinyint unsigned` and a named 0/1 CHECK (see the type table)
- Constraints/Indexes: **lowercase prefix** (uppercase suffix `_IDX` breaks PostgreSQL case-folding)
  - `pk_<table>` · `fk_<child>_<parent>` · `uq_<table>_<col>` · `chk_<table>_<rule>` · `idx_<table>_<col>` · `fts_<table>_<col>`
  - Examples: `idx_book_like_member_id`, `uq_member_email`, `fts_book_name`

## Data Type Guide

### Integer Ranges — pick from the real value range

Smaller types mean less storage, smaller indexes (so more of the index stays in the buffer pool),
and less network traffic. `TINYINT` vs `INT` is 1B vs 4B — at 100 million rows, 100 MB vs 400 MB.

| Type | Size | Signed range | Unsigned range |
|------|------|--------------|----------------|
| `tinyint` | 1B | −128 ~ 127 | 0 ~ 255 |
| `smallint` | 2B | −32,768 ~ 32,767 | 0 ~ 65,535 |
| `mediumint` | 3B | −8,388,608 ~ 8,388,607 | 0 ~ 16,777,215 |
| `int` | 4B | ≈ −2.1B ~ 2.1B | 0 ~ ≈ 4.2B |
| `bigint` | 8B | ≈ −9.2×10¹⁸ ~ 9.2×10¹⁸ | 0 ~ ≈ 1.8×10¹⁹ |

For an **ordinary column**, widening later is usually manageable and narrowing risks data loss — so
size to the observed value range and monitor growth rather than padding "just in case".

**The PK is not an ordinary column. Get it right at `CREATE TABLE` time.**

> `ALTER TABLE … MODIFY member_id bigint unsigned` on the primary key requires **`ALGORITHM=COPY`** —
> MySQL has no in-place path for changing an integer's type. That means a full table rebuild, and
> because InnoDB appends the PK to **every secondary index**, all of them are rebuilt too. Add the
> disk for a second copy, the replication lag while it runs, and the fact that every referencing
> column (logical FK children included — this policy makes them plain columns) has to change in
> lockstep across separate migrations.
>
> On a table small enough to rebuild in a maintenance window this is annoying. On a table with a
> billion rows it is a `pt-online-schema-change` / `gh-ost` project with a cutover plan — which is
> exactly the table where `int` runs out.

So decide from **what makes the row count grow**, not from today's row count:

| Growth class | Bounded by | PK |
|---|---|---|
| **Entity** — one row per real thing | The real world: people, products, branches. `member` cannot exceed the human population; `int unsigned` reaches **4.2 billion** | `int unsigned` is genuinely enough |
| **Event / log** — one row per occurrence | Nothing. Row count = **insert rate × elapsed time**, and time does not stop | **`bigint unsigned`, no exceptions** |

Event tables are where `int` actually breaks, and the arithmetic is unforgiving:

| Insert rate | `int unsigned` (4.2B) lasts | `bigint unsigned` lasts |
|---|---|---|
| 100/s | ~1.3 years | effectively forever |
| 1,000/s | ~49 days | effectively forever |
| 10,000/s (IoT telemetry) | **~5 days** | effectively forever |

**Retention and partition pruning do not help.** `AUTO_INCREMENT` never reuses a value, so deleting
or dropping old partitions frees storage but **not ID space** — a 30-day-retention log table burns
through the range at the full insert rate as if nothing were ever deleted. Hitting the ceiling means
`Duplicate entry '4294967295' for key 'PRIMARY'` on every insert, on the busiest table you own,
with the hardest possible migration ahead of you.

So: IoT telemetry, audit trails, chat/message history, access and event logs, metering records,
outbox tables — `bigint unsigned` from the start. If a table is called `*_log`, `*_history`,
`*_event`, or contains a reading from a device, that decision is already made.

For entity tables, `int unsigned` is a reasonable choice — but write down **what bounds it**, and
re-check if the entity turns out to be machine-generated rather than human (per-device rows, ad
impressions, generated variants: those are event tables wearing an entity name).

Money is the exception to "pick the smallest type": it is **always fixed-point `decimal`**, sized per
currency and use (see the Money row below). Do not store amounts as an integer minor unit on MySQL —
`decimal(15,0)` already handles a currency with no minor unit, and the integer trick loses the type's
self-documenting scale. (SQLite is the one place this plugin uses integer cents, because SQLite has no
exact decimal type.)

### `UNSIGNED` — use it whenever negatives are impossible

`UNSIGNED` is not merely a constraint. It **doubles the positive range for the same bytes**, so on
the columns most likely to run out it is free runway:

| Column | Signed ceiling | Unsigned ceiling |
|---|---|---|
| `int` PK | ≈ 2.1 billion | ≈ 4.2 billion |
| `bigint` PK | ≈ 9.2×10¹⁸ | ≈ 1.8×10¹⁹ |

Apply it to any integer column whose domain excludes negatives — surrogate PKs, counts, quantities,
ages, byte sizes. Skipping it throws away half the range for nothing.

Two things to keep straight:

- **Subtraction below zero fails; it does not wrap.** `UNSIGNED` arithmetic that would go negative
  raises `ERROR 1690 (22003): BIGINT UNSIGNED value is out of range` — C-style wraparound is not what
  MySQL does. That error fires **regardless of `sql_mode`**, because it happens while evaluating the
  expression, not while storing a value. So `UPDATE t SET c = c - 1` on a zero `int unsigned` fails
  even with `sql_mode = ''`. Compute differences as `CAST(a AS SIGNED) - CAST(b AS SIGNED)`, or set
  `NO_UNSIGNED_SUBTRACTION` to make unsigned subtraction yield a signed result.
  > Do not confuse it with the *assignment* case, which is what strict mode governs: `SET c = -1`
  > raises `ERROR 1264` under strict and **clamps to 0 with a warning** without it. Different error,
  > different rule.
- **Never mix signed and unsigned across a join key.** That is a type mismatch — keep both sides
  identical, `UNSIGNED` included.
- **Portability**: PostgreSQL has no `UNSIGNED`; there the equivalent is `CHECK (col >= 0)`. Add the
  `CHECK` on MySQL as well **only when porting the schema is a stated requirement** — not for a
  portability need nobody has.

`DECIMAL`/`FLOAT`/`DOUBLE UNSIGNED` is deprecated (8.0.17) — this rule is for integer types.

### Type Selection

| Use Case | Recommended Type | Notes |
|----------|-----------------|-------|
| **Event/log table PK** (`*_log`, `*_history`, IoT, audit) | **`bigint unsigned`** | **No exceptions.** Rows = rate × time, with no upper bound. `int` at 10k/s dies in ~5 days, and retention does not reclaim `AUTO_INCREMENT` values |
| Entity table PK (`member`, `product`) | `int unsigned` | Fine — 4.2B, and the real world caps the entity count. Record what bounds it |
| Bounded lookup/code table PK | `tinyint unsigned` / `smallint unsigned` | Fixed code domain. `UNSIGNED` on both — a code key is never negative |
| Flag / small enumerated value | `tinyint unsigned` | 0~255 |
| Boolean | `tinyint unsigned` + `CHECK (col IN (0,1))` | `BOOLEAN`/`BOOL` is an alias for `tinyint(1)`, and **`(1)` is display width, not a constraint** — plain `tinyint(1)` accepts `2` and, if signed, `-5`. So make it `UNSIGNED` and add a named `CHECK` (8.0.16+ enforces it). Name with `is_`/`has_`. (Legacy `char(1)` 'Y'/'N' only where already entrenched) |
| Variable string | `varchar(n)` | `n` = **character count** (MySQL 4.1+), sized to real max length. Row-wide 65,535B cap limits max `n` (utf8mb4 ≈ 16,383 chars single-column) |
| Long text | `text` | 4 tiers: `tinytext`(255B)/`text`(64KB)/`mediumtext`(16MB)/`longtext`(4GB). Prefix index only |
| Fixed string | `char(n)` | Truly fixed-width codes only (e.g. `char(2)` country code) |
| Date+Time | `datetime` (5B packed binary, 5.6.4+) | With `DEFAULT CURRENT_TIMESTAMP`. Use for values past 2038 (Y2038). +1~3B for fractional seconds |
| Auto-UTC timestamp | `timestamp` (4B) | Session-tz→UTC auto-conversion, but **≤ 2038-01-19** — never for future/expiry dates |
| JSON data | `json` | MySQL 8.0+ native (binary format). Index via generated column or multi-valued index (8.0.17+) |
| IPv4 | `int unsigned` via `INET_ATON` | 4B. IPv4-only |
| IPv4/IPv6 | `varbinary(16)` via `INET6_ATON` | Dual-stack safe (INET_ATON returns NULL for IPv6) |
| UUID (external, not PK) | `binary(16)` via `UUID_TO_BIN(v)` | **swap_flag=1 is for UUIDv1 only** (MySQL `UUID()` is v1). Prefer app-generated **UUIDv7** and store it with **no swap** — v7 is already time-ordered, and swapping destroys that. Never `char(36)` |
| Money | `decimal(p,s)` | Never float. **Per-currency:** KRW `(15,0)` (no minor unit), multinational `(19,4)`, rate `(19,6)`, ratio `(5,4)`. No blanket `(10,2)` |

## Prohibited Items
- Stored Procedures / Triggers / Events: **default off** — the three-category policy in
  `rdbms-modeling/references/db-internal-routines.md` is authoritative (business logic prohibited;
  infrequent operational utilities and audit triggers are the named exceptions). MySQL-specific
  reason to avoid procedures even where a routine is sanctioned: the stored-program cache is
  **per-session**, not a global shared cache like Oracle's, so connection-pool churn re-pays the
  parse/compile cost every time
- Triggers: prohibited for business logic
- Events: prohibited for business processing — the operational-utility exception (partition
  rotation etc. when no external scheduler exists) follows `rdbms-modeling/references/db-internal-routines.md`
- Views: simple read-only views are fine for query reuse, security, and interface abstraction —
  **complex or nested views are discouraged** (a view is not a performance cache; aggregates, window
  functions, `DISTINCT`, `UNION`, `LIMIT` block `MERGE` and force internal materialization). MySQL has
  no native materialized view — use a summary table. See
  `rdbms-modeling/references/views-and-materialized-views.md`

## Reference Files
- `schema-design.md` — PK/FK policy, checklists
- `index-and-query.md` — Index strategy (composite ESR order, range-column optimization), when an
  index helps vs hurts (skew, NULL ratio, `OR`/Index Merge), the two ways `IN` loses the index
  (semi-join breakdown, `eq_range_index_dive_limit`), query patterns
- `partitioning.md` — Partitioning strategy, management
- `connection-and-features.md` — Connection management, transactions
- `dev-practices.md` — Development principles and anti-patterns: normalization + denormalization criteria,
  minimal types, `UNSIGNED` range benefit and the signed/unsigned mixing traps, VARCHAR char-semantics, INET_ATON/INET6_ATON/UUID_TO_BIN, DATETIME vs TIMESTAMP (Y2038),
  session-local SP cache, index anti-patterns, COUNT(*) MVCC reason, random PK (UUID v7), composite PK,
  FK project policy and logical-FK controls (full criteria in
  `rdbms-modeling/references/foreign-keys.md`), JSON (multi-valued index)
- `jdbc-driver.md` — Java driver selection: AWS Advanced JDBC Wrapper vs Connector/J
  9.x; MariaDB Connector/J Aurora EOL, Aurora JDBC Driver EOL; failover tuning
- `release-policy.md` — Innovation vs LTS tracks: 8.4.x / 9.7.x are LTS, 9.0–9.6 and the year.month releases
  after 9.7 (26.x) are Innovation; production = LTS; `mysql:latest` is Innovation, `mysql:lts` is not
- `operations.md` — the 8.4/9.7 LTS checklist, MySQL vs MariaDB SQL divergence, the `OFFSET` trap with keyset pagination and
  the deferred-join fallback, FULLTEXT query, deadlock
  checklist + `SKIP LOCKED` queue claims, Node.js pool sizing and the `wait_timeout` rule, diagnostics,
  replica lag / read-after-write routing, GRANT least privilege + TLS, `my.cnf` baseline, ops anti-patterns
- Engine-neutral policy the files above defer to — open it directly when the topic comes up:
  `rdbms-modeling/references/denormalization.md` (the measured-problem bar),
  `rdbms-modeling/references/history-entities.md` (history mechanism), and
  `rdbms-modeling/references/partitioning.md` (whether to partition at all)

## Choosing a Database

If the target DB is not decided yet — or you are weighing MySQL against PostgreSQL, or an
RDBMS against DynamoDB / MongoDB / Redis — use the `db-select` skill first. Once MySQL is
confirmed the flow returns here — directly for engine mechanics on an existing schema, or through
`rdbms-modeling` Stage 3 when the work is new table design.

## After Writing the Schema

Hand the DDL to the `rdbms-review` skill before it ships. It checks this file's rules plus the
cross-engine ones (MySQL defaults, `rdbms-naming` conventions, normalization level, index
justification, physical-FK policy) and reports findings by severity — the checklists here tell you
what *good* looks like, not whether a given schema got there.

Changing a schema that already holds data is a different problem: use `database-migrations`.
