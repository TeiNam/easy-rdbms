# 검증

[README](../README.ko.md) · [English](verification.md) · **한국어**

2026-09-25 갱신본은 PostgreSQL **18.6**, MySQL **8.4.11**, PostGIS **3.6.4**, pgvector
**0.8.6**, Django **5.2.17**, 검증 runner의 SQLite **3.53.1**에서 통과했습니다.
PostgreSQL **16.15** 호환 검사도 별도로 통과했으며, PostGIS·pgvector는 18에서 실행했습니다.
**2026-11-06**에는 설치형 기본값이 된 MySQL **9.7.4**에서도 다시 통과했습니다. LTS 검사는 9.7의
기본값(change buffer `all`, `mysql_native_password` 없음, `DISTANCE()` 없는 `VECTOR`)을 확인합니다.
**2026-12-23**에는 PostgreSQL **19.0**(PostGIS **3.7.0**, pgvector **1.0.0**)에서 19 호환 검사가
통과했습니다. 바뀐 19 기본값, 업그레이드를 막는 `btree_gist` `inet` 인덱스 탐지 쿼리,
`ON CONFLICT DO SELECT`, identity 인덱스가 없는 테이블을 거부하는 `REPACK (CONCURRENTLY)`를
확인합니다. 같은 날 PostgreSQL **18.7**(역시 PostGIS 3.7.0·pgvector 1.0.0), **16.16** + MySQL
**8.4.13**, MySQL **9.7.4**도 통과했습니다. pgvector 1.0에서 `hnsw.iterative_scan` 기본값이 `off`에서
`strict_order`로 바뀌어 벡터 검사를 고쳤습니다.
재현 명령은 [개발](development.ko.md) 문서에 있고, 아래는 이전 서버 검증 기록입니다.

**실제 서버에서 실행했습니다.** 스키마를 좌우하는 주장은 **MySQL 8.4.11** / **PostgreSQL 16.15**
컨테이너와 로컬 **SQLite 3.51**에서 직접 돌려 확인했습니다.

| 주장 | 서버가 실제로 낸 결과 |
|---|---|
| PK 정수 타입 변경은 `ALGORITHM=COPY` 필요 | `INSTANT` → `ERROR 1846`, `INPLACE` → `ERROR 1846 … Cannot change column type INPLACE. Try ALGORITHM=COPY`, `COPY`만 성공 |
| `UNSIGNED` 뺄셈 언더플로는 에러이고 `sql_mode`와 무관 | `sql_mode = ''`에서도 `ERROR 1690 (22003)`. `NO_UNSIGNED_SUBTRACTION` 설정 시 `-1` |
| `tinyint(1)`은 0/1로 제약하지 않음 | `2`와 `-5` 통과, `tinyint unsigned`는 `200` 통과 |
| MySQL은 `CONSTRAINT pk_x PRIMARY KEY` 이름을 버림 | `information_schema.statistics`의 인덱스명이 `PRIMARY` |
| RR의 갭 락은 무조건이 아님 | 유니크 등가 `FOR UPDATE` 중 갭 `INSERT` **성공**(레코드 락만), 같은 INSERT를 **범위** `FOR UPDATE` 뒤에 하면 `ERROR 1205` |
| 파티션 테이블의 PK는 파티션 키를 포함해야 함 | `ERROR: unique constraint on partitioned table must include all partitioning columns` |
| `DEFAULT` 파티션 detach는 쓰기 실패 창을 만듦 | `ERROR: no partition of relation "d" found for row` — 붙어 있을 때는 같은 INSERT가 성공 |
| 별도 테이블과 검증된 CHECK로 DEFAULT detach 없이 attach | `ATTACH PARTITION`이 부모에 `ShareUpdateExclusiveLock`을 잡고 완료 |
| `ON CONFLICT`는 plain 유니크 인덱스를 추론하지만 `DEFERRABLE`은 못 함 | plain은 upsert 성공, `DEFERRABLE`은 `ERROR: … does not support deferrable unique constraints … as arbiters` |
| SQLite `STRICT`는 무손실 강제변환을 허용 | `'12'`는 정수 `12`로, `42`는 텍스트 `'42'`로 저장, `'abc'`는 거부 |
| `WITHOUT ROWID`에는 rowid가 없음 | 거기서 `SELECT rowid`는 파싱 오류, rowid 테이블에서는 `INTEGER PRIMARY KEY`가 rowid |

예제 DDL도 실행했습니다 — [비교 문서](with-and-without.md)의 "플러그인과 함께" 스키마가
PostgreSQL 16에서 그대로 생성되고, 안의 모든 `CHECK`가 실제로 막아야 할 값을 막습니다.

Claude 자체 리뷰 + Codex 독립 리뷰 **11라운드, 292건** 반영
(33 → 18 → 11 → 17 → 32 → 31 → 6 → 3 → 5 → 116 → 20).
5라운드에서 이식 파일이라는 사각지대가 드러났고, 6라운드는 **5라운드 수정이 만든 버그**를 잡았습니다 —
수정을 검증하는 패스가 원본을 검증하는 것만큼 중요했습니다. 10라운드가 가장 컸던 이유는
플러그인이 나빠져서가 아니라, 처음으로 Codex 패스를 **별도 임무**(엔진 사실 / 파일 간 일관성·흐름)로
나눠 돌렸기 때문입니다. 발견한 것의 상당수가 직전 라운드가 만든 것이었습니다.

