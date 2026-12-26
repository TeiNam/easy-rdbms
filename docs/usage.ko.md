# 설치와 사용

[README](../README.ko.md) · [English](usage.md) · **한국어**

## 설치

```bash
# Claude Code
/plugin marketplace add TeiNam/easy-rdbms
/plugin install easy-rdbms@easy-rdbms

# Codex
codex plugin marketplace add TeiNam/easy-rdbms
codex plugin add easy-rdbms@easy-rdbms

# Kiro CLI V3: 카탈로그 이름이나 로컬 경로만 받으므로 clone 후 설치
git clone https://github.com/TeiNam/easy-rdbms.git
kiro-cli powers install ./easy-rdbms
```

Kiro IDE에서는 Powers 패널 → **Add Custom Power** → **Import power from GitHub**에
`https://github.com/TeiNam/easy-rdbms`를 넣습니다. 저장소 루트의 `plugin.json`([Agent Plugins](https://agent-plugins.org/)
형식)과 같은 `skills/`가 그대로 Power가 됩니다. 대화에 DB 작업이 나오면(`plugin.json`의 키워드) 켜지고
9개 스킬을 불러옵니다. Kiro는 세션 훅·Claude Code 명령·서브에이전트를 쓰지 않으며, 엔진은 스킬이
저장소 파일로 직접 확인합니다.

Codex는 플러그인 훅을 자동으로 신뢰하지 않습니다. 설치 후 `/hooks`에서 Easy RDBMS의
`SessionStart` 훅을 검토하고 승인해야 자동 엔진 감지가 켜집니다.

## 업데이트

Claude Code에서는 `/easy-rdbms:update`, Codex에서는 `$easy-rdbms:update`를 호출합니다. Kiro에서는
easy-rdbms 업데이트를 요청하거나 IDE에서 Power의 **Check for updates**를 누릅니다.
현재 실행 환경에서 출처와 설치된 플러그인을 차례로 갱신하고 버전을 확인합니다.
여러 환경을 갱신하려면 호출할 때 이를 명시합니다.

업데이트 스킬이 없는 이전 버전은 아래 CLI 명령으로 한 번 갱신합니다.

```bash
# Claude Code
claude plugin marketplace update easy-rdbms && \
  claude plugin update easy-rdbms@easy-rdbms && \
  claude plugin list --json

# Codex: 목록 갱신 후 설치된 플러그인도 갱신
codex plugin marketplace upgrade easy-rdbms && \
  codex plugin add easy-rdbms@easy-rdbms && \
  codex plugin list --marketplace easy-rdbms --json

# Kiro CLI V3: clone을 갱신한 뒤 같은 경로로 다시 설치
git -C easy-rdbms pull --ff-only && kiro-cli powers install ./easy-rdbms
```

Codex는 새 대화에서 적용됩니다. Claude Code는 `/reload-plugins`를 실행하거나 새 세션을 시작합니다.
로컬 경로·고정 ref는 기존 출처를 유지합니다. Claude Code의 `/plugin` → Marketplaces →
easy-rdbms → Enable auto-update로 자동 갱신을 켤 수도 있습니다. 외부 마켓플레이스는 기본적으로
꺼져 있으며, 플러그인이 사용자 설정을 임의로 변경하지 않습니다.

## 구성

DB 작업용 8개와 플러그인 업데이트용 1개, 총 9개 스킬을 세 환경에서 공유합니다.

| 스킬 | 용도 |
|---|---|
| `db-select` | 어떤 DB를, 어떤 구성으로, 3년 비용은 얼마인지 |
| `rdbms-modeling` | 개념 → 논리 → 물리 3단계 + 단계별 확인 게이트 (참조파일 10개) |
| `rdbms-review` | 기존 SQL·스키마·마이그레이션 리뷰 |
| `rdbms-naming` | 테이블·컬럼·인덱스·제약 네이밍, 데이터 타입 |
| `mysql-guideline` | MySQL 8.4 / 9.7 LTS, Aurora MySQL |
| `postgres-guideline` | PostgreSQL 18, 기존 16/17·19 호환, 관리형/Aurora, FDW·PostGIS·pgvector |
| `sqlite-guideline` | SQLite 3.37+ — 임베디드·로컬·프로토타입 |
| `database-migrations` | 무중단 스키마 변경, 롤백 전략 |
| `update` | 플러그인 갱신과 설치 버전 확인 |

스킬은 관련 작업이 언급되면 자동 발동합니다. 명시적으로 호출할 때는 Claude Code에서
`/easy-rdbms:db-select`, `/easy-rdbms:schema-design`, `/easy-rdbms:schema-review`를, Codex에서 `$easy-rdbms:db-select`,
`$easy-rdbms:rdbms-modeling`, `$easy-rdbms:rdbms-review`를 사용합니다. Codex의 `/skills`에서
설치된 스킬을 찾아볼 수도 있습니다. Kiro에서는 키워드로 Power가 켜지고, 요청에 스킬 이름(예:
`rdbms-modeling`)을 넣으면 그 스킬을 씁니다.
플러그인 업데이트는 Claude Code의 `/easy-rdbms:update`, Codex의 `$easy-rdbms:update`로 호출합니다.

Claude Code 전용 서브에이전트 `rdbms-modeler`·`rdbms-reviewer`는 스킬을 가리키는 얇은 래퍼입니다.
Codex 플러그인은 이름 붙은 서브에이전트를 등록할 수 없어서, 같은 절차를 스킬 본문에 넣었습니다.

세션 시작 시 훅이 `docker-compose.yml`, `.env`, `alembic.ini`, `prisma/schema.prisma`,
`package.json`, `requirements.txt`, `Cargo.toml`, `go.mod` 등의 파일을 읽고
감지한 엔진을 한 번 보고합니다.
**MariaDB와 SQLite를 MySQL/PostgreSQL과 구분**하고, 엔진이 둘 이상 감지되면 dialect를 추측하지
말고 **어느 쪽을 대상으로 하는지 묻게** 합니다. 아무것도 없으면 조용히 종료합니다. Kiro Power에는
훅이 없어서 Kiro에서는 스킬이 저장소 파일로 엔진을 확인합니다.
명시된 프로젝트 경로가 없으면 현재 디렉토리부터 Git 루트까지 확인합니다.
Git 밖에서는 현재 디렉토리만 검사합니다. PostGIS·pgvector 이미지와 Java 빌드 파일도 감지하고,
MySQL·MariaDB가 함께 있으면 둘 다 표시합니다. 사용자가 지정한 대상은 다시 묻지 않습니다.
현재 `sh hooks/detect-db.test.sh`의 32개 케이스가 통과합니다.
