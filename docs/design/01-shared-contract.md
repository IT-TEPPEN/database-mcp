# 01. 認可サーバーとの取り決め

database-mcp が認可サーバー（IT-TEPPEN/auth）とどうやりとりするか。**正は認可サーバー側の ADR**（015・016・010 の 1.3/2.1・020・024・025）と `docs/system-overview.md` であり、この文書は database-mcp の側から見た要約と、database-mcp 固有の中身（操作の形、資格情報の選び方、記録）を書く。
実装はポート（[08](08-core-and-boundaries.md)）の外の auth アダプタに閉じ、L1（`@teppen/token-grant-receiver`・`@teppen/token-grant-mcp`）と L2（`@teppen/secrets-client`）を使う。

> 状態: v0.3（2026-12-14）。認可サーバー側の ADR に合わせて書き直した。旧案との対応は §10。

## 0. 目的と立場

目的は、agent に社内ルールを意識させずに、**渡した範囲の中で自由に攻めさせること**。防ぐための仕組みではない（GitLab 側設計書 v3 以降と共通）。

- 範囲（使えるツールと制約）は **渡す側（AI 基盤の space）が決める**。認可サーバーはそれを守らせ、database-mcp は範囲の中で動く。
- 承認やデータの中身による拒否、MCP をまたぐデータの流れの制御はしない。
- 何をしたかを記録し、求めに応じて示せるようにする（§8）。

## 1. 役割（認可サーバーの言葉で）

| 役割（ADR） | この構成では | database-mcp との関係 |
|---|---|---|
| システム（渡す側） | AI 基盤の space（グループ＋システムユーザー） | 許可（grant）を作り、database-mcp 宛ての一時トークンを agent に渡す。DB の接続情報（資格情報）は space のグループの項目 |
| 受け手の API | **database-mcp** | 登録した API と、そのシステムユーザー（公開鍵と送り元の制限が必須。ADR-024 の 4） |
| 渡される先 | agent | 一時トークンだけを持つ。認証アプリには出てこない |
| 認証アプリ | 認可サーバー | 許可・交換・秘密の取り出し・知らせ |

### 1.1 下流を守る操作の安全性は database-mcp の役割

本番 DB に過大な負荷をかけない・壊さないことは database-mcp が引き受ける。SELECT の実行計画を事前に確かめて大規模データの走査を範囲外とし、渡す側が決めたパラメータ（§3 の `limits`）で実行を制御する。パラメータの上限は database-mcp の設定（DB ごと）が持ち、登録の JSON Schema の `maximum` として認可サーバーに伝える。

## 2. 一時トークン（ADR-015 の 3、ADR-020）

- 渡す側が `POST /oauth2/token`（client_credentials に `resource`＝database-mcp の識別子、`authorization_details`）で許可を作ると、一時トークンが出る。
- 中身は `sub`（渡す側）、`sid`（＝`grant_id`）、`aud`（database-mcp の識別子）だけ。**使える操作は入らない。**
- 期限は許可の上限（延長できる最大時刻）。延長でトークンは出し直さない。
- agent は Agent SDK の `mcpServers` の `headers`（`.mcp.json` なら `${DB_MCP_TOKEN}`）で database-mcp に送る。宛先が MCP ごとに分かれるので、漏れても他の MCP では使えない。

## 3. 交換と、database-mcp の操作の形（ADR-010 の 2.1、ADR-015 の 4）

- database-mcp は受け取った一時トークンを `POST /oauth2/token`（`grant_type=urn:ietf:params:oauth:grant-type:token-exchange`）で交換する。呼び出し元の確かめは、database-mcp のシステムユーザーの `private_key_jwt` と送り元の制限（mTLS は要るようになったら）。
- 交換したトークン（期限 30〜60 秒）の応答に、**許可の今の `authorization_details`**（上限に丸めたもの）と、**トークンを使ってよい送り元** が入る。database-mcp はこれを守らせる（L1 が行う）。
  - 呼び出し元（agent のサンドボックス）の送信元 IP を確かめるため、ALB の `X-Forwarded-For` を database-mcp まで正しく渡す。
- 交換したトークンは、秘密の取り出し（§4）に使う。

### 3.1 `authorization_details` の形（案。API の登録で認可サーバーに伝える）

```jsonc
{
  "type": "database-mcp:access",
  "tools": ["catalog_overview", "catalog_search", "describe_entity", "describe_table",
            "query_plan", "query_run", "result_fetch", "result_profile",
            "scratch_create", "scratch_copy", "scratch_exec", "scratch_drop"],
  "connections": ["sales-db:analyst"],    // 接続＝DB の ID と役割（§4.3）。§6 のリソース
  "limits": {
    "max_rows_returned": 10000,
    "max_bytes_returned": 5000000,
    "max_estimated_rows_scanned": 10000000,
    "statement_timeout_ms": 30000,
    "max_concurrency": 2
  },
  "scratch": { "profiles": ["pg-same-dialect"], "max_copy_rows": 1000000 }
}
```

