# Design guide

[README](../README.md) · **English** · [한국어](guide.ko.md)

## Overview

**A database plugin for vibe coders.** Ship at the speed you are used to, and get the schema a
database engineer would have designed — at the beginning, while it still costs nothing.

AI agents write good application code. Where they quietly fall short is the database, because a
schema is the one part of a codebase you cannot refactor in an afternoon. A function is a rewrite.
A primary key on a billion-row table is a multi-week migration project with production deploys in
the middle. Agents default to what *looks* right — `SERIAL` keys, `users` as a table name, `FLOAT`
for money, `CASCADE` everywhere — and every one of those is correct on day one and expensive at
month twelve.

This plugin front-loads exactly those decisions. **[The same app, designed twice →](with-and-without.md)**
walks one realistic schema through both paths, side by side:

| Without the plugin | What happens | With the plugin |
|---|---|---|
| `messages.id SERIAL` | An event table grows as rate × time. PostgreSQL `int` is signed (a 2.1B ceiling), so at 10k inserts/s the range is gone in **~2.5 days** — and deleting old rows does not give it back | `bigint`, because rows have no cap |
| `CREATE TABLE users` | `user` is reserved in PostgreSQL. Quote it forever, or rename it later and touch every query | `member`, decided once |
| `ON DELETE CASCADE` to messages | One account deletion walks your largest table in a single transaction | Deletion is an explicit, batched path |
| `cost FLOAT` | Rounding error accumulates until the invoice and the ledger disagree | `numeric`, sized per currency |

None of those fail a test. None get caught in review. They surface when the table is already full.

**18 years of production DBRE practice, packaged as a plugin.** Not textbook normal forms — the
things you only learn by running databases:

- The foreign key you add today that quietly makes the table it sits on impossible to partition next
  year.
- One popular parent row that slows down writes to a completely unrelated table.
- A partition-creation job that stops without raising an error, so nobody notices for months.
- An index that costs more on every write than it ever gives back on reads.

Works in **Claude Code**, **Codex**, and **Kiro** (as a power) from one shared `skills/` directory. The plugin picks
the database for your scale and budget, keeps naming consistent, takes requirements through
conceptual → logical → physical modeling instead of straight to DDL, and reviews schemas, queries,
and migrations before they ship. A new build with no version given targets PostgreSQL **18**
(self-managed, Docker, Aurora, and RDS), MySQL **9.7 LTS** when self-managed, in Docker, or on RDS,
and MySQL **8.4** on Aurora (as of 2026-12; the skills look them up again at design time).
PostgreSQL 19 became current on 2026-11-19 but stays a compatibility target while only 19.0 exists
and the managed services offer it only in preview. Existing databases keep their version, with compatibility gates for
PostgreSQL 16/17 and 19, MySQL 8.4, and managed variants; SQLite
covers embedded and prototype workloads. Upgrading an existing database is a separate decision.

