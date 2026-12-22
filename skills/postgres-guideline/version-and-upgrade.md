# PostgreSQL 18 기능과 버전 전환(16/17·19 호환)

확인 기준: 2026-09-25(18), 2026-12-23(19.0 호환). 신규 구성의 기본 대상은 **PostgreSQL 18**이다.
19는 2026-11-19에 나온 current major지만 아직 첫 패치인 19.0 하나뿐이고, 관리형 19는 Preview에만
있다. 그래서 기본값으로 올리지 않고 **호환 대상**으로 둔다. 커뮤니티 확장 패키지는 19용이 나와 있다
(PostGIS 3.7, pgvector 1.0, pg_partman, pg_cron, pgAudit — PGDG apt 기준). 사용자가 19를 지정했거나
기존 DB가 19이면 19를 기준으로 하되, 아래 "PostgreSQL 19 호환"을 먼저 확인한다.
16/17·18 운영 DB를 자동으로 업그레이드하지 않는다. 패치는 해당 major의 지원 중인 최신 버전을
검토한다.

```sql
SHOW server_version;
SHOW server_version_num;
SELECT extname, extversion FROM pg_extension ORDER BY extname;
```

## Contents

- 18 전용 기능을 적용하는 조건
  - UUID와 생성 컬럼
  - Skip scan과 I/O
- PostgreSQL 19 호환
  - 바뀐 기본값
  - 19 전환 전에 막히는 것
  - 애플리케이션 동작이 바뀌는 곳
  - 19 전용 기능
- Major 업그레이드
- 공식 근거

## 18 전용 기능을 적용하는 조건

| 기능 | PostgreSQL 18 | 16/17 호환 경로 |
|---|---|---|
| UUIDv7 | 내장 `uuidv7()` | 애플리케이션에서 v7 생성. `gen_random_uuid()`는 v4 |
| 생성 컬럼 | `VIRTUAL` 지원, 생략하면 VIRTUAL | `STORED`만 지원. 공용 DDL은 항상 명시 |
| B-tree skip scan | 선두 컬럼 조건 없이 뒤 컬럼으로 탐색하는 계획 가능 | 같은 개선을 가정하지 말고 기존 실행계획 확인 |
| 비동기 I/O | 순차 스캔·bitmap heap scan·VACUUM 등의 I/O 경로 개선 | 기존 I/O 방식에 맞게 측정 |
| 파티션 참조 테이블의 FK | `ADD ... FOREIGN KEY ... NOT VALID` 가능 | 16/17은 거부. 검증된 일괄 추가 또는 논리 통제 유지 |
| 시간 구간 제약 | `WITHOUT OVERLAPS`, temporal FK의 `PERIOD` | exclusion constraint 등 별도 모델 검토 |

### UUID와 생성 컬럼

```sql
-- PostgreSQL 18 전용. 일반 엔터티 예제로, 이벤트/로그 PK 정책과 별개다.
CREATE TABLE app.catalog_item (
  catalog_item_id uuid NOT NULL DEFAULT uuidv7(),
  quantity integer NOT NULL,
  unit_price numeric(12,2) NOT NULL,
  total_price numeric(18,2) GENERATED ALWAYS AS (quantity * unit_price) VIRTUAL,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT pk_catalog_item PRIMARY KEY (catalog_item_id),
  CONSTRAINT chk_catalog_item_quantity CHECK (quantity >= 0),
  CONSTRAINT chk_catalog_item_unit_price CHECK (unit_price >= 0)
);
```

VIRTUAL은 읽을 때 계산한다. 계산 비용을 없애는 캐시가 아니다. PostgreSQL 18의 VIRTUAL은
사용자 정의 타입·함수(확장 소유 타입·함수 포함)를 사용할 수 없다.
PostGIS 계산 컬럼 등은 immutable 조건을 확인한 **STORED** 또는 일반 컬럼을 검토한다.
16/17과 공유하는 마이그레이션에 VIRTUAL을 내보내지 않는다.

### Skip scan과 I/O

- `(tenant_id, created_at)`에서 `created_at`만 검색해도 skip scan 후보가 된다.
  선두 컬럼의 distinct 값이 적을 때 유리할 수 있으나, 높은 cardinality나 큰 반환 비율에서는
  순차 스캔이 더 싸다. 선두 컬럼을 무시해도 된다는 인덱스 설계 규칙으로 바꾸지 않는다.
