<div align="center">

# Easy RDBMS

**Database design your AI coding agent gets right before the table is full**

[![CI](https://img.shields.io/github/actions/workflow/status/TeiNam/easy-rdbms/release.yml?branch=main&label=CI)](https://github.com/TeiNam/easy-rdbms/actions/workflows/release.yml)
[![Release](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FTeiNam%2Feasy-rdbms%2Fmain%2Fplugin.json&query=%24.version&prefix=v&label=release&color=blue)](https://github.com/TeiNam/easy-rdbms/releases)
[![License](https://img.shields.io/github/license/TeiNam/easy-rdbms)](LICENSE)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Codex%20%7C%20Kiro-D97757)](#quick-start)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4%20%7C%209.7%20LTS-4479A1?logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3.37%2B-003B57?logo=sqlite&logoColor=white)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/teinam)

[Quick Start](#quick-start) · [How it works](#how-it-works) · [Same app, designed twice](docs/with-and-without.md) · [Design guide](docs/guide.md) · [Changelog](CHANGELOG.md)

**English** · [한국어](README.ko.md) · [日本語](README.ja.md)

<img src="docs/assets/demo.gif" alt="In Claude Code, /easy-rdbms:schema-design is asked for a small clinic's booking service. The agent drafts a conceptual model, then stops and asks five questions before going on to stage 2" width="800">

</div>

AI agents write good application code, but their default schemas are right on day one and expensive a year later.
Easy RDBMS is a plugin for people who build with Claude Code, Codex, or Kiro. It makes the agent choose a database,
model your data in stages, and review the SQL while changing it still costs nothing.

| The agent's default | What happens later | With Easy RDBMS |
|---|---|---|
| `messages.id SERIAL` | At 10,000 inserts/s, PostgreSQL `int` runs out in about 2.5 days, and deleting rows does not give the range back | `bigint` for tables that grow without a cap |
| `ON DELETE CASCADE` to messages | Deleting one account walks the largest table in a single transaction | An explicit, batched deletion path |
| `cost FLOAT` | Rounding error builds up until the invoice and the ledger disagree | `numeric`, sized for the currency |

## Why use it

- **A database that fits your scale.** It asks for 13 facts such as traffic, budget, and team, then names one default out of up to three candidates, with a three-year cost assessment.
- **No surprise tables.** Requirements go through conceptual, logical, and physical models, and the agent stops twice for your confirmation before writing DDL.
- **Reviews you can act on.** Schemas, queries, and migrations come back as findings ordered by severity, each with its location, impact, and exact fix.
- **Schema changes without downtime.** Migration steps are ordered for live tables, with workflows for Prisma, Drizzle, Kysely, Django, and golang-migrate.
- **One naming style everywhere.** Tables, columns, indexes, and constraints follow one set of rules on MySQL, PostgreSQL, and SQLite.
- **Advice that has been run.** CI executes the documented examples on PostgreSQL 16, 18, and 19, MySQL 8.4 and 9.7, and SQLite. [How it was verified](docs/verification.md)

## Quick Start

You need [Claude Code](https://code.claude.com/docs). Run these inside a session:

```text
/plugin marketplace add TeiNam/easy-rdbms
/plugin install easy-rdbms@easy-rdbms
/reload-plugins
```

Then describe what you want to build:

```text
/easy-rdbms:schema-design a booking service for a small clinic
```

The agent says which stages it will run, shows the concepts it found, and asks what is missing or misnamed. No DDL appears yet.

<details>
<summary><b>Codex</b></summary>

```bash
codex plugin marketplace add TeiNam/easy-rdbms
codex plugin add easy-rdbms@easy-rdbms
```

Start a new session, open `/hooks`, and trust the Easy RDBMS `SessionStart` hook to turn on automatic engine detection.
Then call `$easy-rdbms:rdbms-modeling` with your request.

</details>

<details>
<summary><b>Kiro</b></summary>

In Kiro IDE, open the Powers panel, choose **Add Custom Power** → **Import power from GitHub**, and enter
`https://github.com/TeiNam/easy-rdbms`. In Kiro CLI V3, install from a clone:

```bash
git clone https://github.com/TeiNam/easy-rdbms.git
kiro-cli powers install ./easy-rdbms
```

The power turns on when you mention database work. Kiro does not run the slash commands, subagents, or session hook.

</details>

Updating, local installs, and older versions: [Install and usage](docs/usage.md).

## How it works

<img src="docs/assets/workflow.en.svg" alt="You describe what you are building and the plugin helps pick a database. It drafts a conceptual model, and you confirm the terms or ask for changes. It then drafts a logical model, and you confirm the ERD or ask for changes. After that it writes the physical model as DDL and migration SQL, reviews it, and sends findings back to be fixed. When the review is clean, you ship it." width="800">

Each step is a separate request, so you can start anywhere: skip the database choice if you already have one, or only ask for a review.
The review does not start by itself, and the plugin never deploys for you.

## What to ask for

Skills start on their own when a task matches. To call one directly:

| You want to | Claude Code | Codex |
|---|---|---|
| Choose a database | `/easy-rdbms:db-select` | `$easy-rdbms:db-select` |
| Design tables | `/easy-rdbms:schema-design` | `$easy-rdbms:rdbms-modeling` |
| Review a schema, query, or migration | `/easy-rdbms:schema-review` | `$easy-rdbms:rdbms-review` |
| Change a schema that already holds data | `/easy-rdbms:database-migrations` | `$easy-rdbms:database-migrations` |
| Update the plugin | `/easy-rdbms:update` | `$easy-rdbms:update` |

There are nine skills in total. The other four cover naming and the MySQL, PostgreSQL, and SQLite rules, including Aurora, PostGIS, and pgvector.
As of December 2026, new projects default to PostgreSQL 18 and MySQL 9.7 LTS (8.4 on Aurora). An existing database keeps its version.

**Know before you start:** the confirmation stops cost extra turns, and the plugin does not tune a running database.
Relational engines other than these three are out of scope.

## Documentation

- [The same app, designed twice](docs/with-and-without.md): one chat app schema with and without the plugin
- [Design guide](docs/guide.md): every rule and the reason behind it
- [Install and usage](docs/usage.md): all three tools, updates, and engine detection
- [How it was verified](docs/verification.md): server runs, review rounds, and model tests

## Contributing

Issues and pull requests are welcome. [Development](docs/development.md) has the checks and the release process, and [AGENTS.md](AGENTS.md) has the repository rules.

Current: **0.9.0** · [Changelog](CHANGELOG.md) (Korean and English) <!-- x-release-please-version -->

## License

[MIT](LICENSE)