- JSON Schema の `maximum` は DB ごとの上限の最大値。DB ごとの上限は database-mcp 側でも丸める。
- `tools` の欄の名前と形は、L1（`@teppen/token-grant-mcp`）が決める共通欄に合わせる。

## 4. DB 資格情報（ADR-016）

### 4.1 agent が使う DB の資格情報（渡す側の分）

- 接続情報一式は、**渡す側（space）のグループの項目** として、種類 `db:postgres`（SQL Server は `db:sqlserver`。認可サーバーに追加を依頼する）で預ける。属性はホスト・ポート・データベース・ユーザー名、秘密の欄はパスワード。使い方は ①（仲介）。
- database-mcp は、交換したトークンで `/api/v3/secrets` から **渡した側の分として** 取り出す（`sub`＝space、`act`＝database-mcp）。
- 項目の ID は持たず、**条件で選ぶ取り出し** を使う：種類と、接続（§4.3）に対応する属性 **ホスト・ポート・データベース・ユーザー名** が一致する項目を 1 つだけ選ぶ。0 件・2 件以上なら、理由付きで範囲外のエラーにする。
- 同じ DB に役割の違う DB ユーザー（例：販売の分析用、経理の集計用）を預けてよい。どれを使うかは、ユーザー名まで一致させて選ぶ。
- 返る「キャッシュしてよい秒数」を超えて持たない。下流で認証に失敗したら一度だけ取り直す（L2 が行う）。
- **ローテーション**：預けた DB ユーザーが自分のパスワードを自分で変える（ADR-016 の 9。PostgreSQL の `ALTER ROLE`）。DB の管理者の資格情報は預けない。変更直後に古いパスワードで新しい接続が失敗したら、上の取り直しで追従する。
- agent に見せない表・列は、この DB ユーザーに権限を与えないことで決める（space・プロジェクト側の責任）。

### 4.2 database-mcp 自身が使う資格情報

- 例：作業用 DB インスタンスで DB とロールを作るための管理用資格情報。
- database-mcp を動かすチームのグループの項目として預け、database-mcp のシステムユーザー（`secrets:read`）で取り出す（使い方 ②）。一時トークンは使わない。

### 4.3 データベースの識別

| 置き場所 | 持つもの |
|---|---|
**接続 ＝ DB ＋ 役割（DB ユーザー）** とする。どのクエリを実行できるか（どの表・列・関数を使えるか）は DB ユーザーの権限で決まるので、役割の違いは DB ユーザーの違いとして表す。

| 置き場所 | 持つもの |
|---|---|
| database-mcp の設定（正） | DB の ID（例：`sales-db`）、エンジン、ホスト・ポート・データベース、オントロジーの場所、作業用 DB のプロファイル。DB ごとの **役割** の一覧（役割の ID、対応する DB ユーザー名、役割ごとの上限（`limits` の最大）、説明） |
| 認可サーバー（API の登録） | 接続の ID の一覧（`<DB の ID>:<役割の ID>`。リソース）。渡す側は `connections` で選ぶ。1 つの許可に複数の接続を入れてよい |
| space のグループの項目 | 役割ごとの DB ユーザーのパスワード（属性にホスト・ポート・データベース・ユーザー名） |
| DB | 役割ごとの DB ユーザーの権限（GRANT）。どの表・列・関数を使えるかの正（プロジェクトの責任） |

- オントロジーは「DB そのもの」に付き、どの役割・どの space から使っても同じものを使う。ただし探索ツールは、**その役割の DB ユーザーが権限を持つ表・列だけ** を見せる（権限は DB に問い合わせる。PostgreSQL なら `has_table_privilege`・`has_column_privilege`）。agent が使えない表を探して時間を使わないため。
- 負荷の上限は役割ごとに持てる（例：集計用の役割は、スキャン行数の上限を大きくする）。
- ツールは接続を引数に取る（例：`query_run(connection: "sales-db:analyst", sql)`）。許可にない接続は範囲外。
- 役割を足すときは、DB ユーザーを作って権限を付け（プロジェクト）、database-mcp の設定に役割を足し（登録し直しで認可サーバーに伝わる）、space のグループに項目を預ける。

## 5. 知らせと状態の問い合わせ（ADR-015 の 5）

- 許可の打ち切り・期限切れ・使える操作の変更は、交換の実績がある受け手に Webhook で届く。**中身はなく**（`grant_id` と `event_id` だけ）、**署名もない**。
- database-mcp（L1）は `event_id` で重複を捨て、`GET /api/v3/grants/{grant_id}` で今の状態を取り直す。偽の知らせが大量に来たときは問い合わせの間隔を絞る。
- 状態が「終わった」なら、実行中のクエリの取り消し、結果ハンドルの削除、作業用 DB の破棄を行う。使える操作が変わったなら `list_changed` を送る。
- 定期掃除で作業用 DB を消す前にも、同じ問い合わせで終わったことを確かめる（延長された許可の資源を消さないため）。

## 6. API の登録（ADR-010 の 1.3、ADR-025）

database-mcp は認可サーバーに「受け手の API」として登録する（受け手にするには管理者権限を持つユーザーの承認が要る）。