11라운드에서는 PK 교체·동시 백필·FK 정책·파티션 절차·명명 규칙·훅 탐색 등 20건을 고쳤습니다.
문서 속 SQL·Django 예제를 직접 실행하는 회귀 검사를 추가해 수정된 절차를 다시 확인할 수 있습니다.

리뷰어끼리 상충하고 오프라인 검증이 불가한 건(`kysely-ctl` 커맨드 형식)은 **어느 쪽도 단정하지
않고** `kysely --help` 확인을 안내합니다.

## 모델별 검증

Anthropic의 개정 스킬 작성 지침은 스킬이 실제로 쓰일 모델마다 돌려 보라고 합니다. 구조 개편 뒤
**2026-11-03**에 같은 리뷰 과제를 `rdbms-review`와 함께 Haiku·Sonnet·Opus에, 그리고 스킬 없이
Opus에 맡겼습니다. 과제는 PostgreSQL 18 마이그레이션과 앱 코드에 결함 11개를 심은 것입니다.
초당 3,000행이 쌓이는 이벤트 테이블의 `int` identity, 인덱스 없는 FK 컬럼, 그 이력 테이블로 걸린
`ON DELETE CASCADE`, 금액 `real`, 시간대 없는 `timestamp`, 4천만 행 테이블의 차단형
`CREATE INDEX`, 대문자 `_IDX` 이름, 기본값 없는 `NOT NULL` 컬럼, 배치 없는 백필, f-string SQL,
SELECT 후 갱신 경합입니다. 어떤 실행도 DB에 접속하거나 무엇을 설치할 수 없게 했습니다.

| 실행 | 찾은 결함 | 차이 |
|---|---|---|
| Haiku + 스킬 | 11 / 11 | 엔진 가정과 그 근거를 밝히고, DB 확인이 필요한 항목을 `unverified`로 표시 |
| Sonnet + 스킬 | 11 / 11 | 가장 꼼꼼했고 파일도 가장 많이(18개) 열었음 |
| Opus + 스킬 | 11 / 11 | 새 테이블의 `GRANT` 누락까지 지적 |
| Opus, 스킬 없음 | 11 / 11 | 이력 `CASCADE`를 MEDIUM으로 보고 `RESTRICT`를 제안 — 주문을 지울 수 없게 만들어 이력 정책이 거부하는 처방 |

이 정도로 드러난 결함에서는 탐지율이 아니라 정책이 실행을 갈랐습니다. Opus에서 지워야 할 지시도,
Haiku에 더해야 할 지시도 없었습니다.

**2026-11-06**에는 버전을 정하지 않은 신규 프로젝트의 기본 버전을 묻는 후속 과제도 돌렸습니다. 스킬을
읽은 Haiku·Sonnet·Opus는 모두 Docker MySQL 9.7 LTS, Aurora·RDS 8.4.x, PostgreSQL 18을 고르고
8.4와 9.7의 change buffer 차이를 짚었습니다. 스킬 없는 Opus는 Aurora MySQL을 8.0 호환 라인으로
답했지만(Aurora 8.4 라인이 나오기 전 지식), 유동 태그 `lts`가 다음 LTS로 넘어갈 수 있다는 점을
짚었습니다. 그래서 스킬에 `mysql:9.7` 고정을 넣었습니다.

**2026-12-23**에는 PostgreSQL 19를 넣은 과제를 돌렸습니다. Docker PostgreSQL·RDS for MySQL·Aurora
MySQL·Aurora PostgreSQL의 버전을 고르고, 위험 다섯 개를 심은 18 → 19 `pg_upgrade` 계획을 세우는
과제입니다. 심은 위험은 `btree_gist` `inet` exclusion constraint, ICU provider의 전문 검색·`pg_trgm`
인덱스, `max_locks_per_transaction = 256`과 `io_workers = 6`, `READ ONLY` 안의 postgres_fdw 쓰기,
JIT에 기대는 분석 쿼리입니다. 스킬을 읽은 Haiku·Sonnet·Opus는 모두 PostgreSQL 18, RDS MySQL 9.7.x,
Aurora MySQL 8.4.x, Aurora PostgreSQL 18을 골랐고 심은 항목 다섯 개를 모두 짚었으며 잠금 설정을 512로
올렸습니다. 다만 교차 리뷰 2라운드에서 fdw 위험을 잘못 심었다는 것이 드러났습니다. `READ ONLY` 안에서
외부 테이블에 직접 쓰는 것은 18에서도 이미 실패하고, 모델들은 당시 가이드의 잘못된 서술을 따랐습니다.
19에서 바뀌는 것은 원격 뷰가 쓰기를 일으키는 조회이며, 가이드를 그렇게 고쳤습니다. 스킬 없는 Opus는
Docker에 PostgreSQL 19를 골랐고, 256을 그대로 옮겨 19에서 잠금 용량이
절반이 되는 답을 냈으며, RDS·Aurora·JIT는 "확인 필요"로 남겼습니다. 남은 `io_workers`가 서버 기동을
막는지는 가이드에 아직 없어서 세 모델 모두 추론으로 답했습니다. 실제로 `FATAL`로 막히므로 가이드에
적었습니다.
