# 07. コンポーネント間の通信設計

[01 認可サーバーとの取り決め](01-shared-contract.md) を、やりとりの順番として並べたもの。認可サーバー側の口と形は IT-TEPPEN/auth の ADR（015・016・010・024・025）と `docs/system-overview.md` が正。
認可サーバーとのやりとりは、database-mcp の中では auth アダプタ（L1・L2）に閉じる（[08](08-core-and-boundaries.md)）。

## 1. コンポーネントと経路

| コンポーネント | 置き場所 | 届く先 |
|---|---|---|
| agent（Claude Code / Agent SDK） | サンドボックス | 境界ゾーンの MCP だけ |
| database-mcp | 境界ゾーン（DMZ） | 認可サーバー、記録の保存先、本番 DB（レプリカ）、作業用 DB インスタンス |
| 認可サーバー | 社内 | 受け手の知らせの先（database-mcp）、ローテーションの対象 |
| AI 基盤（渡す側。space のシステムユーザー） | 社内 | 認可サーバー、サンドボックス（起動・トークン注入）、記録の保存先 |
| 記録の保存先 | 社内（例：別アカウントの S3 + Object Lock） | —（追記のみ受け付ける） |

| 経路 | 用途 | 認証 |
|---|---|---|
| AI 基盤 → 認可 | 許可の作成（`POST /oauth2/token`）・延長・打ち切り | space のシステムユーザー（鍵の署名・送り元の制限） |
| agent → database-mcp | MCP（Streamable HTTP） | 一時トークン（Bearer。宛先は database-mcp） |
| database-mcp → 認可 | API の登録、交換（`/oauth2/token`）、秘密の取り出し（`/api/v3/secrets`）、許可の状態（`/api/v3/grants/{grant_id}`）、JWKS | database-mcp のシステムユーザー（`private_key_jwt`・送り元の制限） |
| 認可 → database-mcp | 許可が変わった知らせ（中身なし・署名なし） | なし（受け手が問い合わせて確かめる） |
| database-mcp → 本番 DB・作業用 DB | クエリ、コピー、払い出し | 取り出した資格情報 |
| database-mcp・AI 基盤 → 記録の保存先 | 記録の追記 | 追記のみの権限 |

## 2. 起動時（登録）

```mermaid
sequenceDiagram
  participant M as database-mcp
  participant A as 認可サーバー
  M->>A: POST /oauth2/token（client_credentials、private_key_jwt）
  A-->>M: database-mcp 自身のトークン
  M->>A: API の登録し直し（操作の形・接続（DB と役割）の一覧・知らせの先）
  M->>A: GET JWKS（一時トークンの署名の確かめ用）
  Note over A: 渡す側は、登録された形と接続の一覧から<br/>許可の authorization_details を決める
```

## 3. 許可と一時トークン

```mermaid
sequenceDiagram
  participant P as AI 基盤（space）
  participant A as 認可サーバー
  participant S as サンドボックス（agent）
  P->>A: POST /oauth2/token（client_credentials、resource=database-mcp、authorization_details）
  A-->>P: 一時トークン（sub=space、sid=grant_id、aud=database-mcp、exp=許可の上限）
  P->>S: 起動。mcpServers の headers に一時トークン
  P->>P: agent の実行記録を grant_id 付きで保存開始
```

## 4. ツール呼び出し（query_run）

