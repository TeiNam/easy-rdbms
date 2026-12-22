---
name: db-select
description: >
  Choose a database before schema design. Decide whether an RDBMS fits; compare MySQL,
  PostgreSQL, SQLite, NoSQL, and managed, serverless, or distributed options; select a topology
  for the current scale and three-year TCO; then hand off — new design through rdbms-modeling,
  engine mechanics to the engine guideline. Use for: which
  database should I use, MySQL vs PostgreSQL, MongoDB or DynamoDB vs RDBMS, is Postgres enough,
  prototype database, SQLite in production, Aurora vs RDS or self-managed, Supabase, Neon,
  PlanetScale, CockroachDB, TiDB, sharding, read replicas, multi-tenant isolation, schema or
  database per tenant, OLTP vs OLAP, analytics separation, database cost, budget, TCO, DBA need,
  or scaling an existing database.
---

# Database Selection

Choose the engine, the topology, and the cost position **before** writing DDL. Retrofitting
a wrong choice costs far more than the ten minutes this takes.

## Contents

- When to Activate
- Gate: Facts You Need First
- Step 1 — Is an RDBMS Even Right?
  - Objections That Do Not Justify Leaving
- Step 2 — Scale Tier
- Step 3 — MySQL or PostgreSQL
- Step 4 — Deployment Form
  - Multi-Tenancy Shape
- Step 5 — Three-Year Cost
- Output Format
- Next Step
- Reference Files

## When to Activate

- Starting a new project or service that needs persistence
- A stakeholder proposes a specific database and the reasoning is not yet stated
- The current database is straining and someone suggests switching engines
- Database spend is being questioned, or a budget has to be defended
- Weighing self-managed against managed, or managed against serverless
- Deciding whether analytics needs its own store
- Reviewing an architecture doc that names a database

## Gate: Facts You Need First

Do not recommend anything until you have these. Ask for the missing ones — **one message,
all of them**. Estimates and ranges are fine. "Unknown" is also an answer, and it pushes the
recommendation toward the boring, replaceable option.

| # | Fact | Why it changes the answer |
|---|---|---|
| 1 | Expected users and peak traffic | Sets the scale tier |
| 2 | Data size now, and monthly growth | Drives partitioning, storage cost, and the 12-month tier |
| 3 | Read/write ratio | Read-heavy scales with replicas; write-heavy is the real ceiling |
| 4 | Access patterns — fixed and enumerable, or exploratory? | Fixed + no joins is the only honest case for a key-value store |
| 5 | Tolerable downtime (RTO) and acceptable data loss (RPO) | Decides HA topology, backup tier, and much of the cost |
| 6 | Consistency requirement per flow | Money, inventory, and permissions rarely tolerate eventual consistency |
| 7 | Is there a dedicated DBA or infra owner, and how many? | With none, self-managed is usually the most expensive option |
| 8 | Is cloud or product lock-in acceptable? | Eliminates or permits managed and proprietary options |
| 9 | PII, financial, or audit requirements? | Can force encryption, audit logging, retention, and residency costs |
| 10 | Budget for year 1 and for three years | A monthly figure alone hides setup, staffing, and scaling cost |
| 11 | Is traffic steady or irregular/spiky? | Steady favors fixed instances; spiky favors serverless |
| 12 | Existing data to migrate from another DB? | Migration cost can outweigh the saving from switching |
| 13 | Existing stack and team experience | An engine the team knows beats a marginally better one they don't |

If the requester cannot answer volume and traffic even to an order of magnitude, they are at
prototype scale. Treat it as Tier 0 and say so.

If the project already has a database (the session hook may have said so), do not re-litigate
the choice unless asked. Review whether the current scale tier still fits instead.

## Step 1 — Is an RDBMS Even Right?

**Default answer: yes, and specifically PostgreSQL.** Relational is the correct default
because it is the only option that does not require you to know your access patterns in
advance. Teams routinely pay a permanent modeling tax to avoid a scaling problem they never
reach.

**Full ACID transactions are the baseline requirement**, not a feature to trade for
throughput. Any flow touching money, inventory, permissions, or a state machine needs
atomicity and isolation across multiple rows and tables. MySQL/InnoDB and PostgreSQL provide
this as the default execution model; the alternatives below bolt transactions on with real limits
(DynamoDB caps them at 100 items and double cost, MongoDB treats multi-document transactions as
the exception). Designing every money flow around those limits is the cost the table understates.

