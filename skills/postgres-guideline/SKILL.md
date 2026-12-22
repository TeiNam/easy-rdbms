---
name: postgres-guideline
description: >
  PostgreSQL 18 schema design, SQL tuning, partitioning, psycopg3 pooling, and upgrades with
  PostgreSQL 16/17 and 19 compatibility gates. Use for CREATE TABLE, GENERATED ALWAYS AS IDENTITY,
  PostgreSQL 19 upgrade, REPACK, ON CONFLICT DO SELECT,
  int vs bigint PK, sequence exhaustion, uuidv7, virtual generated columns, skip scan, async I/O,
  EXPLAIN ANALYZE, GIN/BRIN/GiST, RLS, PARTITION BY RANGE, pg_partman, LISTEN/NOTIFY,
  Advisory Lock, UPSERT ON CONFLICT, CTE, timestamptz; PostgreSQL extensions, 확장팩,
  FDW, postgres_fdw, 외부 DB 연동, PostGIS, 공간 검색, pgvector, 벡터 검색, RAG,
  HNSW, IVFFlat, pg_stat_statements, pg_trgm, btree_gist, pg_cron, pgstattuple, and pgAudit.
---

# PostgreSQL Database Guideline

## Contents

- When to Activate
- PostgreSQL Version and Defaults
- Naming Rules
- Data Type Guide
- Foreign Keys — Differs from MySQL
- Prohibited Items
- Reference Files
- Choosing a Database
- After Writing the Schema

## When to Activate

- Writing SQL queries or migrations
- Emitting physical DDL for a model that came through `rdbms-modeling` — **new table design starts
  there, not here**; its Stage 3 loads this skill once the logical model is confirmed
- Troubleshooting slow queries
- Implementing Row Level Security
- Setting up connection pooling
- Creating partitioned tables
- Selecting, installing, upgrading, or tuning PostgreSQL extensions

## PostgreSQL Version and Defaults
- **신규 구성의 기본값은 PostgreSQL 18**이다(기존 DB가 없고 사용자가 버전을 지정하지 않은 경우).
  2026-12 현재 current major는 19(2026-11-19 출시)다. 하지만 아직 첫 패치인 19.0뿐이고 관리형은
  Preview에만 있어서 18을 기본으로 둔다. 커뮤니티 확장 패키지(PostGIS 3.7, pgvector 1.0 등)는
  19용이 나와 있다. 설치형·Docker에서 사용자가 19를 지정하면 19로 구성하되
  `version-and-upgrade.md`의 "PostgreSQL 19 호환"을 따른다. 관리형에서 19를 지정하면 Preview뿐이라
  운영에 쓸 수 없다는 사실을 알리고 GA major로 구성한다. Preview에서의 시험을 명시적으로 요청한
  경우만 Preview로 진행한다. 관리형은 그 서비스가 **GA로** 제공하는
  최신 major다. 2026-12 현재 Aurora·RDS 모두 18이고, 19는 Database Preview 환경에만 있다
  (`db-select`의 버전 기본값 표).
- 결정 시점에 `https://www.postgresql.org/versions.json`과 서비스의 버전 목록을 다시 확인한다.
  19보다 새 major가 current가 됐거나 관리형 19가 GA가 됐으면 그 사실을 출력에 적는다. 이 경우에도
  기본값은 위 규칙대로 두고, 새 major는 릴리스 노트의 비호환 목록부터 확인한다.
- 기존 DB는 실제 서버의 major/minor와 배포 형태를 먼저 확인한다. 16/17·19는 호환 대상으로 유지하며
  버전 전용 SQL(18의 `uuidv7()`·VIRTUAL, 19의 `REPACK`·`ON CONFLICT DO SELECT`)을 공용 마이그레이션에
  섞지 않는다. 관리형 서비스의 제공 버전·확장 목록을 Community와 같다고 가정하지 않는다.
- Character set: UTF-8
- Schema separation by purpose (`public` schema direct use discouraged)
- 버전별 기능과 업그레이드: `version-and-upgrade.md`. 최신 패치 번호는 고정하지 말고
  공식 릴리스 노트와 `SHOW server_version`으로 확인한다.

```sql
CREATE DATABASE myapp
  ENCODING 'UTF8'
  LC_COLLATE 'en_US.UTF-8'
  LC_CTYPE 'en_US.UTF-8'
  TEMPLATE template0;

CREATE SCHEMA app;    -- application tables
CREATE SCHEMA log;    -- log tables
CREATE SCHEMA ref;    -- reference/master tables
```

## Naming Rules

Common RDBMS naming conventions (snake_case, singular form, past-participle time columns, prefix/postfix patterns, abbreviation registry, column prefix/suffix system, case-folding, 63-char limit) follow the **`rdbms-naming` skill as single source of truth.**
Summary + PostgreSQL-specific:

- Tables/Columns: lowercase snake_case, tables singular (e.g. `member`, `member_id`). PG folds unquoted
  identifiers to lowercase — never rely on uppercase, never quote to preserve case.
- Time columns: past-participle standard `created_at` / `updated_at` / `deleted_at` (the old active-voice
  `create_date` rule is retired)
- Boolean: `is_`/`has_` prefix + native `boolean` (never 'Y'/'N' strings)
- Constraints/Indexes: **lowercase prefix** — `pk_<table>` / `fk_<child>_<parent>` / `uq_<table>_<col>` /
  `chk_<table>_<rule>` / `idx_<table>_<col>` / `fts_<table>_<col>`. (Uppercase suffix `_IDX` breaks under PG
  case-folding — do not use.)
- Sequences (PG-specific): `{table}_{column}_seq` (auto-created with IDENTITY)

## Data Type Guide

