<div align="center">

# Easy RDBMS

**テーブルが埋まる前に、AI エージェントに正しい DB 設計をさせる**

[![CI](https://img.shields.io/github/actions/workflow/status/TeiNam/easy-rdbms/release.yml?branch=main&label=CI)](https://github.com/TeiNam/easy-rdbms/actions/workflows/release.yml)
[![Release](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FTeiNam%2Feasy-rdbms%2Fmain%2Fplugin.json&query=%24.version&prefix=v&label=release&color=blue)](https://github.com/TeiNam/easy-rdbms/releases)
[![License](https://img.shields.io/github/license/TeiNam/easy-rdbms)](LICENSE)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Codex%20%7C%20Kiro-D97757)](#quick-start)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4%20%7C%209.7%20LTS-4479A1?logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3.37%2B-003B57?logo=sqlite&logoColor=white)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/teinam)

[Quick Start](#quick-start) · [仕組み](#仕組み) · [同じアプリを二度設計する](docs/with-and-without.md) · [設計ガイド](docs/guide.md) · [変更履歴](CHANGELOG.md)

[English](README.md) · [한국어](README.ko.md) · **日本語**

<img src="docs/assets/demo.gif" alt="Claude Code で /easy-rdbms:schema-design に小さなクリニックの予約サービスを依頼すると、エージェントが概念モデルの下書きを示したあと、次の段階へ進まずに止まって 5 つの質問をする流れ" width="800">

</div>

AI エージェントはアプリケーションコードを上手に書きます。しかし、既定のまま作ったスキーマは初日は正しくても、1 年後には高くつきます。
Easy RDBMS は、Claude Code、Codex、Kiro で開発する人のためのプラグインです。まだ無償で直せるうちに、
エージェントに DB を選ばせ、データを段階的にモデリングさせ、SQL をレビューさせます。

| エージェントの既定 | 後で起きること | Easy RDBMS を使うと |
|---|---|---|
| `messages.id SERIAL` | 毎秒 1 万件の挿入で PostgreSQL の `int` は約 2.5 日で枯渇し、行を削除しても範囲は戻らない | 際限なく増えるテーブルには `bigint` |
| messages への `ON DELETE CASCADE` | アカウントを 1 つ消すと、最大のテーブルを 1 つのトランザクションで走査する | 分割して消す明示的な削除経路 |
| `cost FLOAT` | 丸め誤差が積み重なり、請求書と台帳が合わなくなる | 通貨に合わせて桁を決めた `numeric` |

## 何がうれしいか

- **規模に合った DB を選べる。** トラフィック、予算、チームなど 13 項目を確認し、最大 3 つの候補から既定の推奨を 1 つ、3 年間のコスト評価とともに示します。
- **知らないうちにテーブルができない。** 要件は概念、論理、物理モデルを順に通り、エージェントは DDL を書く前に 2 回止まって確認を求めます。
- **すぐ直せるレビューが返る。** スキーマ、クエリ、マイグレーションの問題を重大度順に並べ、場所、影響、具体的な修正を付けます。
- **サービスを止めずにスキーマを変えられる。** 稼働中のテーブルに合わせた順序で手順を分け、Prisma、Drizzle、Kysely、Django、golang-migrate の手順を用意しています。
- **命名が一つにそろう。** MySQL、PostgreSQL、SQLite のどれでも、テーブル、列、インデックス、制約に同じ規則を使います。
- **実際に動かした助言。** CI がドキュメントの例を PostgreSQL 16、18、19、MySQL 8.4、9.7、SQLite で実行します。[検証の記録](docs/verification.md)（英語）

## Quick Start

[Claude Code](https://code.claude.com/docs) が必要です。セッション内で実行します。

```text
/plugin marketplace add TeiNam/easy-rdbms
/plugin install easy-rdbms@easy-rdbms
/reload-plugins
```

続けて、作りたいものを説明します。

```text
/easy-rdbms:schema-design 小さなクリニックの予約サービス
```

エージェントはどの段階を行うかを伝え、見つけた概念を示して、抜けや名前の間違いがないかを尋ねます。DDL はまだ出てきません。

<details>
<summary><b>Codex</b></summary>

```bash
codex plugin marketplace add TeiNam/easy-rdbms
codex plugin add easy-rdbms@easy-rdbms
```

新しいセッションを開き、`/hooks` で Easy RDBMS の `SessionStart` フックを信頼すると、エンジンの自動検出が有効になります。
その後、`$easy-rdbms:rdbms-modeling` に依頼内容を添えて呼び出します。

</details>

<details>
<summary><b>Kiro</b></summary>

Kiro IDE では Powers パネルで **Add Custom Power** → **Import power from GitHub** を選び、
`https://github.com/TeiNam/easy-rdbms` を入力します。Kiro CLI V3 ではクローンしてからインストールします。

```bash
git clone https://github.com/TeiNam/easy-rdbms.git
kiro-cli powers install ./easy-rdbms
```

会話に DB の作業が出てくると Power が有効になります。Kiro はスラッシュコマンド、サブエージェント、セッションフックを実行しません。

</details>

更新、ローカルからのインストール、古いバージョンについては[インストールと使い方](docs/usage.md)（英語）を参照してください。

## 仕組み

<img src="docs/assets/workflow.ja.svg" alt="作るものを説明すると、プラグインが DB 選びを手伝います。概念モデルの案が示され、用語を承認するか修正を求めます。次に論理モデルの案が示され、ERD を承認するか修正を求めます。その後、物理モデルを DDL と移行 SQL として書き、レビューの指摘は戻って直します。レビューに合格したら、自分でリリースします。" width="800">

各段階は別々の依頼なので、どこからでも始められます。すでに DB があれば選択を飛ばし、レビューだけを頼むこともできます。
レビューは自動では始まらず、プラグインが代わりにデプロイすることもありません。

## 何を頼めるか

スキルは関連する作業が出てくると自動で動きます。直接呼び出すときは次のように書きます。

| やりたいこと | Claude Code | Codex |
|---|---|---|
| DB を選ぶ | `/easy-rdbms:db-select` | `$easy-rdbms:db-select` |
| テーブルを設計する | `/easy-rdbms:schema-design` | `$easy-rdbms:rdbms-modeling` |
| スキーマ、クエリ、マイグレーションをレビューする | `/easy-rdbms:schema-review` | `$easy-rdbms:rdbms-review` |
| データの入ったスキーマを変更する | `/easy-rdbms:database-migrations` | `$easy-rdbms:database-migrations` |
| プラグインを更新する | `/easy-rdbms:update` | `$easy-rdbms:update` |

スキルは全部で 9 個です。残りの 4 個は命名と MySQL、PostgreSQL、SQLite の規則を扱い、Aurora、PostGIS、pgvector も含みます。
2026 年 12 月時点で、新しいプロジェクトの既定は PostgreSQL 18 と MySQL 9.7 LTS（Aurora は 8.4）です。既存の DB はバージョンを変えません。

**始める前に:** 確認の段階だけやり取りが増えます。また、稼働中の DB のチューニングは行いません。
PostgreSQL、MySQL、SQLite 以外のリレーショナル DB は対象外です。

## ドキュメント

詳細なドキュメントは英語と韓国語で書かれています。リンク先は英語版です。

- [同じアプリを二度設計する](docs/with-and-without.md): チャットアプリのスキーマを、プラグインなしとありで設計した比較
- [設計ガイド](docs/guide.md): すべての規則とその理由
- [インストールと使い方](docs/usage.md): 3 つのツールへの導入、更新、エンジン検出
- [検証](docs/verification.md): サーバーでの実行結果、レビューの記録、モデル別の試験

## コントリビュート

Issue と Pull Request を歓迎します。検査の方法とリリース手順は [Development](docs/development.md)、リポジトリの規則は [AGENTS.md](AGENTS.md) にあります（どちらも英語）。

現在のバージョンは **0.9.0** · [変更履歴](CHANGELOG.md)（韓国語・英語） <!-- x-release-please-version -->

## ライセンス

[MIT](LICENSE)