```mermaid
sequenceDiagram
  participant S as agent
  participant M as database-mcp
  participant A as 認可サーバー
  participant D as 本番DB（レプリカ）
  participant R as 記録の保存先
  S->>M: tools/call query_run（Bearer 一時トークン）
  M->>M: 署名・aud・exp の確認、送り元の確認（L1）
  alt 交換したトークンがない・切れた
    M->>A: POST /oauth2/token（token-exchange）
    A-->>M: 取り出し用トークン（30〜60 秒）＋ authorization_details（上限に丸めたもの）＋ 使ってよい送り元
  end
  M->>M: ツールと引数が範囲内か（L1）、limits を DB ごとの上限に丸める
  alt 資格情報のキャッシュがない・切れた
    M->>A: GET /api/v3/secrets（種類 db:postgres、属性 host/port/database/user で選ぶ）
    A-->>M: ユーザー名・パスワード・版・キャッシュしてよい秒数
  end
  M->>D: EXPLAIN（推定スキャン行数・コスト）
  alt 範囲外
    M->>R: 記録（deny と理由）
    M-->>S: isError（理由・retryable=false・hint）
  else 範囲内
    M->>D: BEGIN READ ONLY / SET LOCAL timeout / SELECT（行数上限、application_name=grant_id）
    D-->>M: 結果
    M->>M: 結果ストアに保存（grant_id に紐付け）
    M->>R: 記録（クエリ本文・列名・行数）
    M-->>S: handle・要約・プレビュー
  end
```

## 5. 資格情報の入れ替え

```mermaid
sequenceDiagram
  participant A as 認可サーバー
  participant D as 本番DB
  participant M as database-mcp
  A->>D: 預けた DB ユーザー自身で ALTER ROLE … PASSWORD（自分で自分を入れ替える）
  A->>A: 項目の版を更新
  Note over M: 張ってある接続はそのまま使える
  M->>D: 新しい接続（古いパスワード）
  D-->>M: 認証失敗
  M->>A: 取り出し直し（キャッシュを使わない、1 回だけ。L2）
  A-->>M: 新しい版
  M->>D: 新しい接続。古い版のプールは使い終わったら閉じる
```

## 6. 使える操作の変更

```mermaid
sequenceDiagram
  participant P as AI 基盤
  participant A as 認可サーバー
  participant M as database-mcp
  participant S as agent
  P->>A: 許可の使える操作を変更
  A->>M: 知らせ（grant_id・event_id だけ）
  M->>M: event_id で重複を捨てる（L1）
  M->>A: GET /api/v3/grants/{grant_id}
  A-->>M: 状態・期限・版・使える操作
  M-->>S: notifications/tools/list_changed
  S->>M: tools/list
  M-->>S: 新しい一覧（変更点は次のツール結果にも一言添える）
```

## 7. 許可の終了と後片付け

```mermaid
sequenceDiagram
  participant P as AI 基盤
  participant A as 認可サーバー
  participant M as database-mcp
  participant D as 本番DB / 作業用DB
  P->>A: 打ち切り（POST /oauth2/revoke など）
  A->>M: 知らせ（grant_id・event_id）
  M->>A: GET /api/v3/grants/{grant_id}
  A-->>M: 終わっている
  M->>D: 実行中クエリの取り消し、作業用 DB の破棄
  M->>M: 結果ハンドルの削除
  Note over M: 知らせを取りこぼした場合
  M->>M: 定期掃除：期限を過ぎた許可の資源を列挙
  M->>A: GET /api/v3/grants/{grant_id}
  A-->>M: 終わっている / 延長済み
  M->>D: 終わっているものだけ破棄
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
  M->>M: 範囲確認（scratch.profiles）
  M->>A: GET /api/v3/secrets（database-mcp を動かすチームの項目。自身のトークンで。使い方 ②）
  M->>W: CREATE ROLE / CREATE DATABASE scratch_<grant_id>
  M-->>S: 作成済み
  S->>M: scratch_copy(sales-db:analyst, SELECT …, target)
  M->>P: EXPLAIN → 範囲内なら COPY (SELECT …) TO STDOUT
  M->>W: COPY target FROM STDIN（行数・容量の上限内）
  M-->>S: コピー件数
```

## 9. dev アダプタでの同じ流れ

コアの開発と試験では、認可サーバーの代わりに dev アダプタを使う（[08 §3](08-core-and-boundaries.md)）。

| 流れ | dev アダプタでは |
|---|---|
| 登録 | しない |
| 一時トークンと交換 | 設定ファイルの許可（`grant_id`・ツール・`limits`・DB）を、固定のトークンに対応付ける |
| 資格情報 | 環境変数かローカルファイル |
| 知らせ・状態 | CLI かテストから終了・変更を起こす |
| 記録 | ローカルの JSON Lines |