- PostgreSQL 18의 `io_method` 기본값은 `worker`. `io_uring`은 지원 Linux 빌드에서만 가능하다.
  OS·파일시스템·스토리지와 동시 부하를 확인하고 변경 전후 `EXPLAIN (ANALYZE, BUFFERS)`,
  `pg_stat_io`, 처리량·p95를 비교한다. AIO가 인덱스 누락이나 느린 SQL을 해결하지는 않는다.
- `work_mem`은 연결당 단일 예산이 아니라 sort/hash 연산·병렬 worker마다 소비될 수 있다.
  `max_connections`, pool 총합, 동시 쿼리 수와 함께 메모리를 계산한다.

```sql
-- PostgreSQL 18에서 조회. 설정을 바꾸지 않는다.
SHOW io_method;
SELECT backend_type, object, context, reads, read_time, writes, write_time
FROM pg_stat_io
ORDER BY backend_type, object, context;
```

I/O 시간 측정은 `track_io_timing` 설정과 비용도 확인한다. 수치가 0이라고 빠른 I/O라고
판정하지 않는다.

## PostgreSQL 19 호환

19 서버에도 이 가이드의 18 기준을 그대로 적용한다. 다만 아래 기본값과 비호환 항목을 먼저
확인한다. 18과 공유하는 마이그레이션에는 19 전용 문법을 쓰지 않는다. 관리형 19는
2026-12 현재 RDS·Aurora 모두 Database Preview 환경에만 있다. Preview는 60일 후 삭제되고 운영
스냅샷으로 옮길 수 없으므로, 사용자가 19를 지정해도 관리형 운영 대상으로는 고르지 않는다. 그 사실을
알리고 GA major(18)로 구성하거나 설치형 19를 제안한다. 사용자가 Preview 환경에서의 시험을 명시적으로
요청하면 Preview로 진행하되 60일 삭제와 운영 이관 불가를 출력에 적는다. AWS가 밝힌 GA 주기는 RDS가 커뮤니티
`<major>.1` 출시 후 30일 안, Aurora가 8개월 안이다. 19가 관리형 기본값 후보가 되는 시점은
그 목록으로 판단한다.

### 바뀐 기본값

```sql
-- PostgreSQL 19에서 조회. 설정을 바꾸지 않는다.
SELECT name, setting FROM pg_settings
WHERE name IN ('max_locks_per_transaction', 'jit', 'log_lock_waits',
               'default_toast_compression', 'io_min_workers', 'io_max_workers')
ORDER BY name;
```

| 설정 | 18 | 19 | 확인할 것 |
|---|---|---|---|
| `max_locks_per_transaction` | 64 | 128 | 잠금 테이블 할당 방식이 바뀌어 같은 용량을 내려면 18 값의 두 배가 필요하다. 18에서 올려 둔 값을 그대로 옮기면 용량이 절반이 된다 |
| `jit` | on | off | 대형 분석 쿼리가 JIT에 기대고 있었다면 전후를 측정한 뒤 해당 역할·세션에서만 켠다 |
| `log_lock_waits` | off | on | `deadlock_timeout`을 넘긴 잠금 대기가 로그에 남는다. 로그량과 보존 비용을 확인한다 |
| `default_toast_compression` | `pglz` | `lz4` | 새로 쓰는 값부터 적용된다. 기존 TOAST 값은 다시 쓰기 전까지 그대로다 |
| I/O worker 수 | `io_workers` = 3 | `io_workers` 제거, `io_min_workers` = 2 · `io_max_workers` = 8 | 설정 파일에 `io_workers`가 남아 있으면 19 서버가 `FATAL: configuration file ... contains errors`로 기동하지 않는다. 지우고 새 두 변수로 옮긴다 |

`pg_upgrade`는 설정 파일을 옮기지 않는다. 새 클러스터의 `postgresql.conf`에 위 값을 직접 다시 정한다.
`wal_level`은 여전히 `replica`지만, 논리 복제가 필요해지면 재기동 없이 자동으로 켜진다.
실제 수준은 `effective_wal_level`로 확인한다.

### 19 전환 전에 막히는 것

**`btree_gist`의 `inet`/`cidr` GiST 인덱스.** 이 opclass는 반환해야 할 행을 빠뜨릴 수 있어서,
19의 `pg_upgrade`는 이런 인덱스가 있는 클러스터를 거부한다. 업그레이드 전 서버에서 찾아 core `inet_ops`로
다시 만든다. 19에서는 `btree_gist`가 설치돼 있어도 기본 opclass가 core `inet_ops`다.

