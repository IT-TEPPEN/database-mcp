# ADR-009: 意味付けと探索

## Status
Accepted（2026-12。用語集の置き場所は未決）

## Context

agent が DB を正しく・速く使うには、表と列の物理的な形だけでなく、業務上の意味（何が顧客で、売上はどう数えるか）が要る。今は意味付けの資産がない。データカタログは今後出てくれば頼り、なければここで作る。

スキーマを一度に全部渡すと、コンテキストが埋まる。

## Decision

### 1. 段階的に開示する

一覧（名前と一行の説明）→ 検索 → 1 つの詳しい説明、の順に深く掘らせる。

| ツール | 中身 |
|---|---|
| `catalog_overview(connection)` | ドメインとエンティティの一覧（名前と一行の説明だけ） |
| `catalog_search(connection, query)` | 用語・エンティティ・表・列を横断して探す |
| `catalog_describe_entity(connection, name)` | エンティティの意味、対応する表、関係、指標 |
| `catalog_describe_table(connection, table, columns?)` | 列・型・コメント・統計の要約 |

- **その接続の DB ユーザーが権限を持つ表・列だけを見せる**（PostgreSQL は `has_table_privilege`・`has_column_privilege`）。使えない表を agent が探して時間を使わないため。

### 2. オントロジー

- オントロジーは **DB** に付ける（役割には付けない）。どの役割・どの space から使っても同じものを使い、見せる範囲だけを上の 1 で絞る。
- はじめは Git で管理する宣言ファイル（YAML）にする。データカタログや RDF・OWL へ出せる構造にしておく。
- 意味付けは agent が辿るための情報で、許可・拒否の判定には使わない。分類のラベル（機密など）も持たない。

| 要素 | 中身 |
|---|---|
| Domain | 業務の領域（販売、在庫、会員…） |
| Entity | 業務上のもの（顧客、注文…）。説明、同義語、識別子 |
| Mapping | Entity と物理の表・列の対応（DB をまたいでよい） |
| Relation | Entity どうしの関係（多重度、結合キー。DB をまたぐときは作業用 DB での結合を案内する） |
| Metric | 指標の定義（式、粒度、注意点）。例：売上 ＝ 返品を除く受注金額 |
| Glossary | 用語集（社内の用語 → Entity・Metric・値の意味） |

```yaml
# ontology/entities/customer.yaml
entity: Customer
domain: sales
description: 取引のある法人・個人の顧客
synonyms: [顧客, 取引先, client]
mappings:
  - database: sales-db
    table: public.customers
    key: customer_id
    columns:
      segment: { meaning: 顧客区分, values: { A: 大口, B: 一般, C: 休眠 } }
  - database: legacy-sales-db
    table: dbo.CUST_MST
    key: CUST_CD
    note: 2019 年以前の顧客。CUST_CD は sales-db の legacy_code に対応
relations:
  - to: Order
    cardinality: one-to-many
    join: { database: sales-db, on: "customers.customer_id = orders.customer_id" }
```

### 3. 事前調査

DB を登録したときと定期的に、読み取り専用の DB ユーザーで次を集める。オントロジーの下書きと、負荷の上限（ADR-007）の目安の材料にする。

| 項目 | PostgreSQL | SQL Server |
|---|---|---|
| 表・列・型 | `information_schema`、`pg_catalog` | `sys.tables`、`sys.columns` |
| 行数・サイズ | `pg_class.reltuples`、`pg_total_relation_size` | `sys.dm_db_partition_stats` |
| インデックス | `pg_index` | `sys.indexes` |
| 外部キー | `pg_constraint` | `sys.foreign_keys` |
| コメント | `pg_description` | 拡張プロパティ（`MS_Description`） |
| 値の分布 | `pg_stats`（見られる範囲） | 統計情報（権限しだい） |

- 下書きは事前調査の結果から機械的に作り（必要なら AI に補わせ）、**人がマージリクエストで承認する**。
- 調査のクエリも記録に残す（ADR-011）。

## あとで足すもの

- `metric_query(metric, dimensions, filters)`：指標の定義から SQL を作るツール。

## 未決事項

- 用語集の置き場所。MCP はリモートで動くので、agent の実行フォルダは読めない。
  - 案 A（推奨）：database-mcp の設定（Git 管理）を正とし、`catalog_search` から引けるようにする。agent の実行フォルダには必要に応じて配る。
  - 案 B：agent が実行フォルダの用語集を自分で読むだけにし、database-mcp は関知しない。

## Consequences

### Positive
- agent は少ないトークンで、使える表と意味に辿り着ける。

### Negative
- オントロジーの手入れは人の作業になる。下書きの生成で手間を減らす。