Tested on Claude **Haiku**, **Sonnet**, and **Opus** with the same review task — see
[Model coverage](verification.md#model-coverage).

The recurring theme: **structural cost is never paid without evidence.** Denormalization needs a
measurement, partitioning needs the queries and retention code, and an index needs the plan.

## What's covered, in detail

### `db-select` — choosing the engine

A gate of **13 facts** it will ask for before recommending anything: 12-month volume and peak
traffic, read/write ratio, access patterns, RTO/RPO, per-flow consistency, whether a DBA exists,
lock-in tolerance, PII and audit requirements, one-year and three-year budget, traffic shape,
migration source, and existing team experience. "Unknown" is a valid answer and pushes the
recommendation toward the replaceable option.

Then five steps:

1. **Is an RDBMS even right** — default yes, specifically PostgreSQL. Leave-criteria for
   DynamoDB, MongoDB, Redis, ClickHouse/DuckDB, and search engines, each with what you give up.
   Plus six **objections that do not justify leaving** ("our schema will change a lot", "SQL
   doesn't scale", "we need a queue"…) answered individually. Full ACID is treated as a baseline
   requirement, not a feature to trade.
2. **Scale tier 0–4** — data volume × peak QPS, with an explicit *do NOT yet* column per tier, and
   a cheapest-first escalation order (fix the queries → cache → replicas → scale up → partition →
   move analytics off → only then shard).
3. **MySQL or PostgreSQL** — a per-column comparison, with the note that single-row read
   benchmarks are not a tiebreaker at tiers 0–2.
4. **Deployment form** — container, managed instance, Aurora, serverless, platform DB, distributed
   SQL, each with what to watch for.
5. **Three-year TCO** — `references/cost-evaluation.md` has the cost components, the TCO and
   outage-risk formulas, per-scale defaults, and decision rules. When real prices are unavailable
   `db-select` grades low/medium/high **and says it graded rather than priced**.

Also: **multi-tenancy shape** — shared tables + `tenant_id`, schema per tenant, database per
tenant — with the consequences of each, including that schema-per-tenant is namespace and
privilege isolation, not resource or failure isolation.

Output is up to three candidates with one named default, a graded cost assessment, and
re-evaluation triggers that must be **measurable** ("when we get bigger" is rejected).

### `rdbms-modeling` — three stages, ten reference files

A rigor gate first: payments, inventory, permissions, contracts, ledgers, and audit get all three
stages in full; a personal tool may compress the first two — but must say so.

**Stage 1 — conceptual.** Business concepts, relationships, and the terms *users* use. No columns,
no types, no keys, no DB product. Flags specialization candidates by reading the IS-A sentence
aloud, and separates what a thing **is** from what it is **doing** (neither states nor roles are
kinds). Stops at a confirmation gate — terminology corrections are cheapest here.

**Stage 2 — logical.** Entities, attributes, PK/FK, cardinality, NOT NULL and UNIQUE, using
generic types only. Runs normalization, the generalization check, and the history question. Stops
at a confirmation gate.

**Stage 3 — physical.** Only now is the engine confirmed — because the logical model is what makes
that choice answerable. Then naming, engine types, the identifier decision, constraints, indexes,
views, partitioning, and ordered migration SQL, closing with sample data that exercises the
constraints.

The reference files, loaded on demand:

| File | What it settles |
|---|---|
| `normalization.md` | 1NF→3NF rules, the BCNF check procedure, the denormalization bar |
| `generalization.md` | IS-A and substitutability, seven questions, three outcomes, identifier inheritance, physical mapping |
| `identifier-selection.md` | UID vs PK, per-engine storage model, UUIDv4/v7, the `UUID_TO_BIN` swap-flag trap, PG 18 `uuidv7()` |
| `foreign-keys.md` | The engine split, the six PostgreSQL gates, the reference-target rule, inherited schemas |
| `partitioning.md` | Code-based recommendation policy, recommend/exclude conditions, MySQL RANGE-only scope, safety-partition operating rules |
| `history-entities.md` | Audit vs business vs valid-time, eight methods, the standard history entity, transaction flows, the trigger-audit exception |
| `denormalization.md` | The measured-problem bar, eight methods, nine cheaper alternatives, synchronization mechanisms, seven apply-conditions |
| `db-internal-routines.md` | Procedures/triggers/events in three categories: sanctioned utilities, the narrow audit exception, prohibited business logic |
| `views-and-materialized-views.md` | View vs materialized view vs summary table, indexing base tables vs the MView, `REFRESH CONCURRENTLY` prerequisites |
| `index-design.md` | Evidence required, write-heavy tables per engine, covering indexes and Heap Fetches, pattern matching, FTS, search-engine migration signals |

### Normalization, generalization, denormalization

**3NF is required.** BCNF is *checked on every entity* — test each table for a determinant that is
not a superkey — and the entity is decomposed when that determinant can produce a real anomaly.
Staying at 3NF is allowed when decomposition cannot preserve functional dependencies or explodes the
join count, but the reason must be named. `"BCNF: no violations"` is a valid and expected result.

**Generalization is decided by IS-A, not attribute overlap.** Seven questions — genuine IS-A,
subtype-specific attributes, exclusivity, totality, type mutability, type-vs-state, query shape —
land on one of three outcomes:

| Situation | Build |
|---|---|
| Same attributes, relationships, rules; only the label differs | Type column with a `CHECK` |
| Mutable responsibilities, or several held at once | Role table with validity dates |
| Genuine IS-A with subtype-specific attributes or constraints | Supertype + subtypes |

The highest-value check is **type vs state**. `pending` / `paid` / `cancelled` are states of an
order, not subtypes — modeling them as subtypes turns every transition into a cross-table move.
Guarded from the other side too: a supertype whose meaningful columns all ended up nullable has
traded database constraints for application checks, and an entity/attribute/value table gave up on
the schema entirely.

**Denormalization requires a measurement**, the nine cheaper alternatives ruled out first, a named
source of truth, a synchronization mechanism, a consistency-check query, and a rebuild path — seven
conditions, all of them. One distinction that trips people up: a **snapshot of a business fact is
not denormalization**. The price on an order line at purchase time is the transaction's own data,
not a cached copy — if the source changes and this value should *not* follow, it needs no
synchronization.

ACID and normalization are treated as separate concerns: one keeps transactions safe, the other
keeps the schema from drifting. Neither substitutes for the other.

### Foreign keys — an engine-split policy, not one rule

| | MySQL / InnoDB | PostgreSQL | SQLite |
|---|---|---|---|
| Physical `FOREIGN KEY` | Logical by default; respect project policy on non-partitioned tables | Allowed — through six gates | Allowed |
| Integrity owner | Application for logical FKs; database for physical FKs | The database, once valid | The database, if the pragma is on |
| Referencing-column index | Verify it; create manually for logical FKs | Create it (never auto-created) | Create it (never auto-created) |

**Why the MySQL default differs.** InnoDB cannot put a foreign key on a partitioned table in either
direction, and online schema-change tools have FK limitations. Those are reasons to evaluate
logical FKs, not to remove every existing constraint. Respect project policy and measure write/lock
costs before changing the integrity mechanism.

**The trap that is easy to miss:** InnoDB auto-creates the referencing-column index only *when the
FK is created*. Under a no-FK policy nothing creates it for you, so the referencing-column index is
deliberate and manual. (On an inherited schema, dropping an FK *leaves* its auto-named index behind
— verify with `SHOW INDEX` and rename it before a cleanup job removes it.)

**The six PostgreSQL gates:** parent is PK/UNIQUE · referencing column indexed · no redundant index
· `CASCADE` only for genuine lifecycle dependency · `NOT DEFERRABLE` · a validation path within the
lock budget. Populated non-partitioned referencing tables can use `NOT VALID` then `VALIDATE`;
PostgreSQL 16/17 partitioned referencing tables cannot; PostgreSQL 18 supports it. Full version and rollout rules are in
`skills/rdbms-modeling/references/foreign-keys.md`.

Every **logical** FK carries four compensating controls: the reference in a `COMMENT`, the index, a
named **integrity owner**, and a **scheduled orphan-detection query**. And on SQLite, `PRAGMA
foreign_keys = ON` per connection — otherwise every `REFERENCES` clause in the schema is decoration.

### History — purpose before structure

"History" conflates three questions, and a design answering one answers neither of the others:

| Kind | Answers | Structure |
|---|---|---|
| Audit | Who changed what, when | Audit columns, or a history table |
| Business | Which state changed, and **why** | State-transition history with actor + reason |
| Valid-time | What was in effect at a point in time | `valid_from` / `valid_to` period model |

`updated_at` answers none of them. Eight methods are ranked by cost — audit columns, current +
history table, state-transition, valid-period, bi-temporal, trigger audit, event sourcing, CDC —
and you start at the top. CDC carries no business reason for a change, so it is never the only
mechanism.

Two rules hold regardless of method: the current row and its history are written in **one
transaction**, and **no FK links an entity to its history** — because every referential action is
wrong there. `CASCADE` deletes the evidence, `RESTRICT` makes the parent undeletable, `SET NULL`
orphans the history row.

### Indexes and partitioning — evidence, or nothing

An index recommendation **never ships alone**. It carries the query that justifies it, why the
columns are in that order, the write cost, the plan before and after, and the rollback. With no plan
or metrics available the answer is `needs measurement` — not an estimated improvement percentage.

Engine differences get real weight:

- **InnoDB** appends the PK to every secondary index, so a wide PK inflates all of them. An
  *invisible* index de-risks the read side but **still costs writes**.
- **PostgreSQL** loses HOT updates when a churning column is indexed — often costlier than the index
  itself. An `INCLUDE` column enables an index-only scan but does not guarantee one; **Heap Fetches**
  has to be checked.
- Composite order is conditional, not a mnemonic: equality first, then sort-before-range when the
  query needs the index's ordering, or range-first when the range is highly selective.
- `filesort` in a MySQL plan means an extra sort pass — **not necessarily a disk sort**.

**Partitioning is recommended, never applied by default.** The analysis reads the queries and the
retention/deletion code; no time-range query and no retention policy means no partitioning, only a
candidate needing volume figures. Confidence is reported, and it is **low** whenever the figures were
assumed rather than found.

MySQL generates only `RANGE`/`RANGE COLUMNS` — stated explicitly as a **scope decision, not a
technical limit**, since MySQL prunes LIST, HASH, and KEY too. PostgreSQL may use RANGE, LIST, or
HASH. Both get a trailing safety partition with operating rules: alert when rows land in it,
pre-create 2–3 periods, move rows out before dropping it.

### Views, routines, migrations

**A view is not a cache.** PostgreSQL rewrites it into a base-table query; MySQL merges it or
materializes it into a temporary table. Either way the work still happens — the view only moved
where the SQL lives. Acceleration means a PostgreSQL materialized view or a MySQL summary table (8.4
has no native materialized view); either option inherits the denormalization requirements. Nested
views get special attention: each layer looks reasonable while the composed query does something
nobody intended.

**Procedures, triggers, and events split by what the routine *does*:**

| Category | Verdict |
|---|---|
| Infrequent operational utilities — partition rotation, retention purge, statistics refresh, consistency checks | **Allowed** — scheduled, idempotent, version controlled, monitored |
| Audit trigger | **Narrow exception** — the only way to capture writes that bypass the application; audit table only |
| Business logic — maintaining a denormalized value, setting `updated_at`, enforcing a transition | **Prohibited** |

**Migrations** cover the safety checklist, PostgreSQL and MySQL mechanics, and workflows for Prisma,
Drizzle, Kysely, Django, and golang-migrate. The procedures are ordered correctly, which matters more
than it sounds: the `NOT NULL` path deploys writers *before* adding the check (a `NOT VALID` check
still enforces on new writes), and the column rename deploys dual writes *before* backfilling.

### Naming and identifiers

`rdbms-naming` is the single source: lowercase `snake_case`, singular tables, past-participle time
columns (`created_at` / `updated_at` / `deleted_at`), `is_`/`has_` boolean prefixes, and
**lowercase-prefix** constraints and indexes — `pk_` `fk_` `uq_` `chk_` `idx_` `fts_`. The uppercase
`_IDX` suffix is retired because it breaks under PostgreSQL case-folding, and `ftx_` was retired in
favour of `fts_` since FTX is not standard terminology.

Reserved words are renamed rather than quoted: `user` → `member`, `order` → `purchase_order`. A
63-byte identifier ceiling with an ordered shortening procedure. Case-folding differences between
engines are covered up front, because a name that "works" on one engine silently changes on another.

**Identifiers separate the logical UID from the physical PK.** A PK is `NOT NULL`, `UNIQUE`, and
immutable; business identifiers that can change or be exposed go in a `UNIQUE` constraint. Never a
raw timestamp alone, never `char(36)` for a UUID, and **a UUID is not a credential**.

| Situation | MySQL / InnoDB | PostgreSQL |
|---|---|---|
| Bounded entity table | `int unsigned AUTO_INCREMENT` | `int GENERATED ALWAYS AS IDENTITY` |
| Event/log table | `bigint unsigned AUTO_INCREMENT` | `bigint GENERATED ALWAYS AS IDENTITY` |
| Write-heavy | Sequential integer first | `IDENTITY` or UUIDv7 — not v4 |
| Generated on multiple nodes | UUIDv7 as `binary(16)` | native `uuid` with UUIDv7 |
| Exposed externally | Internal integer PK + public UID | UUID PK, or integer PK + public UID |

Two traps: `UUID_TO_BIN(v, 1)`'s swap flag is **UUIDv1-only** — applying it to a v7 destroys the
ordering you chose v7 for; and `uuidv7()` is built in only from **PostgreSQL 18**, while
`gen_random_uuid()` returns v4.

### Engine specifics

| | Covered |
|---|---|
| **MySQL** | 8.4 and 9.7 LTS tracks and release policy, InnoDB + utf8mb4 defaults, per-currency `decimal` precision, `DATETIME` vs `TIMESTAMP` (Y2038), `INET6_ATON`, composite index order, range-column pair optimization, `RANGE COLUMNS` partitioning with `REORGANIZE`, `REPEATABLE READ` and gap locks, deadlock checklist, `SKIP LOCKED` queues, keyset pagination, `FULLTEXT` with the `ngram` parser, replica lag and read-after-write routing, GRANT least privilege and TLS, `my.cnf` baseline, pool sizing against `wait_timeout`, JDBC driver selection for Aurora |
| **PostgreSQL** | 18 baseline: native UUIDv7, VIRTUAL/STORED gates, skip scan and async I/O; 16/17 compatibility; schema separation, identity, timestamptz/jsonb, GIN/GiST/BRIN, RLS and pool scope, partitioned FK validation, pg_partman; FDW/PostGIS/pgvector and extension operations below |
| **SQLite** | 3.37+ `STRICT` tables, the PRAGMA baseline (`foreign_keys` is OFF by default), conventions where no native type exists (integer cents for money), `INTEGER PRIMARY KEY` as rowid and why `AUTOINCREMENT` is usually unnecessary, single-writer design with `BEGIN IMMEDIATE`, why network filesystems are out, FTS5, `VACUUM INTO` backups, and the growth path back to `db-select` |

MySQL guidance covers both LTS lines: authentication (9.7 removes `mysql_native_password`), InnoDB
defaults that differ between 8.4 and 9.7 (change buffering), standard FK targets, bounded GTID waits
and removed commands. SQLite keeps 3.37 as the compatibility floor, with JSONB gated
at 3.45 and modern `PRAGMA optimize` guidance at 3.46.

### PostgreSQL extensions

The existing `postgres-guideline` routes directly to these guides; no extra skill is required.
Choose extensions by workload and verify the provider's supported versions before installation.

| Need | Guide |
|---|---|
| Inventory, installation, permissions, preload, upgrades; pg_stat_statements, pg_trgm, btree_gist, pg_cron, pg_partman, pgstattuple, pgAudit | [Extension operations](../skills/postgres-guideline/extensions.md) |
| External PostgreSQL access with postgres_fdw: TLS, mappings, pushdown, remote RLS and transaction limits | [FDW](../skills/postgres-guideline/fdw.md) |
| Spatial types, SRID, meters vs degrees, GiST, ST_DWithin and KNN | [PostGIS](../skills/postgres-guideline/postgis.md) |
| Embedding models/dimensions, exact/HNSW/IVFFlat, filtered ANN, RLS and recall | [pgvector](../skills/postgres-guideline/pgvector.md) |
| PostgreSQL 18 features, 16/17 and 19 compatibility (19 default changes, upgrade blockers, `REPACK`), major upgrades and Docker data paths | [Version and upgrade](../skills/postgres-guideline/version-and-upgrade.md) |

Example requests: “Connect a read-only external PostgreSQL with FDW”, “Find locations within 1 km
using PostGIS”, or “Check pgvector recall with tenant filters”. There is no install-everything
bundle; pgvector stores/searches embeddings and does not run the embedding model.

## Design decisions

**One skill directory, three harnesses.** `skills/` is shared. Frontmatter is `name` + `description`
only — the intersection of what Claude Code, Codex, and Kiro's Agent Skills accept. Kiro reads the
root `plugin.json` and the same skills, and ignores commands, agents, and hooks. Claude Code gets `.md` commands;
Codex invokes the same procedures through namespaced skills. Codex plugins cannot register named
subagents, so modeling and review procedures live in the skill bodies and Claude Code gets thin
agent wrappers pointing at them.

**Progressive loading.** Modeling and cost detail stays in eleven files under `references/`.
The eight database skill descriptions route to the relevant engine and extension guides, which are loaded
when needed.

**Scale-aware, not scale-maximal.** `db-select` tells you *not* to add read replicas, partitioning,
or sharding you have not earned. Each tier costs roughly an order of magnitude more operational
attention than the one below it — the wasted spend is visible, but the wasted attention is what
slows a team down.

**Cost is part of the choice.** A free database still needs someone to operate it, and that person's
salary is usually the largest line item at small scale. Comparisons run over three years, never per
month.

**MySQL, PostgreSQL, and SQLite only.** Other relational engines are out of scope, and the plugin
says so rather than pretending to advise on them.
