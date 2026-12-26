<div align="center">

# Easy RDBMS

**테이블이 다 차기 전에, AI 에이전트가 DB 설계를 제대로 하게 한다**

[![CI](https://img.shields.io/github/actions/workflow/status/TeiNam/easy-rdbms/release.yml?branch=main&label=CI)](https://github.com/TeiNam/easy-rdbms/actions/workflows/release.yml)
[![Release](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FTeiNam%2Feasy-rdbms%2Fmain%2Fplugin.json&query=%24.version&prefix=v&label=release&color=blue)](https://github.com/TeiNam/easy-rdbms/releases)
[![License](https://img.shields.io/github/license/TeiNam/easy-rdbms)](LICENSE)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Codex%20%7C%20Kiro-D97757)](#quick-start)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4%20%7C%209.7%20LTS-4479A1?logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3.37%2B-003B57?logo=sqlite&logoColor=white)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/teinam)

[Quick Start](#quick-start) · [동작 방식](#동작-방식) · [같은 앱을 두 번 설계하기](docs/with-and-without.md) · [설계 가이드](docs/guide.ko.md) · [변경 이력](CHANGELOG.md)

[English](README.md) · **한국어** · [日本語](README.ja.md)

<img src="docs/assets/demo.gif" alt="Claude Code 에서 /easy-rdbms:schema-design 으로 작은 병원의 예약 서비스를 요청하면, 에이전트가 개념 모델 초안을 보여 준 뒤 다음 단계로 가지 않고 멈춰서 다섯 가지를 묻는 과정" width="800">

</div>

AI 에이전트는 애플리케이션 코드를 잘 쓴다. 하지만 기본값으로 만든 스키마는 첫날에는 맞고 1년 뒤에는 비싸진다.
Easy RDBMS 는 Claude Code, Codex, Kiro 로 개발하는 사람을 위한 플러그인이다. 고치는 데 비용이 들지 않는 시점에
에이전트가 DB 를 고르고, 데이터를 단계별로 모델링하고, SQL 을 리뷰하게 한다.

| 에이전트의 기본값 | 나중에 생기는 일 | Easy RDBMS 를 쓰면 |
|---|---|---|
| `messages.id SERIAL` | 초당 1만 건을 넣으면 PostgreSQL `int` 는 약 2.5일 만에 바닥나고, 행을 지워도 범위는 돌아오지 않는다 | 끝없이 늘어나는 테이블에는 `bigint` |
| messages 로 이어지는 `ON DELETE CASCADE` | 계정 하나를 지우면 가장 큰 테이블을 한 트랜잭션으로 훑는다 | 나눠서 지우는 명시적인 삭제 경로 |
| `cost FLOAT` | 반올림 오차가 쌓여 청구서와 원장이 어긋난다 | 통화에 맞게 크기를 정한 `numeric` |

## 무엇이 좋은가

- **규모에 맞는 DB 를 고른다.** 트래픽, 예산, 팀 등 13가지를 묻고, 최대 3개 후보 중 기본 추천 하나를 3년 비용 평가와 함께 제시한다.
- **모르는 사이에 테이블이 생기지 않는다.** 요구사항은 개념, 논리, 물리 모델을 차례로 거치고, 에이전트는 DDL 을 쓰기 전에 두 번 멈춰 확인을 받는다.
- **바로 고칠 수 있는 리뷰를 받는다.** 스키마, 쿼리, 마이그레이션의 문제를 심각도순으로 정리하고 위치, 영향, 정확한 수정안을 붙인다.
- **서비스를 멈추지 않고 스키마를 바꾼다.** 운영 중인 테이블에 맞는 순서로 단계를 나누고, Prisma, Drizzle, Kysely, Django, golang-migrate 절차를 제공한다.
- **이름 짓는 방식이 하나로 통일된다.** MySQL, PostgreSQL, SQLite 어디서나 테이블, 컬럼, 인덱스, 제약에 같은 규칙을 쓴다.
- **실제로 돌려 본 조언이다.** CI 가 문서의 예제를 PostgreSQL 16, 18, 19, MySQL 8.4, 9.7, SQLite 에서 실행한다. [검증 기록](docs/verification.ko.md)

## Quick Start

[Claude Code](https://code.claude.com/docs) 가 필요하다. 세션 안에서 실행한다.

```text
/plugin marketplace add TeiNam/easy-rdbms
/plugin install easy-rdbms@easy-rdbms
/reload-plugins
```

그다음 만들고 싶은 것을 설명한다.

```text
/easy-rdbms:schema-design 작은 병원의 예약 서비스
```

에이전트가 어떤 단계를 거칠지 밝히고, 찾아낸 개념을 보여 주며 빠지거나 이름이 틀린 것이 있는지 묻는다. DDL 은 아직 나오지 않는다.

<details>
<summary><b>Codex</b></summary>

```bash
codex plugin marketplace add TeiNam/easy-rdbms
codex plugin add easy-rdbms@easy-rdbms
```

새 세션을 열고 `/hooks` 에서 Easy RDBMS 의 `SessionStart` 훅을 신뢰하면 엔진 자동 감지가 켜진다.
그다음 `$easy-rdbms:rdbms-modeling` 에 요청을 붙여 호출한다.

</details>

<details>
<summary><b>Kiro</b></summary>

Kiro IDE 에서는 Powers 패널에서 **Add Custom Power** → **Import power from GitHub** 를 고르고
`https://github.com/TeiNam/easy-rdbms` 를 넣는다. Kiro CLI V3 에서는 클론한 뒤 설치한다.

```bash
git clone https://github.com/TeiNam/easy-rdbms.git
kiro-cli powers install ./easy-rdbms
```

대화에 DB 작업이 나오면 Power 가 켜진다. Kiro 는 슬래시 명령, 서브에이전트, 세션 훅을 실행하지 않는다.

</details>

업데이트, 로컬 설치, 이전 버전은 [설치와 사용](docs/usage.ko.md)에 있다.

## 동작 방식

<img src="docs/assets/workflow.ko.svg" alt="사용자가 만들 것을 설명하면 플러그인이 DB 선택을 돕는다. 개념 모델 초안을 보여 주면 사용자가 용어를 승인하거나 수정을 요청한다. 이어서 논리 모델 초안을 보여 주면 사용자가 ERD 를 승인하거나 수정을 요청한다. 그다음 물리 모델을 DDL 과 마이그레이션 SQL 로 쓰고, 리뷰에서 나온 지적은 돌아가 고친다. 리뷰를 통과하면 사용자가 배포한다." width="800">

단계마다 따로 요청하므로 어디서든 시작할 수 있다. 이미 쓰는 DB 가 있으면 고르기를 건너뛰고, 리뷰만 맡겨도 된다.
리뷰는 저절로 시작되지 않으며, 플러그인이 대신 배포하는 일도 없다.

## 무엇을 요청하나

스킬은 관련 작업이 나오면 알아서 켜진다. 직접 부르려면 이렇게 쓴다.

| 하고 싶은 일 | Claude Code | Codex |
|---|---|---|
| DB 고르기 | `/easy-rdbms:db-select` | `$easy-rdbms:db-select` |
| 테이블 설계 | `/easy-rdbms:schema-design` | `$easy-rdbms:rdbms-modeling` |
| 스키마, 쿼리, 마이그레이션 리뷰 | `/easy-rdbms:schema-review` | `$easy-rdbms:rdbms-review` |
| 데이터가 들어 있는 스키마 변경 | `/easy-rdbms:database-migrations` | `$easy-rdbms:database-migrations` |
| 플러그인 업데이트 | `/easy-rdbms:update` | `$easy-rdbms:update` |

스킬은 모두 9개다. 나머지 4개는 네이밍과 MySQL, PostgreSQL, SQLite 규칙을 다루며 Aurora, PostGIS, pgvector 도 포함한다.
2026년 12월 기준으로 새 프로젝트의 기본값은 PostgreSQL 18 과 MySQL 9.7 LTS(Aurora 는 8.4)다. 기존 DB 는 버전을 그대로 둔다.

**시작하기 전에:** 확인 단계만큼 대화가 길어지고, 운영 중인 DB 를 튜닝해 주지는 않는다.
PostgreSQL, MySQL, SQLite 가 아닌 관계형 DB 는 다루지 않는다.

## 문서

- [같은 앱을 두 번 설계하기](docs/with-and-without.md): 채팅 앱 스키마를 플러그인 없이, 그리고 함께 설계한 비교(영어)
- [설계 가이드](docs/guide.ko.md): 모든 규칙과 그 이유
- [설치와 사용](docs/usage.ko.md): 세 도구의 설치, 업데이트, 엔진 감지
- [검증](docs/verification.ko.md): 서버 실행 결과, 리뷰 기록, 모델별 시험

## 기여

이슈와 PR 을 환영한다. 검사 방법과 릴리스 절차는 [개발](docs/development.ko.md), 저장소 규칙은 [AGENTS.md](AGENTS.md)(영어)에 있다.

현재 배포 버전은 **0.9.0** · [변경 이력](CHANGELOG.md)(한국어·영어) <!-- x-release-please-version -->

## 라이선스

[MIT](LICENSE)
