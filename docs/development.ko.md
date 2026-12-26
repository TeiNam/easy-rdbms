# 개발

[README](../README.ko.md) · [English](development.md) · **한국어**

## 예제 검사

`python scripts/check-examples.py`는 문서의 SQL·Django 예제를 직접 읽어 실행합니다.
Docker·OpenSSL과 가상환경에 설치한 `Django>=5.2,<5.3`, `psycopg[binary]>=3,<4`가 필요합니다.
검사용 PostgreSQL 18·MySQL 9.7 컨테이너를 만들고 종료 후 삭제하며, 기존 앱 DB에는 접속하지 않습니다.
PK 교체·동시 백필·DB 별칭·파티션·제약·실행계획에 더해 PG 버전 경계, RLS 세션 재사용,
pg_stat_statements·pg_trgm, FDW TLS·읽기 전용 권한, MySQL LTS 인증·FK 기본값을 검사합니다.
`--pg-major 16 --mysql 8.4`로 기존 버전 호환성을, `--pg-major 19`로 PostgreSQL 19 호환 절을 검사합니다.
같은 스크립트가 Python 예제 문법, 매니페스트·스킬 frontmatter·버전 일치, SQLite PK와
JSONB·optimize 버전 경계와 스킬 참조 경로도 검사합니다. 스킬 파일 구조
규칙도 함께 강제합니다. 100줄 넘는 스킬 파일은 맨 위에 목차가 있어야 하고, `SKILL.md` 본문은
500줄을 넘지 않습니다. 스킬이 가진 상세 파일과 그 파일이 가리키는 파일은 모두 `SKILL.md`에서
바로 연결됩니다.

`uv`가 설치되어 있다면 저장소 루트에서 다음과 같이 의존성을 분리해 실행할 수 있습니다.

```bash
sh hooks/detect-db.test.sh
python3 scripts/check-readme-bilingual.py
uv run --no-project --with 'Django>=5.2,<5.3' --with 'psycopg[binary]>=3,<4' \
  python scripts/check-examples.py
```

PostGIS·pgvector 예제까지 실행하려면 검증용 이미지를 만들고 같은 스크립트를 사용합니다.

```bash
docker build -f scripts/Dockerfile.postgres -t easy-rdbms-examples-pg18 .
uv run --no-project --with 'Django>=5.2,<5.3' --with 'psycopg[binary]>=3,<4' \
  python scripts/check-examples.py --extensions
uv run --no-project --with 'Django>=5.2,<5.3' --with 'psycopg[binary]>=3,<4' \
  python scripts/check-examples.py --pg-major 16 --mysql 8.4
docker build -f scripts/Dockerfile.postgres --build-arg PG_MAJOR=19 -t easy-rdbms-examples-pg19 .
uv run --no-project --with 'Django>=5.2,<5.3' --with 'psycopg[binary]>=3,<4' \
  python scripts/check-examples.py --pg-major 19 --extensions
```

공간 반경 결과·GiST, 벡터 차원·exact/필터 HNSW 결과·RLS를 검사합니다. 작은 검증 데이터의
통과를 운영 지연·recall 보장으로 제시하지 않습니다. 실행 시 실제 서버·확장 버전을 출력하며
이미지 태그와 패키지 저장소는 갱신될 수 있습니다. 이미지는 재사용을 위해 보관하고 검증용
컨테이너와 데이터는 삭제합니다.

## 릴리즈 자동화

`main`에 병합하면 GitHub Actions가 메타데이터·훅·PostgreSQL 16/18/19·MySQL 8.4/9.7·PostGIS·pgvector
검사를 실행합니다. 통과 후 release-please가 릴리즈 PR을 생성하거나 갱신합니다.

1. `feat:`는 minor, `fix:`·`perf:`는 patch, `feat!:`·`BREAKING CHANGE:`는 major를 올립니다.
   문서·관리용 `docs:`·`chore:`만으로는 릴리즈하지 않습니다.
2. 릴리즈 PR에서 `version.txt`·`.release-please-manifest.json`·세 플러그인 매니페스트·
   세 언어 README의 버전·`CHANGELOG.md`를 함께 갱신합니다.
3. 릴리즈 PR의 CI까지 통과하면 병합합니다. Actions가 버전을 올린 해당 커밋에
   `easy-rdbms--vX.Y.Z` 태그와 GitHub Release를 생성합니다.

변경 이력은 Conventional Commit 형식의 커밋 또는 PR squash 메시지에 작성합니다.
버전 파일을 따로 수정하거나 매니페스트를 올리기 전에 태그부터 만들지 않습니다.
액션은 커밋 SHA로 고정하며, 재실행 시 release-please의 기존 릴리즈 기록을 이용합니다.

저장소의 Settings → Actions → General에서 GitHub Actions의 PR 생성을 허용해야 합니다.
`GITHUB_TOKEN`과 릴리즈 PR의 명시적 CI 실행을 사용하므로 별도 PAT는 필요하지 않습니다.
저장소 루트에서 재실행하려면:

```bash
gh workflow run release.yml --ref main
```

Docker나 추가 Python 패키지 없이 버전·플러그인 메타데이터만 검사할 수도 있습니다.

```bash
python3 scripts/check-examples.py --metadata-only
```
