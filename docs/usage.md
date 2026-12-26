# Install and usage

[README](../README.md) · **English** · [한국어](usage.ko.md)

## Install

### Claude Code

```bash
/plugin marketplace add TeiNam/easy-rdbms
/plugin install easy-rdbms@easy-rdbms
```

### Codex

```bash
codex plugin marketplace add TeiNam/easy-rdbms
codex plugin add easy-rdbms@easy-rdbms
```

Codex does not trust plugin hooks automatically. After installation, open `/hooks`, review the
Easy RDBMS `SessionStart` hook, and trust it to enable automatic engine detection.

Claude Code and Codex also install from a local checkout — pass the path instead of the repo slug.

### Kiro

The repository root is a Kiro power in the [Agent Plugins](https://agent-plugins.org/) format: a
`plugin.json` manifest plus the same `skills/`.

- **Kiro IDE**: Powers panel → **Add Custom Power** → **Import power from GitHub** →
  `https://github.com/TeiNam/easy-rdbms`
- **Kiro CLI V3** installs from a catalog name or a local path, so clone first:

  ```bash
  git clone https://github.com/TeiNam/easy-rdbms.git
  kiro-cli powers install ./easy-rdbms
  ```

The power activates when a conversation mentions database work (the `plugin.json` keywords) and
loads the nine skills. Kiro does not run the session hook, the Claude Code commands, or the
subagents; the skills confirm the engine from repository files themselves.

### Updating

In Claude Code, run `/easy-rdbms:update`; in Codex, invoke `$easy-rdbms:update`; in Kiro, ask
for an easy-rdbms update, or use **Check for updates** on the power in the IDE.
The shared update skill refreshes the source, updates the installed plugin, and verifies the
installed version. It operates on the current harness unless you request more than one.

For an older installation that does not have the update skill yet, use the native CLI commands:

```bash
# Claude Code
claude plugin marketplace update easy-rdbms && \
  claude plugin update easy-rdbms@easy-rdbms && \
  claude plugin list --json

# Codex: refresh the catalog, then update the installed plugin
codex plugin marketplace upgrade easy-rdbms && \
  codex plugin add easy-rdbms@easy-rdbms && \
  codex plugin list --marketplace easy-rdbms --json

# Kiro CLI V3: update the clone, then reinstall from the same path
git -C easy-rdbms pull --ff-only && kiro-cli powers install ./easy-rdbms
```

Start a new Codex session afterwards. In Claude Code, run `/reload-plugins` or start a new session.
Local paths and pinned refs retain their configured source. Claude Code also supports marketplace
auto-update: `/plugin` → Marketplaces → easy-rdbms → Enable auto-update. This is opt-in for
third-party marketplaces; the plugin does not change that setting.

## What's inside

Nine skills, shared by all three harnesses: eight for database work and one for plugin updates.
They activate when a task mentions relevant work; you can also name one explicitly.

| Skill | Use it for |
|---|---|
| `db-select` | Which database, which topology, and what it costs over three years |
| `rdbms-modeling` | Conceptual → logical → physical design with a confirmation gate between stages |
| `rdbms-review` | Reviewing existing SQL, schemas, and migrations |
| `rdbms-naming` | Table, column, index, and constraint naming; data type selection |
| `mysql-guideline` | MySQL 8.4 / 9.7 LTS and Aurora MySQL mechanics |
| `postgres-guideline` | PostgreSQL 18, 16/17 and 19 compatibility, managed/Aurora, FDW/PostGIS/pgvector |
| `sqlite-guideline` | SQLite 3.37+ — embedded, local, prototype |
| `database-migrations` | Zero-downtime schema change and rollback strategy |
| `update` | Update this plugin and verify its installed version |

`rdbms-modeling` carries **ten reference files** loaded on demand, so the policy detail costs
nothing until the model actually needs it.

### Explicit invocation

Skills activate automatically when the task matches. To invoke one explicitly:

| Task | Claude Code | Codex |
|---|---|---|
| Database selection | `/easy-rdbms:db-select` | `$easy-rdbms:db-select` |
| Schema design | `/easy-rdbms:schema-design` | `$easy-rdbms:rdbms-modeling` |
| Schema review | `/easy-rdbms:schema-review` | `$easy-rdbms:rdbms-review` |
| Plugin update | `/easy-rdbms:update` | `$easy-rdbms:update` |

Codex users can browse installed skills with `/skills`. Codex plugins do not register custom slash
commands. In Kiro the power turns on from keywords; name a skill (for example `rdbms-modeling`) in
the request to pin it.

### Subagents (Claude Code only)

`rdbms-modeler` and `rdbms-reviewer` — thin wrappers over the skills. Codex plugins cannot
register named subagents, so on Codex the same procedures live entirely in the skill bodies.

### Session hook

On session start the hook reads `docker-compose.yml`, `.env`, `alembic.ini`,
`prisma/schema.prisma`, `package.json`, `requirements.txt`, `Cargo.toml`, `go.mod`, and similar,
then reports the engine once. It recognizes PostGIS/pgvector images and Java build files, and
keeps both **MariaDB and MySQL** when both are configured. With multiple engines it preserves the
user's specified target and asks only when the target is unresolved. Silent when nothing is found.
An explicit project path takes priority; otherwise the hook checks the current directory and its
ancestors through the Git root. Outside Git it checks only the current directory. Kiro powers have
no hooks, so in Kiro the skills confirm the engine from repository files instead.