(ACID and normalization are separate concerns — ACID is how a transaction stays safe,
normalization is how the schema avoids redundancy. Neither substitutes for the other. See
`rdbms-modeling` for the normalization policy.)

Leave the RDBMS only when a row below matches the workload **as stated** — not as imagined:

| Leave for | Only when all of these hold | What you give up |
|---|---|---|
| **DynamoDB** | Access patterns are fixed and enumerable up front; no ad-hoc queries; no multi-entity joins; single-digit-ms latency at very high, spiky throughput is a stated requirement | Ad-hoc querying, joins, flexible aggregation. Transactions exist (`TransactWriteItems`) but are capped at 100 items and cost double capacity. Every new access pattern is a table or GSI redesign |
| **MongoDB** | Documents genuinely vary in shape per record (not "we might add fields"); the aggregate is read and written whole; per-document atomicity covers most flows | Multi-document transactions exist but cost more and are the exception, not the model; mature relational query planning |
| **Redis** | Data is ephemeral, derived, or reconstructible — cache, session, rate limit, leaderboard, lock, lightweight queue | Durability guarantees. **Redis complements an RDBMS; it does not replace one** |
| **ClickHouse / DuckDB / warehouse** | Workload is analytical: wide scans, aggregation over millions of rows, few concurrent writers | Row-level OLTP performance, transactional writes. **Add alongside OLTP, never instead** |
| **Search engine** (OpenSearch, Meilisearch, Typesense) | Typo tolerance, relevance ranking, faceting, or per-language analysis are product requirements | It is an index, not a source of truth. Keep the RDBMS authoritative |

### Objections That Do Not Justify Leaving

| Claim | Reality |
|---|---|
| "Our schema will change a lot" | Postgres `jsonb` with a generated column + index handles variable fields. `ALTER TABLE ADD COLUMN` with a **non-volatile** default is metadata-only on PostgreSQL 11+, and MySQL `ALGORITHM=INSTANT` covers many (not all) cases — verify per change rather than assuming |
| "We need to scale to millions of users" | A single well-indexed Postgres or MySQL instance serves thousands of QPS. Reach the ceiling before designing for beyond it |
| "SQL doesn't scale" | Reads scale with replicas, writes with partitioning then sharding. Both are well-trodden |
| "We need a queue" | `SELECT ... FOR UPDATE SKIP LOCKED` is a correct queue. Move to a broker when one of these is true, not before: **measured** claim latency or lock waits exceed your job SLA at peak; the queue's write volume is a visible share of the primary's load; or you need something the database does not provide — fan-out to multiple independent consumer groups, at-least-once delivery across systems, retention/replay, or scaling consumers independently of the DB |
| "We need full-text search" | Postgres `tsvector` + GIN, or MySQL `FULLTEXT` with the `ngram` parser, covers a lot before a search cluster earns its keep |
| "We need to store events/JSON" | `jsonb` / `json` columns exist. Keep tenancy, ownership, and lifecycle fields relational |

Record the decision and the reason. If you are keeping the RDBMS, say which objection you
considered and why it did not apply.

## Step 2 — Scale Tier

Find the row your **12-month** projection lands in. Where volume and traffic disagree, take the
higher tier. The tier describes the *workload* — ops headcount does not change it, but it does
constrain the **deployment form** (Step 4): a team with no operator picks managed at every tier.