| Use Case | Recommended Type | Notes |
|----------|-----------------|-------|
| **Event/log table PK** (`*_log`, `*_history`, IoT, audit) | **`bigint`** | **No exceptions.** Rows = rate × time with no bound; PostgreSQL `integer` is **signed** (2.1B ceiling), so at 10k/s it dies in **~2.5 days** — half the MySQL `int unsigned` runway. A sequence never reuses values, so retention does not reclaim range. `ALTER COLUMN … TYPE bigint` rewrites the whole table under `ACCESS EXCLUSIVE` — see `schema-design.md` |
| Entity table PK (`member`, `product`) | `int` | Fine — 2.1B, and the real world caps the entity count. Record what bounds it |
| Bounded lookup/code table PK | `smallint` | Fixed code domain |
| Small integer | `smallint` | -32768 ~ 32767 |
| Boolean | `boolean` | Never use 'Y'/'N' strings |
| Variable string | `varchar(n)` or `text` | Use `text` if no length limit |
| Fixed string | `char(n)` | Fixed-length codes only |
| Timestamp | `timestamptz` | Timezone required |
| Date only | `date` | |
| JSON data | `jsonb` | Not `json` (indexing support) |
| Money | `numeric(p,s)` | Never use float. Scale from the currency's minor unit, precision from the domain maximum: KRW `numeric(15,0)` (no minor unit), USD `numeric(p,2)` with `p` sized to the largest amount, ratio `numeric(5,4)` (0.1234=12.34%). No blanket `(10,2)` |
| IP address | `inet` | PostgreSQL native type |
| Arrays | `type[]` | Simple lists (e.g. `text[]`) |
| IDs (external) | `uuid` — **UUIDv7**: `uuidv7()` on PG 18+, app-generated on 16/17. `gen_random_uuid()` is v4 (use only when unpredictability matters more than index locality) |

## Foreign Keys — Differs from MySQL

Physical `FOREIGN KEY` constraints **are allowed here**. MySQL의 논리 FK 기본 방침과 다르지만
MySQL도 비파티션 테이블의 물리 FK를 지원한다. 엔진·프로젝트 정책은
`rdbms-modeling/references/foreign-keys.md`를 따른다.
Allowed by default is not always create — `schema-design.md` has the six conditions, the costs that
remain, and the compensating controls for relationships left as logical FKs. PostgreSQL never
auto-creates the referencing-column index, so condition 2 is the one most often missed.

## Prohibited Items
- Stored Procedures / functions: prohibited for **business logic** — the sanctioned
  operational-utility and audit-trigger exceptions are in
  `rdbms-modeling/references/db-internal-routines.md`
- Triggers: prohibited for business logic (handle `updated_at` in the application)
- Events/Schedulers: prefer external (cron, Airflow, an operator job). `pg_cron` is acceptable for
  the sanctioned operational-utility category only (partition rotation, retention) — categories and
  limits in `rdbms-modeling/references/db-internal-routines.md`, which is authoritative
- Views: simple read-only views are fine for query reuse, security, and interface abstraction —
  **complex or nested views are discouraged** (a view is not a performance cache; PostgreSQL rewrites
  it into a base-table query). Materialized views **are** available for repeated joins and aggregation.
  See `rdbms-modeling/references/views-and-materialized-views.md`
- RULE: prohibited (unpredictable behavior)
- SERIAL type: discouraged — use `GENERATED ALWAYS AS IDENTITY` (SQL standard, prevents accidental override; SERIAL still works but is proprietary). PostgreSQL wiki: "Don't use serial."

## Reference Files
- `version-and-upgrade.md` — PostgreSQL 18 기능, 16/17·19 호환성(19 기본값 변경·업그레이드 차단 항목·`REPACK`), major 업그레이드
- `extensions.md` — 확장 선택, 설치·권한·preload·업데이트, 운영·검색 확장
- `fdw.md` — postgres_fdw 외부 DB 연동, pushdown, 원격 권한·트랜잭션 한계
- `postgis.md` — PostGIS 공간 모델, SRID·거리 단위, GiST와 반경 검색
- `pgvector.md` — 임베딩 모델·차원, exact/HNSW/IVFFlat, 필터·RLS와 recall 검증
- `schema-design.md` — PK/FK policy, RLS, checklists
- `index-and-query.md` — Index strategy, query patterns, pagination, queue
- `partitioning.md` — Partitioning strategy, pg_partman, management
- `connection-and-features.md` — psycopg 3, Advisory Lock, LISTEN/NOTIFY, server config
- Engine-neutral policy the files above defer to — open it directly when the topic comes up:
  `rdbms-modeling/references/identifier-selection.md` (UID vs PK, UUIDv7),
  `rdbms-modeling/references/index-design.md` (the evidence an index needs),
  `rdbms-modeling/references/history-entities.md` (history mechanism), and
  `rdbms-modeling/references/partitioning.md` (whether to partition at all)

## Choosing a Database

If the target DB is not decided yet — or you are weighing PostgreSQL against MySQL, or an
RDBMS against DynamoDB / MongoDB / Redis — use the `db-select` skill first. Once PostgreSQL is
confirmed the flow returns here — directly for engine mechanics on an existing schema, or through
`rdbms-modeling` Stage 3 when the work is new table design.

## After Writing the Schema

Hand the DDL to the `rdbms-review` skill before it ships. It checks this file's rules plus the
cross-engine ones (PostgreSQL defaults, `rdbms-naming` conventions, normalization level, index
justification, physical-FK policy) and reports findings by severity — the checklists here tell you
what *good* looks like, not whether a given schema got there.

Changing a schema that already holds data is a different problem: use `database-migrations`.