카탈로그는 DB마다 따로 있으므로 아래 쿼리는 클러스터의 **DB마다** 접속해서 실행한다. 한 DB에서
결과가 비어도 다른 DB에 남은 인덱스가 `pg_upgrade --check`를 막는다.

```sql
-- 업그레이드 전 서버(16~18)의 각 DB에서 실행. 19 업그레이드를 막는 인덱스를 찾는다.
SELECT i.indexrelid::regclass AS index_name, o.opcname
FROM pg_index i
JOIN pg_opclass o ON o.oid = ANY (i.indclass::oid[])
WHERE o.opcname IN ('gist_inet_ops', 'gist_cidr_ops')
ORDER BY 1;
```

찾은 인덱스는 소유자에 따라 교체 방법이 다르다.

- **일반 인덱스**: `CREATE INDEX CONCURRENTLY ... USING gist (컬럼 inet_ops)`로 새로 만든 뒤 기존
  인덱스를 `DROP INDEX CONCURRENTLY`로 지운다.
- **파티션 테이블의 인덱스**: 파티션 테이블에는 `CONCURRENTLY`를 쓸 수 없다. 루트와 중간 단계
  파티션 테이블마다 `CREATE INDEX ... ON ONLY`로 빈 인덱스를 만들고, 맨 아래 파티션에서
  `CONCURRENTLY`로 만든 인덱스를 직계 부모의 인덱스에 `ALTER INDEX ... ATTACH PARTITION`으로
  붙인다. 아래 단계부터 위로 붙여 나가면 부모 인덱스가 유효해진다. 기존 인덱스는 루트에서 지운다.
- **`WITHOUT OVERLAPS`의 PK·UNIQUE**: PK·UNIQUE 제약 문법에는 opclass를 쓸 수 없어서, 18에서는
  `btree_gist`가 설치된 한 `inet` 컬럼이 다시 `gist_inet_ops`를 받는다. 제자리 교체가 안 되므로
  이런 테이블이 있는 클러스터는 `pg_upgrade` 대신 dump/restore나 논리 복제로 19에 옮긴다. 같은 DDL이
  19에서는 core `inet_ops`로 만들어진다. EXCLUDE로 바꾸면 `PERIOD` FK가 참조할 PK·UNIQUE가 사라진다.
- **exclusion constraint**: `DROP INDEX`로 지울 수 없고 제약을 다시 정의해야 한다. exclusion constraint는 `CONCURRENTLY`도 `NOT VALID`도
쓸 수 없어서, 새 제약을 추가하는 동안 테이블에 `ACCESS EXCLUSIVE` 잠금이 걸린다. 한 트랜잭션에서
새 제약(`client_ip inet_ops WITH =`처럼 해당 컬럼에만 opclass 명시)을 추가하고 기존 제약을 지운다.
작업 창을 잡고 `lock_timeout`을 걸어 실행한다. 정수·텍스트 컬럼의 `WITH =`에는 여전히 `btree_gist`가
필요하므로 확장은 지우지 않는다.

- **`standard_conforming_strings = off`로 만든 덤프.** 19 서버는 이 값을 항상 on으로 고정하므로
  이런 덤프는 로드되지 않는다. dump/restore로 옮길 때는 19의 `pg_dump`로 덤프한다.
- **이름에 CR/LF가 들어간 database·role·tablespace**, **`MULE_INTERNAL` 인코딩 DB**,
  **RADIUS 인증**(`pg_hba.conf`). 앞의 둘은 `pg_upgrade`가 거부하거나 dump/restore가 필요하다.
  RADIUS는 19에서 제거됐다.
- **MD5 인증.** 19는 MD5 인증에 성공할 때마다 경고를 낸다(`md5_password_warnings`). 경고를
  끄는 것으로 끝내지 말고 아래 "Major 업그레이드"의 SCRAM 전환을 진행한다.

### 애플리케이션 동작이 바뀌는 곳

