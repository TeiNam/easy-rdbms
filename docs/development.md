# Development

[README](../README.md) · **English** · [한국어](development.ko.md)

```bash
sh hooks/detect-db.test.sh          # hook detection tests (32 cases)
python3 scripts/check-readme-bilingual.py
python scripts/check-examples.py   # documented SQL + Django regressions in disposable databases
claude plugin validate .            # manifest validation
claude plugin details easy-rdbms    # component inventory and projected token cost
```

See [AGENTS.md](../AGENTS.md) for repo conventions.

The example check requires Docker, OpenSSL, and test dependencies in a virtual environment:
`python -m pip install 'Django>=5.2,<5.3' 'psycopg[binary]>=3,<4'`.
It starts isolated PostgreSQL 18 and MySQL 9.7 containers and removes them afterwards; it does not
connect to an existing application database. It exercises post-cutover inserts, locked-row backfills,
concurrent edits, DB alias selection, partition writes, constraints, pagination plans, PostgreSQL
version gates, RLS session reuse, pg_stat_statements/pg_trgm, FDW TLS and read-only grants, and MySQL
LTS authentication/FK defaults. Use `--pg-major 16 --mysql 8.4` for the compatibility run and
`--pg-major 19` for the PostgreSQL 19 notes (changed defaults, upgrade blockers, `REPACK`).

With `uv` installed, run the same checks in an isolated dependency environment from the repo root:

```bash
uv run --no-project --with 'Django>=5.2,<5.3' --with 'psycopg[binary]>=3,<4' \
  python scripts/check-examples.py
```

For PostGIS and pgvector, build the disposable-test image and run the same harness:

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

The extension run checks spatial radius results/GiST, vector dimensions, exact versus filtered
HNSW results, and RLS. Small fixtures prove behavior, not production latency or recall.
Runs print actual server/extension versions; tags and package repositories can move. The image
is kept for reuse, while test containers/data are removed. No existing application DB is changed.

## Release automation

Merging to `main` runs the same metadata, hook, PostgreSQL 16/18/19, MySQL 8.4/9.7, PostGIS, and pgvector
checks in GitHub Actions. After they pass, release-please creates or updates a release PR:

1. `feat:` raises the minor version; `fix:` or `perf:` raises the patch version.
   `feat!:` or `BREAKING CHANGE:` raises the major version. Docs/chore commits alone do not release.
2. The release PR updates `version.txt`, `.release-please-manifest.json`, the three plugin manifests,
   the version line in each README, and `CHANGELOG.md` together.
3. CI also runs on the release PR. Merge it after checks pass; Actions then publishes the matching
   `easy-rdbms--vX.Y.Z` tag and GitHub Release from that versioned commit.

Write release notes in the conventional commit/PR squash message. Do not create a release tag
before bumping the manifests or edit the version files independently. The action is pinned to a
commit and reuses release-please's release tracking when a run is retried.

Repository setup: allow GitHub Actions to create pull requests under Settings → Actions → General.
The workflow uses `GITHUB_TOKEN` and explicitly dispatches release-PR CI, so no additional PAT is
required. To retry the process from the repository root:

```bash
gh workflow run release.yml --ref main
```

For metadata-only checks without Docker or third-party Python packages:

```bash
python3 scripts/check-examples.py --metadata-only
```
