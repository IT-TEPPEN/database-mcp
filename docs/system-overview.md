# 全体像：やりとりと、コンテキスト

database-mcp の**今の形の地図**。誰が誰とどうやりとりするか、中のコンテキストの分け方、用語だけを書く。なぜそう決めたかは各 ADR にある。
認可サーバー側の口と形は、IT-TEPPEN/auth の ADR（015・016・010・024・025）と `docs/system-overview.md` が正。

## 1. 置き場所

```
┌ サンドボックス（境界ゾーン以外への経路なし）┐
│ agent（Claude Code / Agent SDK）            │
│   DB_MCP_TOKEN (aud=database-mcp)           │
│   GITLAB_MCP_TOKEN (aud=gitlab-mcp)         │
└──────┬──────────────────────────────────────┘
       │ MCP（Streamable HTTP、Authorization: Bearer）
┌ 境界ゾーン（DMZ）─────────────────────────────┐
│  database-mcp      gitlab-mcp      （ほかの MCP） │
└──────┬───────────────┬────────────────────────┘
       │ 交換・取り出し │ 読み取り専用の接続
┌ 社内 ─────────────────────────────────────────┐
│ 認可サーバー   本番 DB（レプリカ）   作業用 DB インスタンス │
│ AI 基盤（渡す側）            記録の保存先（追記のみ）│
└───────────────────────────────────────────────┘
```

## 2. 外とのやりとり

| # | 誰が → 誰に | 入口と形 | 何のため | 決めた文書 |
|---|---|---|---|---|
| ① | AI 基盤 → 認可サーバー | `/oauth2/token`（client_credentials、`resource`、`authorization_details`） | 許可を作り、一時トークンを取る | auth ADR-015、ADR-005 |
| ② | AI 基盤 → サンドボックス | 起動、`mcpServers` の `headers` | 一時トークンを agent に渡す | auth ADR-015 |
| ③ | agent → database-mcp | MCP（Bearer 一時トークン） | ツールを呼ぶ | ADR-004 |
| ④ | database-mcp → 認可サーバー | `/oauth2/token`（client_credentials、`private_key_jwt`）と API の登録 | 起動時の登録 | ADR-005 |
| ⑤ | database-mcp → 認可サーバー | `/oauth2/token`（RFC 8693 の交換） | 許可の範囲を知る | ADR-005 |
| ⑥ | database-mcp → 認可サーバー | `/api/v3/secrets` | DB の資格情報を取り出す | ADR-006、ADR-010 |
| ⑦ | 認可サーバー → database-mcp | Webhook（`grant_id`・`event_id` だけ。署名なし） | 許可が変わったことを知らせる | auth ADR-015、ADR-005 |
| ⑧ | database-mcp → 認可サーバー | `/api/v3/grants/{grant_id}` | 許可の今の状態を確かめる | ADR-005 |
| ⑨ | database-mcp → 本番 DB | DB のプロトコル | 事前調査・実行計画・クエリ・コピー元 | ADR-007、ADR-009 |
| ⑩ | database-mcp → 作業用 DB | DB のプロトコル | 払い出し・コピー先・任意 SQL・破棄 | ADR-010 |
| ⑪ | database-mcp・AI 基盤 → 記録の保存先 | 追記だけ | 記録 | ADR-011 |

## 3. コンテキスト

| コンテキスト | 責務 | ツール | ADR |
|---|---|---|---|
| access | 許可を知る（認可サーバーに従う） | — | 005 |
| connection | DB と役割、資格情報、接続プール | — | 006 |
| query | クエリの安全な実行 | `query_plan`・`query_run` | 007 |
| result | 結果の保持と返し方 | `result_fetch`・`result_profile` | 008 |
| catalog | 意味付けと探索、事前調査 | `catalog_overview`・`catalog_search`・`catalog_describe_entity`・`catalog_describe_table` | 009 |
| scratch | 作業用 DB | `scratch_create`・`scratch_copy`・`scratch_exec`・`scratch_drop` | 010 |
| record | 記録 | — | 011 |

関係と依存の向きは [ADR-003](../adr/003-contexts-and-dependencies.md)。

## 4. 流れ

### 4.1 起動と許可

```mermaid
sequenceDiagram
  participant M as database-mcp
  participant A as 認可サーバー
  participant P as AI 基盤（space）
  participant S as サンドボックス（agent）
  M->>A: 自身のトークン（client_credentials、private_key_jwt）
  M->>A: API の登録し直し（許可の範囲の形・接続とプロファイルの一覧・知らせの先）
  P->>A: 許可の作成（resource=database-mcp、authorization_details）
  A-->>P: 一時トークン（sub=space、sid=grant_id、aud=database-mcp、exp=許可の上限）
  P->>S: 起動。mcpServers の headers に一時トークン
```

### 4.2 クエリの実行（`query_run`）