| 項目 | database-mcp の値 |
|---|---|
| 識別子（`aud`） | `https://database-mcp.<dmz のドメイン>`（登録後は変えられない） |
| スコープ | 未定（一時トークンの宛先としてだけ使うなら最小限） |
| 受け付ける操作の形 | §3.1 の `type` と JSON Schema、上限 |
| リソースの ID の一覧 | 設定にある接続（`<DB の ID>:<役割の ID>`。§4.3）と作業用 DB のプロファイル |
| 知らせの先 | `https://database-mcp.<dmz のドメイン>/grant-events` |

- 起動時と設定変更時に、database-mcp 自身のシステムユーザーで登録し直す（L1 が行う）。登録は「できることの宣言」で、許可ではない。
- database-mcp のシステムユーザーは、鍵を人に渡さない登録（ADR-024 の 2）で作る。

## 7. ツール一覧の出し分け（L1 の MCP 部品）

- `tools/list` は許可の `tools` にあるものだけを返し、`tools/call` のたびに確かめ直す。使える操作が変わったら `notifications/tools/list_changed` を送る。
- database-mcp のツールは、この絞り込みを前提に、許可された範囲の中だけを扱う。
- 状態（結果ハンドル、作業用 DB）は MCP の接続ではなく `grant_id` に紐付ける。

## 8. 記録

- 認可サーバーは、許可の作成・延長・変更・打ち切りと、交換・取り出しの判断を自分の監査ログに残す。**受け手の中の操作の記録は認可サーバーには置かない**（ADR-015 の 6）。
- database-mcp は自分の操作をすべて（許可・拒否とも）記録し、追記しかできない保存先（例：別アカウントの S3 + Object Lock）に置く。突き合わせには `grant_id` を使う。DB 側のログとは、接続の `application_name` に入れた `grant_id` で突き合わせる。

```jsonc
{
  "ts": "2026-12-07T09:00:00.123Z", "record_id": "r_123",
  "grant_id": "g_abc", "requester": "systemuser:space-sales",
  "mcp": "database-mcp", "tool": "query_run", "connection": "sales-db:analyst", "db_user": "agent_sales_analyst",
  "decision": "allow",                 // allow | deny | shadow_deny
  "reason": null,
  "detail": { "query": "SELECT order_date, sum(amount) FROM orders GROUP BY 1",
              "columns": ["order_date", "sum"], "rows": 365,
              "est_rows_scanned": 5200000, "bytes": 812000, "secret_version": "3" },
  "duration_ms": 431, "outcome": "ok"  // ok | error | cancelled
}
```

- 残さないもの：トークン、資格情報、取り出したデータそのもの。
- agent の実行記録（Agent SDK のやりとり）は、渡す側（AI 基盤）が `grant_id` 付きで保存する。

## 9. エラー

- ツールの失敗・範囲外の操作は、ツール結果のエラー（`isError: true`）で返し、HTTP 401 は返さない。
- 本文は `code`・`reason`・`retryable`・`hint`。回復しないものは `retryable: false` と明記し、回復できるものはどう変えれば通るかを添える。
- 認可まわりのエラー（`/api/v3` の RFC 9457、`/oauth2` の RFC 6749）は、L1 が共通の形に直したものをそのまま使う。

```jsonc
{ "code": "OUT_OF_RANGE", "reason": "推定スキャン行数 4.2 億行が上限 1,000 万行を超えています",
  "retryable": false, "hint": "WHERE 句で order_date を絞るか、作業用 DB に集計済みデータをコピーしてください" }
```

## 10. 旧案（v0.2・GitLab 側設計書 v4）との対応

| 旧案 | 認可サーバーの決定 |
|---|---|
| セッション（`sid`）をオーケストレーターが `POST /sessions` で作る | 許可（grant）を渡す側のシステムユーザーが `POST /oauth2/token` で作る。`sid` は `grant_id` |
| 交換の応答に `tools`・`credentials`・`constraints` | 交換の応答は取り出し用のトークンと `authorization_details`。資格情報は秘密の取り出しで別に取る |
| 呼び出し元の確かめは mTLS | `private_key_jwt` と送り元の制限。mTLS は要るようになったら |
| イベントに種類・`session_version`・署名 | 中身なし・署名なし。`grant_id` と `event_id` だけで、受け手が状態を取り直す |
| `GET /sessions/{sid}/status` | `GET /api/v3/grants/{grant_id}` |
| `PUT /mcp-registrations`（マニフェスト） | API の登録（ADR-010 の 1.3・ADR-025）に、操作の形・リソース・知らせの先を持たせる |
| `POST /service-credentials` | MCP を動かすチームのグループの項目を `secrets:read` で取り出す（使い方 ②） |
| 認可サーバーがローテーション用アカウントで DB のパスワードを変える | 預けた DB ユーザーが自分で変える。管理者の資格情報は預けない |
| トークンの期限をセッションの上限に合わせる（案） | 同じ（決定） |
| MCP ごとに宛先を限定したトークン | 同じ（`resource` で受け手を指定） |