| Tier | Data | Peak QPS | Recommended | Explicitly do NOT yet |
|---|---|---|---|---|
| **0 — Prototype** | < 10 GB | < 50 | SQLite (single writer — see `sqlite-guideline`) or one Postgres container | No replicas, no pooler, no partitioning, no separate analytics DB |
| **1 — Early production** | < 100 GB | < 500 | One managed instance (RDS / Cloud SQL / Neon / Supabase). Automated backups + PITR. Pooling in the app | No read replicas, no sharding. Add a replica only when a measured read path needs it |
| **2 — Growth** | < 1 TB | < 5,000 | Managed primary. Add 1–2 read replicas **when a measured read path saturates the primary, or availability requires a standby** — the tier does not justify them by itself. External pooler (PgBouncer / ProxySQL / RDS Proxy) when `instance_count × pool_max` approaches `max_connections` minus a reserve for admin and migrations (keep ~20% headroom); that comparison is the criterion, not a feeling. Evaluate partitioning on the largest append-only tables **when query and retention evidence supports it**. Analytics moved off the primary | No application-level sharding |
| **3 — Large** | 1–10 TB | 5,000–50,000 | Aurora (or equivalent) for storage/failover decoupling. Partitioning becomes routine — still per the evidence rules. Dedicated analytical store. Cross-region replica if the RTO requires it | Sharding only after partitioning, replicas, and query work are exhausted |
| **4 — Very large** | > 10 TB | > 50,000 | Shard by tenant or entity, or adopt distributed SQL (Vitess, Citus, CockroachDB, TiDB, Aurora Limitless). Requires dedicated data engineering staffing | — |

**Rule of thumb.** Each tier costs roughly an order of magnitude more in operational
attention than the one below it. Do not buy a tier you have not reached: the wasted spend is
visible, but the wasted attention is what actually slows the team down.

Escalation order when a tier starts to strain — do these in order, measuring each. Note that
this is also **cheapest-first**:

1. Fix the queries and the indexes. Most "we need to scale the DB" is a missing index or an N+1.
2. Cache what is read repeatedly and changes rarely.
3. Add read replicas; route only replica-safe reads (see the read-after-write rules in the guideline skills).
4. Scale up the instance.
5. Partition the largest tables on time or tenant.
6. Move analytics off the OLTP store.
7. Only then shard.

## Step 3 — MySQL or PostgreSQL

If the team has real production experience with one, that usually wins. Otherwise:

**Default to PostgreSQL.** It has the broader feature surface, so it is the choice you are
less likely to regret.

| Pick PostgreSQL when | Pick MySQL when |
|---|---|
| Complex queries, CTEs, window functions, rich planning | Workload is simple, high-volume primary-key and range reads |
| `jsonb` with indexing; arrays; ranges; `PostGIS` | Team, tooling, or hosting is already MySQL-shaped |
| Row Level Security is part of the authorization model | Aurora MySQL is the standardized platform |
| Extensions matter (`pg_stat_statements`, `pg_partman`, `pgvector`, `TimescaleDB`) | Vitess-style horizontal scaling is the planned end state |
| Strict SQL standard conformance and transactional DDL | Existing replication topology and runbooks are MySQL |
| 임베딩 검색이 실제 요구이고 pgvector의 지연·recall·운영 비용이 맞음 | — |

Not a tiebreaker: raw single-row read benchmarks. At Tier 0–2 both engines are far faster
than the application around them.

This plugin's design guidance covers **MySQL, PostgreSQL, and SQLite**. If the project is committed
to a different relational engine, say that the follow-up guidance here does not apply rather than
recommending against their platform.

**버전 기본값.** 기존 DB가 없고 사용자가 버전을 지정하지 않은 신규 구성은 아래 버전으로
구성·모델링하고, 고른 버전을 출력에 적는다. 숫자는 2026-12 기준이므로 결정 시점에 다시 확인한다.
관리형은 **GA 버전만** 기본값으로 삼는다. Database Preview 환경의 버전은 60일 후 삭제되고 운영으로
옮길 수 없다.

