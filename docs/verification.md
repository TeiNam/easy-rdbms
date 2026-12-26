# How it was verified

[README](../README.md) · **English** · [한국어](verification.ko.md)

The updated suite passed on **2026-09-25** with PostgreSQL **18.6**, MySQL **8.4.11**, PostGIS
**3.6.4**, pgvector **0.8.6**, Django **5.2.17**, and the runner's SQLite **3.53.1**. The separate
PostgreSQL **16.15** compatibility run also passed; PostGIS/pgvector were exercised on 18.
On **2026-11-06** it passed again with MySQL **9.7.4**, now the self-managed default, with the LTS
check asserting the 9.7 defaults (change buffering `all`, no `mysql_native_password`, `VECTOR`
without `DISTANCE()`). On **2026-12-23** the PostgreSQL 19 compatibility run passed on PostgreSQL
**19.0** with PostGIS **3.7.0** and pgvector **1.0.0**: it asserts the changed 19 defaults, the
upgrade-blocking `btree_gist` `inet` index finder, `ON CONFLICT DO SELECT`, and `REPACK
(CONCURRENTLY)` refusing a table without an identity index. The same day PostgreSQL **18.7** (also
on PostGIS 3.7.0 / pgvector 1.0.0), **16.16** with MySQL **8.4.13**, and MySQL **9.7.4** passed;
the vector check was corrected because pgvector 1.0 changed the `hnsw.iterative_scan` default
from `off` to `strict_order`. The commands are in [Development](development.md). The earlier observations are retained separately:

## Executed against real servers

The claims that decide a schema were run on **MySQL 8.4.11** and **PostgreSQL 16.15** containers and
local **SQLite 3.51**, not asserted from memory:

| Claim | What the server did |
|---|---|
| Changing a PK's integer type needs `ALGORITHM=COPY` | `INSTANT` → `ERROR 1846`; `INPLACE` → `ERROR 1846 … Cannot change column type INPLACE. Try ALGORITHM=COPY`; only `COPY` succeeded |
| `UNSIGNED` subtraction below zero errors, and `sql_mode` does not change that | `ERROR 1690 (22003) BIGINT UNSIGNED value is out of range`, including under `sql_mode = ''`. `NO_UNSIGNED_SUBTRACTION` returned `-1` |
| `tinyint(1)` does not constrain to 0/1 | Accepted `2` and `-5`; `tinyint unsigned` accepted `200` |
| `CONSTRAINT pk_x PRIMARY KEY` is discarded on MySQL | `information_schema.statistics` reported the index name as `PRIMARY` |
| Gap locks at `REPEATABLE READ` are not unconditional | Unique-equality `FOR UPDATE` → the gap `INSERT` **succeeded** (record lock only); the same insert behind a **range** `FOR UPDATE` → `ERROR 1205` lock wait timeout |
| A partitioned table's PK must include the partition key | `ERROR: unique constraint on partitioned table must include all partitioning columns` |
| Detaching the `DEFAULT` partition opens a write-failure window | `ERROR: no partition of relation "d" found for row` — the same insert succeeded while it was attached |
| A prepared table and validated CHECKs allow attachment without detaching the default | `ATTACH PARTITION` completed with `ShareUpdateExclusiveLock` on the parent |
| `ON CONFLICT` infers a plain unique index, but not a `DEFERRABLE` one | Plain index upserted; `DEFERRABLE` → `ERROR: ON CONFLICT does not support deferrable unique constraints … as arbiters` |
| SQLite `STRICT` performs lossless coercions | `'12'` stored as integer `12`, `42` stored as text `'42'`, `'abc'` rejected |
| `WITHOUT ROWID` has no rowid | `SELECT rowid` is a parse error there; in a rowid table `INTEGER PRIMARY KEY` returned the rowid |

The example DDL was executed too — the "with the plugin" schema from [the comparison
doc](with-and-without.md) creates cleanly on PostgreSQL 16 and every `CHECK` in the schema
actually rejects the value it is supposed to.

## Review rounds

Eleven rounds — Claude self-review plus independent Codex passes — found and fixed **292 issues**.
Findings per round: 33 → 18 → 11 → 17 → 32 → 31 → 6 → 3 → 5 → 116 → 20.

Round 10 was the largest, and not because the plugin got worse: it was the first round to run
two Codex passes with **separate mandates** (engine facts; cross-file consistency and flow) instead of
one general pass. A large share of what that round found had been introduced by the round before it.

The count did not fall monotonically, and the reason is worth stating: rounds 1–4 concentrated on
newly written content, so round 5 was the first deep read of the **ported** guideline files and
found 32 issues there. Round 6 then found 31 — several of them **bugs introduced by round 5's own
fixes** (an invalid Prisma comment, a naming rule accidentally reversed by a bulk rename, an
invented CLI flag, async code left unwrapped). Reviewing the fixes turned out to matter as much as
reviewing the original.

Round 11 added 20 corrections around PK cutovers, concurrent backfills, FK policies, partition
operations, naming, and hook discovery. `scripts/check-examples.py` runs the documented SQL and
Django code against disposable databases, alongside metadata and SQLite checks.