```mermaid
sequenceDiagram
  participant S as agent
  participant M as database-mcp
  participant A as 認可サーバー
  participant D as 本番 DB（レプリカ）
  participant R as 記録の保存先
  S->>M: tools/call query_run（Bearer 一時トークン）
  M->>M: [access] トークンと送り元の確かめ（L1）
  alt 交換したトークンがない・切れた
    M->>A: 交換
    A-->>M: 取り出し用トークン（30〜60 秒）、authorization_details、使ってよい送り元
  end
  M->>M: [access] ツールと接続が許可の中か、上限に丸める
  alt 資格情報のキャッシュがない・切れた
    M->>A: [connection] 取り出し（種類と host/port/database/user で選ぶ）
    A-->>M: パスワード・版・キャッシュの秒数
  end
  M->>D: [query] EXPLAIN
  alt 上限を超える
    M->>R: [record] deny と理由
    M-->>S: isError（OVER_LIMIT・hint）
  else 上限の中
    M->>D: [query] BEGIN READ ONLY / SET LOCAL … / SELECT（application_name=grant_id）
    D-->>M: 結果
    M->>M: [result] 結果ストアに置く
    M->>R: [record] クエリ本文・列名・行数
    M-->>S: ハンドル・要約・プレビュー
  end
```

### 4.3 資格情報の入れ替え

```mermaid
sequenceDiagram
  participant A as 認可サーバー
  participant D as 本番 DB
  participant M as database-mcp
  A->>D: 預けた DB ユーザー自身で ALTER ROLE … PASSWORD
  A->>A: 項目の版を上げる
  M->>D: 新しい接続（古いパスワード）
  D-->>M: 認証の失敗
  M->>A: [connection] キャッシュを使わず 1 回だけ取り直す（L2）
  A-->>M: 新しい版
  M->>D: 新しい版のプールで接続。古いプールは使い終わったら閉じる
```

### 4.4 許可の変更と終了

```mermaid
sequenceDiagram
  participant P as AI 基盤
  participant A as 認可サーバー
  participant M as database-mcp
  participant S as agent
  participant D as 本番 DB・作業用 DB
  P->>A: 使える操作の変更、または打ち切り
  A->>M: 知らせ（grant_id・event_id）
  M->>M: [access] event_id で重複を捨てる（L1）
  M->>A: [access] GET /api/v3/grants/{grant_id}
  alt 変わった
    M-->>S: notifications/tools/list_changed
  else 終わった
    M->>D: [query] 実行中のクエリを取り消す / [scratch] 作業用 DB を破棄
    M->>M: [result] ハンドルを消す
  end
  Note over M: 知らせを取りこぼしたときは、定期掃除で<br/>状態を確かめてから、終わったものだけ消す
```

### 4.5 作業用 DB

```mermaid
sequenceDiagram
  participant S as agent
  participant M as database-mcp
  participant A as 認可サーバー
  participant D as 本番 DB
  participant W as 作業用 DB インスタンス
  S->>M: scratch_create(profile)
  M->>A: [scratch] 管理用の資格情報（チームの項目、自身のトークン）
  M->>W: CREATE ROLE / CREATE DATABASE scratch_<grant_id>
  S->>M: scratch_copy(sales-db:analyst, SELECT …, target)
  M->>D: [query] 解析・EXPLAIN・判定 → COPY (SELECT …) TO STDOUT
  M->>W: COPY target FROM STDIN（行数・容量の上限の中）
  M-->>S: コピーした件数
```

## 5. 用語

コードの名前もこの用語に合わせる。

| 用語 | コードの名前 | 意味 |
|---|---|---|
| サンドボックス | — | agent の実行環境。境界ゾーンにしか届かない |
| 境界ゾーン | — | サンドボックスから届く唯一の領域（DMZ）。境界 MCP を置く |
| 渡す側（space） | `requester` | 許可を作る側。AI 基盤の space（グループとシステムユーザー） |
| プロジェクト | — | DB を持ち、DB ユーザーとその権限を作る側 |
| 許可 | `Grant`・`GrantId` | 渡す側が作る「どの受け手に、何を、いつまで許したか」。agent 1 体分の作業の単位（auth ADR-015） |
| 許可の範囲 | `GrantScope` | 許可で使ってよいツール・接続・負荷の上限・作業用 DB（ADR-005 の 2） |
| DB | `Database` | database-mcp の設定の単位。エンジン・ホスト・データベース・役割・オントロジーを束ねる |
| 役割 | `Role` | DB の中の、1 つの DB ユーザーに対応する使い方（例：分析、集計） |
| 接続 | `Connection`・`ConnectionId` | DB と役割の組。`<DB の ID>:<役割の ID>` |
| 負荷の上限 | `Limits` | スキャン行数・返す行数・バイト数・時間・同時実行数の上限 |
| 負荷の判定 | `LoadCheck` | 実行計画を負荷の上限と比べること。`allow`・`deny`・`suggest` |
| シャドーモード | `LimitsMode` | 負荷の判定を記録だけにし、実行は止めない状態 |
| 結果ハンドル | `ResultHandle` | 結果ストアに置いた結果を指す ID |
| オントロジー | `Ontology` | DB に付ける意味付け（Domain・Entity・Mapping・Relation・Metric・Glossary） |
| 事前調査 | `Probe` | DB の表・行数・統計などを集めること |
| 作業用 DB | `ScratchDatabase` | 許可ごとに払い出す、書き込める DB。本番とは別のインスタンス |
| プロファイル | `ScratchProfile` | 人が定義する作業用 DB の型（エンジン・TTL・容量・コピーの上限） |
| 記録 | `Record` | database-mcp の操作の記録。データそのものは持たない |