| 배포 형태 | 기본 버전 | 확인 방법 |
|---|---|---|
| PostgreSQL 설치형·Docker | **18** (19는 호환 대상) | `https://www.postgresql.org/versions.json`. current는 19(2026-11-19)지만 첫 패치인 19.0뿐이고 관리형은 Preview에만 있어서 기본값은 18이다. 사용자가 19를 지정하면 `postgres-guideline/version-and-upgrade.md`의 19 호환 절을 따른다 |
| MySQL 설치형·Docker | 최신 LTS (**9.7**) | `mysql-guideline/release-policy.md`, Docker `mysql:lts` 태그. 이미지는 `mysql:9.7`(운영은 `9.7.4` 같은 정확한 패치)로 고정한다 — `lts`는 다음 LTS로 옮겨 가고 `latest`는 Innovation이다 |
| RDS for MySQL | **9.7.x** | `aws rds describe-db-engine-versions --engine mysql`. 9.7은 2026-11-18 GA(9.7.4). major 업그레이드는 8.4 → 9.7만 가능하므로 8.0은 8.4를 거친다 |
| Aurora MySQL | **8.4.x** | `aws rds describe-db-engine-versions --engine aurora-mysql`. 2026-12 현재 Aurora MySQL에는 9.7 호환 버전이 없다(최신 8.4.12) |
| Aurora PostgreSQL · RDS for PostgreSQL | **18** | `aws rds describe-db-engine-versions --engine aurora-postgresql`(RDS는 `--engine postgres`). 19는 2026-12 현재 두 서비스 모두 Database Preview 환경에만 있다 |
| 다른 관리형 | 그 서비스가 GA로 제공하는 최신 major | 서비스의 지원 버전 목록 |

기존 DB는 실제 버전을 유지하고 PG 16/17/19·MySQL 8.4 등 그 버전의 호환 조건을 확인한다. 업그레이드는
별도 결정이다(`postgres-guideline/version-and-upgrade.md`, `mysql-guideline/release-policy.md`).
SQLite는 실제 번들 버전별 기능을 `sqlite-guideline`에서 확인한다.

PostgreSQL 확장 선택은 `postgres-guideline/extensions.md`로 연결한다. FDW는 외부 조회,
PostGIS는 공간 검색, pgvector는 임베딩 검색에 적용하며 모두 설치·권한·운영 비용이 있다.
FDW를 CDC나 분산 원자적 커밋으로 취급하지 않는다. MySQL 8.4 Community에 PostgreSQL
확장 문법을 적용하거나 HeatWave/다른 major의 벡터 기능이 있다고 가정하지 않는다.

## Step 4 — Deployment Form

| Form | Fits | Watch out for |
|---|---|---|
| **Container / self-managed** | Local dev, CI, Tier 0 | Nobody backs it up. Never let this become production by accident |
| **Managed instance** (RDS, Cloud SQL) | Tier 1–2, the common answer | Verify backup retention, PITR, and that a restore has actually been rehearsed |
| **Aurora** | Tier 2–3 on AWS | Failover is fast but not free — the driver must handle it (see `mysql-guideline/jdbc-driver.md`). I/O-based pricing can surprise on write-heavy loads |
| **Serverless / autoscaling** (Aurora Serverless v2, Neon) | Spiky or intermittent traffic; per-branch dev databases | Cold starts; scale-to-zero pauses; cost is unpredictable under sustained load |
| **Platform DB** (Supabase, PlanetScale) | Small teams wanting auth, APIs, and branching bundled | Platform-specific idioms leak into the schema. Confirm the migration path out before committing |
| **Distributed SQL** (CockroachDB, TiDB, Citus, Aurora Limitless) | Tier 4, or a hard multi-region write requirement | Real SQL and operational differences, paid from day one. Do not adopt for Tier 2 problems |

### Multi-Tenancy Shape

If the product serves multiple tenants, the isolation shape is part of the topology decision —
retrofitting it is a full migration.

| Shape | Fits | Cost |
|---|---|---|
| **Shared tables + `tenant_id`** | The default. Hundreds-to-millions of tenants, uniform schema | Every **tenant-owned** table carries `tenant_id` and tenant-scoped uniqueness includes it (global/reference tables legitimately do not). On PostgreSQL, RLS enforces the scoping; on MySQL it is application-carried |
| **Schema per tenant** (PostgreSQL) | Tens-to-hundreds of tenants needing namespace/privilege separation or per-tenant customization — **not** resource or failure isolation; schemas share the instance | Migrations run N times; `search_path` hygiene on shared pools is easy to get wrong; cross-tenant reporting needs UNION machinery |
| **Database per tenant** | Few, large, contractually isolated tenants (compliance, residency) | Full operational cost multiplies per tenant — backups, monitoring, upgrades |

Rules that follow from the choice:

- Shared tables: `tenant_id` **leads** the indexes that serve tenant-scoped queries (global and
  administrative paths keep their own), and tenant-scoped uniqueness includes it — a per-tenant
  uniqueness rule that ignores the tenant is a bug
