# 03. 意味付け（オントロジー）と事前調査

## 1. 方針

- 既存の意味付け資産はない。データカタログが今後出てくればそちらに頼り、必要ならここで作る
- 最初は **リポジトリ管理の宣言ファイル（YAML）** とする。将来、データカタログや RDF/OWL 等へ出力・連携できる構造にしておく
- 下書きは事前調査の結果から機械的に生成し（必要に応じて AI に補完させ）、**人がマージリクエストで承認** する
- 分類ラベルはポリシー判定とデータフロー制御の入力になる（安全性と直結する）

## 2. モデル

| 要素 | 内容 |
|---|---|
| Domain | 業務領域（販売、在庫、会員…） |
| Entity | 業務上のもの（顧客、注文…）。説明、同義語、識別子 |
| Mapping | Entity ↔ 物理テーブル・列（接続をまたいでよい） |
| Relation | Entity 間の関係（多重度、結合キー、接続をまたぐ場合は作業用 DB での結合を案内） |
| Metric | 指標の定義（式、粒度、注意点）。例: 売上 = 返品を除く受注金額 |
| Classification | 列・テーブルの分類ラベルと PII フラグ |
| Glossary | 用語集（社内用語 → Entity / Metric / 値の意味） |

```yaml
# ontology/sales-analytics/entities/customer.yaml
entity: Customer
domain: sales
description: 取引のある法人・個人の顧客
synonyms: [顧客, 取引先, client]
mappings:
  - connection: prod-pg
    table: public.customers
    key: customer_id
    columns:
      customer_id:   { meaning: 顧客ID }
      name:          { meaning: 顧客名, label: confidential, pii: true }
      email:         { meaning: 連絡先メール, label: restricted, pii: true }
      segment:       { meaning: 顧客区分, values: { A: 大口, B: 一般, C: 休眠 } }
  - connection: legacy-mssql
    table: dbo.CUST_MST
    key: CUST_CD
    note: 2019 年以前の顧客。CUST_CD は prod-pg の legacy_code に対応
relations:
  - to: Order
    cardinality: one-to-many
    join: { connection: prod-pg, on: "customers.customer_id = orders.customer_id" }
```

## 3. 用語集の置き場所（確認中）

MCP がリモートで動くため、agent の実行フォルダは MCP から読めない。

- **案 A（推奨）**: プロジェクト設定（Git 管理）側を正とし、`catalog_search` から引けるようにする。agent の実行フォルダには必要に応じて配布する
- 案 B: agent が実行フォルダの用語集を自分で読むだけにし、MCP は関知しない

## 4. 接続先の事前調査（プロービング）

接続登録時と定期的に、読み取り専用ユーザーで次を収集する。結果はポリシーの閾値と、オントロジーの下書きの材料になる。

| 項目 | PostgreSQL | SQL Server |
|---|---|---|
| テーブル・列・型 | `information_schema`, `pg_catalog` | `sys.tables`, `sys.columns` |
| 行数・サイズ | `pg_class.reltuples`, `pg_total_relation_size` | `sys.dm_db_partition_stats` |
| インデックス | `pg_index` | `sys.indexes` |
| 外部キー | `pg_constraint` | `sys.foreign_keys` |
| コメント | `pg_description` | 拡張プロパティ（`MS_Description`） |
| 値の分布 | `pg_stats`（閲覧権限がある範囲） | 統計情報（`DBCC SHOW_STATISTICS` 相当、権限次第） |

- PII の推定（列名・型・サンプルの形式から）を下書きに付け、人が確認する
- 調査クエリ自体も監査ログに残す
- 「どういうクエリなら OK か」の評価は、この統計とシャドーモードのログを突き合わせて行う