- **전문 검색·`pg_trgm`의 문자 분류.** 문자 분류가 libc 대신 DB의 locale provider를 따른다. ICU나
  builtin provider DB를 `pg_upgrade`로 올렸다면 FTS·`pg_trgm`·`fuzzystrmatch` 함수 인덱스를
  `REINDEX`한다. 저장된 `tsvector`는 값이 어떻게 만들어졌는지에 따라 다르다. 트리거·앱이 채우는
  일반 컬럼은 **업그레이드 방식과 상관없이** 다시 계산한다. dump/restore와 논리 복제도 18의 값을
  그대로 옮기기 때문이다. `GENERATED ALWAYS AS (...) STORED` 컬럼은 dump/restore와 논리 복제에서는
  19가 다시 계산하지만, `pg_upgrade`는 기존 값을 그대로 두므로 행을 다시 쓰는 `UPDATE`로 재계산한다.
- **스테머.** provider와 상관없이 영어·프랑스어·독일어·스페인어·스웨덴어 등의 스테머가 바뀌었고,
  네덜란드어는 알고리즘 자체가 바뀌었다(이전 동작은 `dutch_porter`). 해당 언어 설정으로 만든
  `tsvector`는 libc DB에서도 다시 계산하고 그 인덱스를 재색인한다. 그러지 않으면 새 검색어와 정규화가
  달라 결과가 빠진다.
- **`json_array()`.** 서브쿼리 결과가 0행이면 `NULL` 대신 `[]`를 반환한다. `IS NULL`이나
  `COALESCE`로 빈 결과를 구분하던 코드를 확인한다.
- **`postgres_fdw`.** 로컬 트랜잭션의 `READ ONLY`·`DEFERRABLE`이 원격 세션에도 적용된다. 원격
  뷰·함수가 쓰기를 일으키는 외부 테이블을 `READ ONLY` 트랜잭션에서 조회하면 18에서는 원격 쓰기가
  커밋되지만 19에서는 실패한다. 외부 테이블에 대한 직접 쓰기는 18에서도 이미 거부된다(`fdw.md`).
- **병렬 VACUUM.** leader와 worker가 `vacuum_cost_limit` 하나를 나눠 쓰므로 이전보다 느려질 수
  있다. 유지보수 시간 창을 다시 측정한다.
- **모니터링 이름.** `pg_stat_subscription_stats.sync_error_count`가 `sync_table_error_count`로,
  wait event type `BUFFERPIN`이 `BUFFER`로, `BufferPin`이 `BufferCleanup`으로 바뀌었고
  `BufferContent`는 세 이벤트로 나뉘었다. 대시보드·알림 쿼리를 함께 고친다.

### 19 전용 기능

| 기능 | PostgreSQL 19 | 18 호환 경로 |
|---|---|---|
| 테이블 재작성 | `REPACK`이 `VACUUM FULL`·`CLUSTER`를 통합. `REPACK (CONCURRENTLY)`는 마지막 파일 교체 때만 `ACCESS EXCLUSIVE`를 잡는다 | `VACUUM FULL`(작업 내내 `ACCESS EXCLUSIVE`) 또는 `pg_repack` 확장 |
| 충돌 행 반환 | `INSERT ... ON CONFLICT DO SELECT ... RETURNING`, `FOR UPDATE`/`FOR SHARE` 가능 | `DO NOTHING` 후 별도 `SELECT`. 그 사이 행이 삭제되면 0행이 나오므로 재시도하고, 잠금이 필요하면 같은 트랜잭션에서 `SELECT ... FOR UPDATE`로 읽는다. 반환만을 위한 `DO UPDATE`는 행 버전을 만든다 |
| standby read-your-writes | `WAIT FOR LSN` | 앱에서 `pg_last_wal_replay_lsn()`을 폴링 |
| window 함수 NULL 무시 | `lead`·`lag`·`first_value`·`last_value`·`nth_value`의 `IGNORE NULLS` | 서브쿼리·집계로 재작성 |
| 계획 고정 | `pg_plan_advice`, `pg_stash_advice` | 통계·인덱스·쿼리 수정 |
| 논리 복제 시퀀스 | `ALL SEQUENCES`, `REFRESH SEQUENCES`로 시퀀스 값 동기화 | 전환 직전에 `setval`로 맞춤 |

```sql
-- PostgreSQL 19 전용. 이미 있는 키는 기존 행을 그대로 돌려준다.
INSERT INTO app.member_alias (member_alias_id, alias_name)
VALUES (1, 'new-name')
ON CONFLICT (member_alias_id) DO SELECT
RETURNING member_alias_id, alias_name;
```

`REPACK (CONCURRENTLY)`는 운영 중 bloat 제거용이지만 다음 제약이 있다.