- Never mix shapes for the same entity; a hybrid ("big tenants get a database") is two systems
  with two operational stories — accept that explicitly or do not do it
- A missing `tenant_id` predicate is a data-leak bug, not a performance bug. PostgreSQL RLS
  scopes the query to the session's tenant even when the predicate is forgotten — **provided**
  the runtime role is **not a superuser**, does not hold `BYPASSRLS`, and does not own the table
  (owners bypass policies unless `FORCE ROW LEVEL SECURITY` is set; superusers and `BYPASSRLS`
  bypass regardless). Price that enforcement in when choosing the engine

Connection limits bite earlier than people expect — serverless application runtimes multiply
connections. Budget a pooler at Tier 2 regardless of engine.

## Step 5 — Three-Year Cost

**Read `references/cost-evaluation.md` before answering any question where budget, staffing,
or migration is in play.** It has the cost component breakdown, the TCO and outage-risk
formulas, the full option comparison, and the decision rules.

The three rules that most often change a recommendation:

1. **A free database is not free.** Operations staff time is the largest line item at small
   and medium scale. With no dedicated DBA, managed usually beats self-managed on total cost,
   not just on convenience.
2. **Compare three-year TCO, never monthly price.** Monthly pricing hides build-out,
   training, incident, scaling, and migration cost.
3. **If migration cost exceeds the three-year saving, keeping the current database is a valid
   candidate.** List it rather than assuming a move.

When real prices are unavailable, grade **low / medium / high** and say that you graded
rather than priced. Do not invent instance prices or dollar figures.

## Output Format

Present **up to three candidates** and name one default. Do not assert a single product with
no alternatives shown, and do not present three options with no recommendation.

```
Candidates:
1. <option>
2. <option>
3. <option>

Default recommendation: <option> <version> on <deployment form>

Scale tier: <tier> (<data volume>, <peak QPS>) — from <stated or estimated>
Topology:   <replicas / pooler / partitioning — or "single instance, none of these">

Why:
- <the decisive fact from the gate, e.g. no dedicated DBA>
- <the next decisive fact>
- <why each runner-up loses here, one line each>

Cost assessment (graded, not priced — or priced where known):
- Upfront:          <low | medium | high>
- Monthly running:  <low | medium | high>
- Operations staff: <low | medium | high>
- Scaling:          <low | medium | high>
- Lock-in risk:     <low | medium | high>

Re-evaluate when:
- <measurable trigger, e.g. monthly DB cost exceeds the staffing cost it replaces>
- <measurable trigger, e.g. largest table passes ~N rows>
- <measurable trigger, e.g. multi-region writes become a requirement>

Assumptions (correct these if wrong):
- <each estimate you had to supply yourself>
```

Every re-evaluation trigger must be **measurable**. "When we get bigger" is not a trigger.

Before sending, check the draft: up to three candidates and exactly one default; each candidate's
reason traces to a gate fact; every trigger is measurable; no invented prices; every estimate you
supplied yourself appears under Assumptions. Fix what fails and check again. If the fix changes the
tier, engine, or deployment form, go back to that step and redo the steps after it instead of
editing only the output.

## Next Step

**Designing new tables or relationships? Go to `rdbms-modeling` first, not to the engine guideline.**
The engine skill produces DDL, and jumping straight there skips the conceptual and logical stages —
which is where entity-vs-event growth class, keys, cardinality, and normalization get decided.
`rdbms-modeling` loads the engine guideline itself at Stage 3, once the logical model is confirmed.

| What you need next | Go to |
|---|---|
| **New tables or relationships** | **`rdbms-modeling`** — it routes to the engine guideline at Stage 3 |
| Naming or data types for an existing design | `rdbms-naming` |
| Engine mechanics on an already-designed schema (tuning, locking, config, an `ALTER`) | `mysql-guideline` / `postgres-guideline` / `sqlite-guideline` |
| Changing a schema that already holds data | `database-migrations` |
| Reviewing a schema you did not design | `rdbms-review` |
| Not an RDBMS after all | Say so plainly, name the store, and stop — this plugin does not cover it |

## Reference Files

- `references/cost-evaluation.md` — cost components, three-year TCO and outage-risk formulas,
  option comparison, per-scale defaults, decision rules, and the final selection criterion