What that surfaced, by category:

- **Engine claims that would have misled** — dropping an InnoDB FK does not drop its
  referencing-column index; FK parent-row locks do not serialize child writes against each other;
  PostgreSQL has no `SPLIT PARTITION`; `NOTIFY` takes no bind parameters; `ADD COLUMN NOT NULL`
  without a default *fails* rather than rewrites; session advisory locks survive a pooled
  connection's return but not a crash.
- **Procedures whose ordering would break production** — the `NOT NULL` path and the column rename,
  both described in the [design guide](guide.md#views-routines-migrations).
- **Examples that could not run** — a connection class calling undefined methods, a table created
  twice, a Prisma model referenced but never defined, `CREATE INDEX CONCURRENTLY` inside an implicit
  transaction, a "batched" Django backfill in one transaction, top-level `async with`.
- **Examples violating the plugin's own rules** — `SELECT *`, PostgreSQL `varchar(255)`, reserved and
  plural table names, redundant indexes, join keys whose type did not match the parent.

Where two reviewers disagreed and the claim could not be verified offline (the `kysely-ctl`
subcommand form), the plugin **does not assert either form** — it points at `kysely --help`.

Automated gates, all passing:

```bash
sh hooks/detect-db.test.sh    # 32 cases: PostgreSQL / MySQL / MariaDB / SQLite / Aurora /
                              # managed platforms / multi-engine confirmation / cwd and Git-root fallback
python3 scripts/check-readme-bilingual.py
python scripts/check-examples.py  # Docker and test dependencies required; see development.md
claude plugin validate .      # official manifest validation
```

The example suite also parses Python snippets, validates JSON manifests, skill frontmatter,
plugin-version agreement and skill reference paths, and enforces the skill layout rules: a
table of contents on every skill file over 100 lines, a 500-line cap on each `SKILL.md` body,
and a skill's own detail files — plus everything they point to — linked directly from its
`SKILL.md`.

## Model coverage

Anthropic's revised skill-authoring guidance asks for a skill to be run on every model it will
meet. On **2026-11-03**, after the layout rework, the same review task went to Haiku, Sonnet, and
Opus with `rdbms-review`, and to Opus without it: a PostgreSQL 18 migration plus its application
code, seeded with eleven defects — an `int` identity on a 3,000-insert/s event table, an
unindexed FK column, an `ON DELETE CASCADE` into that history table, `real` money, `timestamp`
without zone, a blocking `CREATE INDEX` on a 40M-row table, an uppercase `_IDX` name, a
`NOT NULL` column with no default, an unbatched backfill, f-string SQL, and a SELECT-then-act
race. No run could reach a database or install anything.

| Run | Seeded defects found | What differed |
|---|---|---|
| Haiku + skill | 11 / 11 | Stated the engine assumption and its source; marked database-dependent findings `unverified` |
| Sonnet + skill | 11 / 11 | Most thorough, and opened the most files (18) |
| Opus + skill | 11 / 11 | Also caught the missing `GRANT`s on the new tables |
| Opus, no skill | 11 / 11 | Rated the history `CASCADE` MEDIUM and proposed `RESTRICT` — the fix the history policy rejects, since it makes the order undeletable |

On a defect set this visible, recall did not separate the runs; policy did. No instruction needed
removing for Opus, and Haiku needed none added.

A follow-up on **2026-11-06** asked the version-default question — a new project with no versions
named. With the skills, Haiku, Sonnet, and Opus all chose MySQL 9.7 LTS in Docker, 8.4.x on Aurora
and RDS, and PostgreSQL 18, and named the change-buffering difference between 8.4 and 9.7. Opus
without them placed Aurora MySQL on the 8.0-compatible line, predating Aurora's 8.4 line, but
warned that a floating `lts` tag jumps to the next LTS series; the skills now pin `mysql:9.7`.

A **2026-12-23** run added PostgreSQL 19: pick versions for Docker PostgreSQL, RDS for MySQL, Aurora
MySQL, and Aurora PostgreSQL, then plan a PostgreSQL 18 → 19 `pg_upgrade` with five planted hazards
(a `btree_gist` `inet` exclusion constraint, ICU-provider full-text and `pg_trgm` indexes,
`max_locks_per_transaction = 256` with `io_workers = 6`, a postgres_fdw write inside `READ ONLY`, and
JIT-dependent analytics). With the skills, Haiku, Sonnet, and Opus all chose PostgreSQL 18, RDS
MySQL 9.7.x, Aurora MySQL 8.4.x, and Aurora PostgreSQL 18, flagged all five planted items, and doubled the
lock setting to 512. Review round 2 then showed the fdw hazard was mis-planted: a direct write to
a foreign table inside `READ ONLY` already fails on 18, and the models had followed the guide's
earlier wording. What changes on 19 is a read whose remote view writes; the guide now says that.
Opus without the skills chose PostgreSQL 19 for Docker, carried 256 over
unchanged (half the lock capacity on 19), and left the RDS, Aurora, and JIT answers as "verify".
The guide did not yet say whether a leftover `io_workers` stops the server, so every skill run
answered that from inference; it does (`FATAL`), and the guide now says so.