- PK나 replica identity 인덱스가 없는 테이블, 파티션 부모, `UNLOGGED` 테이블에는 쓸 수 없다.
  파티션은 하나씩 처리한다. 트랜잭션 블록 안에서도 실행할 수 없다.
- 복제 슬롯 하나를 쓴다(`max_repack_replication_slots`, 기본 5). 테이블과 인덱스 크기를 합친 만큼
  여유 디스크가 필요하다.
- **MVCC-safe가 아니다.** 시작 전에 snapshot을 잡은 동시 트랜잭션에는 끝난 뒤 테이블이 비어
  보인다. 긴 트랜잭션·`REPEATABLE READ` 배치가 도는 시간대를 피한다.
- 실행 중 다른 세션의 DDL이 있으면 실패할 수 있다. 끝나기 직전 `ACCESS EXCLUSIVE`를 기다리는 동안
  뒤따르는 쿼리가 막히므로 `lock_timeout`을 걸고 실행한다.
- wraparound 방지 수단이 아니다. 그 목적에는 `VACUUM`을 쓴다.

## Major 업그레이드

1. 기존 major·확장 버전·OS/ICU/libc·collation·드라이버·관리형 제한을 기록한다.
   복구 가능한 백업과 복원 시간을 먼저 확인한다.
2. 새 major용 확장 바이너리를 설치하고 확장별 지원 범위와 update path를 확인한다.
   `CREATE EXTENSION`만으로 OS 라이브러리가 설치되지는 않는다. 절차는 `extensions.md`.
3. 복제 환경에서 `pg_upgrade --check`와 실제 업그레이드 또는 dump/restore를 리허설한다.
   확장·인덱스·통계·주요 쿼리·쓰기·권한·드라이버를 검증한다. 18의 통계 유지 개선이
   모든 통계 수집·실행계획 확인을 대체하지 않는다. 19로 올릴 때는 그 전에 "19 전환 전에
   막히는 것"을 처리하고, 끝난 뒤 "애플리케이션 동작이 바뀌는 곳"의 재색인을 실행한다.
4. collation 버전이 바뀌었다면 영향을 받은 인덱스를 재구축한 뒤 버전을 갱신한다.
   `REFRESH COLLATION VERSION`만으로 인덱스 순서가 고쳐지지는 않는다.
5. 전환 후 새 DB에 쓴 데이터를 이전 major로 되돌릴 경로를 따로 설계한다.
   이전 바이너리로 재기동하는 것은 다운그레이드 절차가 아니다.

**공식 Docker 이미지의 18부터 데이터 경로가 달라진다.** 기본 `PGDATA`는
`/var/lib/postgresql/<major>/docker`(18은 `.../18/docker`, 19는 `.../19/docker`)이고 볼륨은
`/var/lib/postgresql`에 둔다.
17 이하의 `/var/lib/postgresql/data` 볼륨을 그대로 새 태그에 붙이는 것을 업그레이드로
취급하지 않는다. 자체 이미지나 관리형 서비스는 해당 배포의 경로를 따로 확인한다.

MD5 비밀번호 인증은 18에서 deprecated다. 드라이버의 SCRAM 지원 확인, 비밀번호 재설정,
`pg_hba.conf` 전환을 순서대로 검증한다. `password_encryption` 변경만으로 기존 비밀번호가
SCRAM으로 변환되지는 않는다.

## 공식 근거

- [PostgreSQL 18 릴리스](https://www.postgresql.org/docs/18/release-18.html)
- [PostgreSQL 19 릴리스와 비호환 목록](https://www.postgresql.org/docs/19/release-19.html)
- [REPACK](https://www.postgresql.org/docs/19/sql-repack.html)
- [지원 major와 current](https://www.postgresql.org/versions.json)
- [Aurora PostgreSQL 19 Preview](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraPostgreSQLReleaseNotes/AuroraPostgreSQL.Updates.html) ·
  [RDS for PostgreSQL 19 Preview](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-versions.html)
- [생성 컬럼](https://www.postgresql.org/docs/18/ddl-generated-columns.html)
- [복합 인덱스와 skip scan](https://www.postgresql.org/docs/18/indexes-multicolumn.html)
- [I/O 설정](https://www.postgresql.org/docs/18/runtime-config-resource.html)
- [pg_upgrade](https://www.postgresql.org/docs/18/pgupgrade.html)
- [공식 Docker 이미지의 PGDATA](https://github.com/docker-library/docs/blob/master/postgres/README.md#pgdata)
