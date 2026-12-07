# 07. コンポーネント間の通信設計

[01 共通の取り決め](01-shared-contract.md) を、コンポーネント間のやりとりの順番として並べたもの。レビューはこの文書で流れを確認し、細部は 01 で確認する。

## 1. コンポーネントと経路

| コンポーネント | 置き場所 | 届く先 |
|---|---|---|
| agent（Claude Code / Agent SDK） | サンドボックス | 境界ゾーンの MCP だけ |
| gitlab-mcp / database-mcp | 境界ゾーン（DMZ） | 認可サーバー、記録の保存先、それぞれの下流（GitLab、本番 DB、作業用 DB インスタンス） |
| 認可サーバー | 社内 | 各 MCP のイベント受信口、ローテーション対象（GitLab、DB） |
| オーケストレーター | 社内 | 認可サーバー、サンドボックス（起動・トークン注入）、記録の保存先 |
| 記録の保存先 | 社内（例: 別アカウントの S3 + Object Lock） | —（追記のみ受け付ける） |

| 経路 | 用途 | 認証 |
|---|---|---|
| オーケストレーター → 認可 | セッション発行・延長・打ち切り | サービス間認証（mTLS） |
| agent → 各 MCP | MCP（Streamable HTTP） | MCP ごとのトークン（Bearer） |
| 各 MCP → 認可 | 登録、交換、セッション状態の照会、MCP 自身の資格情報の取得、JWKS 取得 | mTLS（呼び出し元 MCP を識別） |
| 認可 → 各 MCP | イベント（終了・失効・ツール変更） | mTLS + 署名 |
| 認可 → 下流 | 資格情報のローテーション | 下流ごとの専用アカウント |
| 各 MCP → 下流 | 中継・クエリ | 交換で得た資格情報 |
| 各 MCP / オーケストレーター → 記録の保存先 | 記録の追記 | 追記のみの権限 |

## 2. MCP の登録（起動時・設定変更時）

```mermaid
sequenceDiagram
  participant M as database-mcp
  participant A as 認可サーバー
  M->>A: GET /.well-known/jwks.json（トークン検証用の鍵）
  M->>A: PUT /mcp-registrations/database-mcp（mTLS）<br/>tools・constraints_schema・resources・event_endpoint
  A-->>M: 200（manifest_version を受理）
  Note over A: 利用者は登録内容を元に<br/>セッションで使える範囲を決める
```

## 3. セッション開始

```mermaid
sequenceDiagram
  participant O as オーケストレーター
  participant A as 認可サーバー
  participant S as サンドボックス（agent）
  O->>A: POST /sessions（指示者・agent・MCPごとの tools/constraints/resources・期限）
  A-->>O: sid、MCPごとのトークン（aud 限定、exp = セッション上限）
  O->>S: 起動。mcpServers の headers に各トークン、git credential helper に gitlab-mcp 宛てトークン
  O->>O: agent の実行記録を sid 付きで保存開始
```

## 4. ツール呼び出し（database-mcp の例）

```mermaid
sequenceDiagram
  participant S as agent
  participant M as database-mcp
  participant A as 認可サーバー
  participant D as 本番DB（レプリカ）
  participant R as 記録の保存先
  S->>M: tools/call query_run（Bearer DB_MCP_TOKEN）
  M->>M: 署名・aud・exp をローカル確認
  alt キャッシュなし or 期限切れ
    M->>A: POST /oauth/token-exchange（mTLS）
    A-->>M: allow・tools/constraints・credentials（version）・cache_ttl
  end
  M->>M: ツールと引数が範囲内か確認
  M->>D: EXPLAIN（推定スキャン行数・コスト）
  alt 範囲外
    M->>R: 記録（deny と理由）
    M-->>S: isError（理由・retryable=false・hint）
  else 範囲内
    M->>D: BEGIN READ ONLY / SET LOCAL timeout / SELECT（行数上限）
    D-->>M: 結果
    M->>M: 結果ストアに保存（sid に紐付け）
    M->>R: 記録（クエリ本文・列名・行数）
    M-->>S: handle・要約・プレビュー
  end
```

