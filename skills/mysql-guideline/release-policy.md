# MySQL Release Policy — Innovation vs LTS

Since 2023-07 (after 8.0), MySQL ships on **two tracks**. When someone says "use the latest version", which
track matters. (Checked 2026-12-23; recheck vendor release notes and support dates before acting.)

| Aspect | Innovation | LTS (Long-Term Support) |
|--------|------------|-------------------------|
| Nature | New features first (like the old 8.0 rolling model) | Stability first; features added/removed only in the first release of the series, then frozen |
| Support window | Short (quickly superseded by the next Innovation) | Oracle Lifetime Support — **Premier 5 years + Extended 3 years** from the series release |
| Behavior changes | Possible even between minor versions | Avoided within the same LTS series — bug and security fixes still land, so read the release notes |
| Best for | Fast CI/CD with strong automated tests | Production, long-term stability |
| Representative versions | 9.0 – 9.6 (quarterly; 9.6 is the last Innovation before 9.7 LTS); after 9.7, numbered by year and month — 26.7, 26.10 | **8.4.x** (first LTS) · **9.7.x** (2026-04, second LTS) |
| Upgrade path | Direct between Innovation within the same major (9.0 → 9.1) | Cross-major Innovation upgrades must go through the nearest LTS (8.3 → **8.4 LTS** → 9.0). LTS→next LTS supported (**8.4.x → 9.7.x**); skipping an LTS series is not |

> **Common confusion — "9.7 = latest Innovation" is wrong.** **9.7.x is the second LTS** (after 8.4), released
> 2026-04. The official manual documents the "8.4.x LTS → 9.7.x LTS" upgrade path. 9.0–9.6 are Innovation, and
> **9.7 returns to LTS** (repeating the 8.1–8.3 Innovation → 8.4 LTS pattern). So don't lump "latest 9.x" as
> Innovation — the **9.7.x series** is LTS (the year.month Innovation releases after it, 26.7 and 26.10, are not).
>
> **Docker tags follow the same split.** `mysql:lts` is 9.7.x, while `mysql:latest` and `mysql:innovation`
> point at the newest Innovation release. A Dockerfile that says `latest` therefore gets Innovation, and one
> that says `lts` moves to the next LTS series when it ships. Read `lts` to find the current LTS, then pin
> `mysql:9.7` (or an exact patch such as `9.7.4`).
>
> Also: **Connector/J 9.7.0** and **server 9.7.x** share a number but differ in nature. The connector is a
> **single track** (no Innovation/LTS split) that just tracks the latest server number and is compatible with
> all supported servers (8.0 / 8.4 / 9.x).

## Practical guidance

Oracle's Technology Products support schedule (effective 2026-08-07) lists:

| LTS series | General availability | Premier support ends | Extended support ends |
|---|---|---|---|
| MySQL 8.4 | 2024-04 | 2029-04 | 2032-04 |
| MySQL 9.7 | 2026-04 | 2031-04 | 2034-04 |

These are Oracle's support dates, not a managed provider's version-retirement schedule.

- **Production defaults to an LTS track.** Current choices: **8.4.x** (mature first LTS) and **9.7.x** (2026-04
  second LTS). Use an Innovation release (now 26.x) only when a specific new feature is required.
  - **New builds with no version specified**: self-managed and Docker take the newest LTS (**9.7.x**,
    image pinned to `mysql:9.7`); RDS for MySQL takes **9.7.x** (GA 2026-11-18, launched with 9.7.4);
    Aurora MySQL takes **8.4.x** — as of 2026-12 Aurora has no 9.7-compatible version (latest 8.4.12),
    per the version table in `db-select`. An existing 8.4 installation moves to 9.7.x only as a
    planned LTS→LTS upgrade; RDS upgrades 8.4 → 9.7 only, so 8.0 goes through 8.4 first.
- **AWS RDS/Aurora for MySQL** keeps its own supported-version roadmap — community Innovation/LTS tracks don't
  necessarily match what RDS offers. **Check the AWS RDS supported-version list separately** before migrating.
- MySQL Connectors (JDBC included) release on a **single track** compatible with all supported server versions
  (8.0, 8.4, 9.x).

Sources:
[Oracle Lifetime Support — Technology Products](https://www.oracle.com/us/support/library/lifetime-support-technology-069183.pdf) ·
[MySQL 8.4 Reference Manual — 1.3 MySQL Releases: Innovation and LTS](https://dev.mysql.com/doc/refman/8.4/en/mysql-releases.html) ·
[MySQL blog — Introducing MySQL Innovation and LTS versions](https://dev.mysql.com/blog-archive/introducing-mysql-innovation-and-long-term-support-lts-versions/) ·
[MySQL on Amazon RDS versions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MySQL.Concepts.VersionMgmt.html) ·
[Aurora MySQL release notes — document history](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraMySQLReleaseNotes/doc-history.html)