## 5. 資格情報のローテーション

```mermaid
sequenceDiagram
  participant A as 認可サーバー
  participant D as 本番DB
  participant M as database-mcp
  A->>D: ALTER ROLE agent_sales PASSWORD …（ローテーション用アカウント）
  A->>A: credentials の version を更新
  Note over M: 既存の接続はそのまま使える
  M->>D: 新しい接続（古いパスワード）
  D-->>M: 認証失敗
  M->>A: 交換し直し（キャッシュを使わない、1 回だけ）
  A-->>M: 新しい version の credentials
  M->>D: 新しい接続（新しいパスワード）。古い版のプールは使い終わったら閉じる
```

## 6. ツール指定の変更

```mermaid
sequenceDiagram
  participant U as 利用者
  participant A as 認可サーバー
  participant M as database-mcp
  participant S as agent
  U->>A: セッションの範囲を変更
  A->>M: session.tools_changed（event_id・sid・session_version）
  M->>M: キャッシュ破棄（重複・古い版は無視）
  M-->>S: notifications/tools/list_changed
  S->>M: tools/list
  M->>A: 交換（新しい範囲）
  M-->>S: 新しい一覧（変更点は次のツール結果にも一言添える）
```

## 7. セッション終了と後片付け

```mermaid
sequenceDiagram
  participant O as オーケストレーター
  participant A as 認可サーバー
  participant M as database-mcp
  participant D as 本番DB / 作業用DB
  O->>A: DELETE /sessions/{sid}
  A->>M: session.ended
  M->>D: 実行中クエリの取り消し、作業用DBの破棄
  M->>M: キャッシュ・結果ハンドルの削除
  Note over M: イベントを取りこぼした場合
  M->>M: 定期掃除：期限を過ぎたセッションの資源を列挙
  M->>A: GET /sessions/{sid}/status
  A-->>M: ended / revoked / active（延長済み）
  M->>D: ended・revoked のものだけ破棄
```

## 8. 作業用 DB の払い出し

```mermaid
sequenceDiagram
  participant S as agent
  participant M as database-mcp
  participant A as 認可サーバー
  participant P as 本番DB
  participant W as 作業用DBインスタンス
  S->>M: scratch_create(profile)
  M->>M: 範囲確認（profiles）
  M->>A: POST /service-credentials scratch-pg-admin（mTLS、キャッシュあり）
  M->>W: CREATE ROLE / CREATE DATABASE scratch_<sid>
  M-->>S: 作成済み
  S->>M: scratch_copy(prod-pg, SELECT …, target)
  M->>P: EXPLAIN → 範囲内なら COPY (SELECT …) TO STDOUT
  M->>W: COPY target FROM STDIN（行数・容量の上限内）
  M-->>S: コピー件数
```

## 9. 確認して足したこと

通信を順に並べた結果、次を 01 に追加した。

| # | 気づいた点 | 対応（案） |
|---|---|---|
| 1 | Agent SDK の `headers` は起動時に固定され、途中でトークンを差し替えられない。セッション延長とトークン期限が噛み合わない | トークンの `exp` はセッション上限に合わせる。延長は認可サーバー側の期限だけを延ばし、有効性は交換で判断する（01 §2.3） |
| 2 | 定期掃除が、延長されたセッションの作業用 DB を誤って消すおそれ | 消す前にセッション状態を照会する API を設ける（01 §4.1） |
| 3 | イベントの重複・順序入れ替わり | `event_id` と `session_version` を付け、MCP は重複と古い版を捨てる（01 §4） |
| 4 | DB 資格情報のローテーションには DB 側の権限が要る | agent 用ロールだけを変更できる専用アカウントを認可サーバーが持つ。失敗時は一度だけ交換し直す（01 §9.1） |
