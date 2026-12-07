# 01. 境界 MCP 共通の取り決め

gitlab-mcp・database-mcp・今後の境界 MCP がすべて従う取り決め。認可サーバー（並行開発中）とのインターフェースでもある。
コードではなく **仕様と適合テスト** を共通資産とする（各 MCP の実装言語は自由）。新しい境界 MCP は、この取り決めを満たせばそのまま並べられる。

> 状態: 案（v0.2）。GitLab 側設計書 v3（Dec 7）と整合。認可サーバー側の整理資料と突き合わせて確定する。

## 0. 目的と立場

目的は、agent に社内ルールを意識させずに、**渡した範囲の中で自由に攻めさせること**。防ぐための仕組みではない。

- 守るべき線は agent の外に置く。届く先はネットワークの境界で絞り、使えるツールと操作の範囲は認可サーバーが決める。
- どのツールをどこまで使わせるかは **利用者側が決める**。この仕組みはその範囲を守らせるだけで、承認やデータの中身による拒否はしない。
- MCP をまたぐデータの流れ（DB の結果を commit して push する等）も制御しない。どれも社内の仕組みの中にとどまる。
- その代わり、**何をしたかを記録し、求めに応じて示せる** ようにする（§6）。

## 1. 役割分担

| 担い手 | 決めること・責任 |
|---|---|
| 利用者（agent に指示する人） | どのツールをどこまで使わせるか。agent に何をさせるか。その結果 |
| プロジェクト | 下流側の設定と権限（GitLab の保護ブランチや CI 変数、**DB 側の権限**＝agent 用 DB ユーザーに何を GRANT するか） |
| 認可サーバー | セッション発行・失効、MCP ごとのトークン発行、交換（可否判定）、ツールと引数の範囲の保持、下流資格情報の保管・ローテーション、イベント通知、発行・判定・交換の記録 |
| 境界 MCP | トークン検証と交換、範囲外ツールの非表示と **呼び出しごとの再確認**、認可サーバーが返した範囲の中での **ドメイン固有の判断**（例: git の ref 判定、DB のクエリ評価）、記録の出力 |
| オーケストレーター | セッションの作成・延長・打ち切り、トークンの注入、**agent の実行記録の保存** |

原則: **権限の知識は認可サーバーに集める。** MCP はドメインのメタデータがないと判断できないことだけを判断する。

### 1.1 下流を守る操作の安全性は各 MCP の役割

下流（GitLab、DB など）に過大な負荷をかけない、壊さないといった **操作の安全性の確保は、各 MCP の役割** とする。
認可サーバーは「どのツールをどこまで使えるか」を決め、各 MCP は「そのツールを下流にとって安全な形で提供する」ことを引き受ける。

| MCP | 安全性の確保の例 |
|---|---|
| gitlab-mcp | 一覧系 API のページ制御（件数上限・ページング）、負荷のかかる検索方式のツールは提供しない |
| database-mcp | SELECT の実行計画を事前に確認し、大規模データの走査を範囲外とする。利用者が決めたパラメータ（返す行数・スキャン行数・タイムアウト等）で実行を制御する |

パラメータの値は利用者側が決める。MCP は既定値と、下流を守るための上限（プロジェクトが設定）を持ち、
セッションごとの値は交換結果の `constraints` で受け取る（上限を超える値は上限に丸める）。

## 2. トークン

### 2.1 発行単位

- 1 agent に 1 セッション（`sid`）。
- セッションに対し、**利用を許可した MCP ごとに 1 つ**、宛先（`aud`）を限定したトークンを発行する。
- トークンは MCP 設定ごとの `headers` で渡す。Agent SDK の `mcpServers` は MCP 設定ごとに `headers` を指定できるので、オーケストレーターがそれぞれのトークンを直接入れればよい。
- `.mcp.json` を使う場合も `headers` 内の `${VAR}` は展開されるため、MCP ごとに別の環境変数（`DB_MCP_TOKEN`, `GITLAB_MCP_TOKEN`）で注入できる。

```jsonc
// .mcp.json の例（Agent SDK の mcpServers も同じ形で、値を直接入れられる）
{
  "mcpServers": {
    "database": { "type": "http", "url": "https://database-mcp.dmz.internal/mcp",
                  "headers": { "Authorization": "Bearer ${DB_MCP_TOKEN}" } },
    "gitlab":   { "type": "http", "url": "https://gitlab-mcp.dmz.internal/mcp",
                  "headers": { "Authorization": "Bearer ${GITLAB_MCP_TOKEN}" } }
  }
}
```

### 2.2 なぜ MCP ごとに分けるか

同じベアラートークンを全 MCP に送ると、どれか 1 つの MCP（侵害・ログ誤出力・依存汚染）から漏れたトークンが他の MCP でもそのまま使える。
MCP 仕様（RFC 8707 Resource Indicators）も宛先の限定を求めている。宛先を分ければ、漏れても影響はその MCP の範囲に留まる。

### 2.3 形式（案）

- 署名付き JWT（認可サーバーの JWKS で検証）。クレーム: `iss`, `aud`, `sid`, `jti`, `exp`, `iat`。
- 権限の中身は **トークンに入れない**（途中変更・失効を反映するため）。権限は交換で取得する。
- MCP は受信時に署名・`aud`・`exp` をローカルで確認し、明らかに不正なものは交換せずに拒否する。
- 最終的な有効性は交換で判断する。
- **有効期限（`exp`）はセッションの上限（延長できる最大時刻）に合わせる（案）**。Agent SDK の `headers` は起動時に固定されるため、途中でトークンを差し替えない前提にする。延長は認可サーバー側のセッション期限を延ばすだけで、トークンの再発行は不要。実際の有効性（終了・打ち切り・期限）は交換で判断する。

## 3. 交換 API

RFC 8693（Token Exchange）に寄せる。**呼べるのはクライアント登録済みの境界 MCP だけ**（mTLS のクライアント証明書で識別）。

```http
POST /oauth/token-exchange
(mTLS: client = database-mcp)

{
  "grant_type": "urn:ietf:params:oauth:grant-type:token-exchange",
  "subject_token": "<DB_MCP_TOKEN>",
  "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
  "audience": "database-mcp",
  "resource": "project:sales-analytics",   // 任意。MCP 固有のリソース表現
  "op": "query"                             // 任意。操作単位の判定が要るとき
}
```

```jsonc
// 200 OK
{
  "allow": true,
  "session": { "sid": "s_abc", "requester": "user:yamada", "agent": "agent:analyst",
               "expires_at": "2026-12-07T13:00:00Z" },
  "tools": [                                  // 使えるツールと引数の範囲
    { "name": "query_run", "constraints": { "connections": ["prod-pg"], "max_rows_returned": 10000,
                                            "max_estimated_rows_scanned": 10000000, "statement_timeout": "30s" } },
    { "name": "scratch_copy", "constraints": { "profiles": ["pg-same-dialect"] } }
  ],
  "credentials": [                            // 下流の資格情報（MCP 固有）
    { "ref": "prod-pg", "kind": "postgres", "version": "2026-12-01", "secret": { "...": "..." } }
  ],
  "constraints": { },                         // MCP 固有の追加制約（gitlab なら branch_prefix など）
  "cache_ttl": 60
}
```

規則:

1. 認可サーバーは `subject_token.aud` と **呼び出し元 MCP の登録 audience** が一致することを確認する。別の MCP 宛てのトークンは交換できない。
2. 交換結果は MCP 側で `cache_ttl` 秒（30〜60 秒）までキャッシュしてよい。**すべての操作に同じ扱いを適用する**（操作の種類で毎回交換に切り替えることはしない）。失効や範囲の変更はイベントで届く（§4）。
3. 下流資格情報は MCP のメモリ内だけで扱い、記録・エラー・ツール結果に出さない。
4. 受け取ったトークンは下流へ素通ししない（MCP 仕様のトークンパススルー禁止）。

## 4. イベント通知（認可サーバー → 各 MCP）

セッションが終わったときに各 MCP が後片付けを始められるよう、また問い合わせが MCP の数とセッション数に比例して増えないよう、
変化は認可サーバーから、そのセッションで交換実績のある MCP へイベントで知らせる。**MCP が定期的に問い合わせることはしない。**

| イベント | MCP 側の動作（database-mcp の例） |
|---|---|
| `session.revoked` / `session.ended` | キャッシュ破棄、実行中クエリの取り消し、結果ハンドル削除、作業用 DB 破棄 |
| `session.tools_changed` | キャッシュ破棄、`notifications/tools/list_changed` を送る |

- 配送: 各 MCP の受信口（§8 の登録で伝える）へ mTLS + 署名付き Webhook。複数台構成では共有バスで各台に配る。
- 配送の性質: 少なくとも 1 回（重複あり）。各イベントに `event_id` と `sid`、セッション状態の版（`session_version`）を付け、MCP は `event_id` で重複を捨て、古い版は無視する。
- 取りこぼし対策: 各 MCP は判定キャッシュの TTL と、セッション期限による定期掃除を併用する。

### 4.1 セッション状態の照会（MCP → 認可サーバー）

定期掃除で作業用 DB などを消す前に、MCP はセッションが本当に終わったかを認可サーバーに確かめる（延長されたセッションの資源を誤って消さないため）。

```http
GET /sessions/{sid}/status   (mTLS: 呼び出し元 MCP)
→ { "sid": "s_abc", "state": "active | ended | revoked", "expires_at": "…", "session_version": 7 }
```

呼べるのは、そのセッションで交換実績のある MCP だけ。返すのは状態と期限だけで、権限の中身は返さない。

## 5. ツール一覧の出し分け

- `tools/list` は交換結果の `tools` に含まれるものだけ返す。応答の `cacheScope` は `private`（MCP 仕様 2026-07-28）。
- 一覧から隠すだけでは制限にならないため、`tools/call` のたびに範囲を再確認する。
- 引数の範囲（`constraints`）も呼び出しごとに検査する。
- `session.tools_changed` を受けたら `notifications/tools/list_changed` を送り、変わった内容は次のツール結果に一言添える。
- MCP の状態（結果ハンドル等）は MCP 接続ではなく `sid` に紐付ける（2026-07-28 版で接続単位のセッションがなくなったため）。

## 6. 記録

### 6.1 共通形式

全 MCP が同じ形式で出力し、`sid` と `audit_id` で認可サーバーの記録と突き合わせる。

```jsonc
{
  "ts": "2026-12-07T09:00:00.123Z",
  "audit_id": "a_123",
  "sid": "s_abc", "jti": "t_xyz",
  "requester": "user:yamada", "agent": "agent:analyst",
  "mcp": "database-mcp", "tool": "query_run", "op": "query",
  "resource": "prod-pg",
  "decision": "allow",                 // allow | deny | shadow_deny
  "reason": null,
  "detail": {                          // MCP 固有
    "query": "SELECT order_date, sum(amount) FROM orders GROUP BY 1",
    "columns": ["order_date", "sum"], "rows": 365,
    "est_rows_scanned": 5200000, "bytes": 812000
  },
  "duration_ms": 431, "outcome": "ok"  // ok | error | cancelled
}
```

MCP 固有の `detail`:

| MCP | 残すもの |
|---|---|
| gitlab-mcp | ref old→new、commit SHA、サイズ、LFS の oid、MR の ID |
| database-mcp | **クエリ本文**、返した列名、行数、推定スキャン行数、バイト数、作業用 DB の操作 |

### 6.2 何を残すか

- 境界 MCP の **すべての操作**。許可したものも拒否したものも残す。
- **agent の実行記録**。サンドボックスの中の操作（bash の実行やファイル編集）は境界 MCP から見えないため、オーケストレーターが Agent SDK のやりとり（指示、ツール呼び出しと結果）を `sid` 付きで保存する。境界 MCP の記録と `sid` で突き合わせれば一連の流れを追える。
- 残さないもの: トークン・資格情報と、境界 MCP が取り出した **データそのもの**。
- agent の実行記録には、agent が受け取ったツール結果（DB のプレビューなど）も入る。そのため閲覧できる人は絞る。

### 6.3 保存先

- 境界 MCP とオーケストレーターからは **追記しかできない** 場所に置く（例: 別アカウントの S3 で Object Lock）。
- 保存期間と閲覧権限は別途決める。

## 7. エラー規約

範囲の外の操作や回復できない失敗は、理由と「再試行しても回復しない」ことを添えて返す。agent が理由を読んですぐ別の道を探せるようにするためである。

| 場面 | 返し方 |
|---|---|
| ツールの失敗・範囲外ツールの呼び出し・範囲外の操作 | ツール結果のエラー（`isError: true`）。HTTP 401 は返さない |
| トークン無効・失効 | 同上。理由と「再試行しても回復しない」ことを明記 |
| 回復可能な失敗（タイムアウト等） | `isError: true` に `retryable: true` と、どう変えれば通るかのヒント |

エラー本文の形（構造化部分は `structuredContent`、人が読む部分はテキスト）:

```jsonc
{ "code": "OUT_OF_RANGE", "reason": "推定スキャン行数 4.2 億行が上限 1,000 万行を超えています",
  "retryable": false, "hint": "WHERE 句で order_date を絞るか、作業用 DB に集計済みデータをコピーしてください" }
```

## 8. 境界 MCP の登録（マニフェスト）

認可サーバーは、MCP ごとのツール名・制約の形・リソースを知らないと範囲を決められない。
MCP を追加するたびに認可サーバーを改修しなくて済むよう、**各 MCP が自分の定義を認可サーバーに登録する**。

```http
PUT /mcp-registrations/{audience}   (mTLS: client = database-mcp)
```

```jsonc
{
  "audience": "database-mcp",
  "manifest_version": "2026-12-08.1",
  "event_endpoint": "https://database-mcp.dmz.internal/events",
  "tools": [
    { "name": "query_run",
      "constraints_schema": {                       // JSON Schema。範囲を決める画面・API はこれから作る
        "connections": { "type": "array", "items": { "$ref": "#/resources/connection" } },
        "max_rows_returned": { "type": "integer", "maximum": 100000, "default": 10000 },
        "max_estimated_rows_scanned": { "type": "integer", "maximum": 100000000, "default": 10000000 },
        "statement_timeout": { "type": "string", "default": "30s" } } },
    { "name": "scratch_copy", "constraints_schema": { "profiles": { "type": "array" } } }
  ],
  "resources": {                                     // MCP 側が正。認可サーバーは ID だけ参照する
    "connection": [ { "id": "prod-pg", "project": "sales-analytics", "description": "販売DB（レプリカ）" } ],
    "scratch_profile": [ { "id": "pg-same-dialect", "project": "sales-analytics" } ]
  },
  "service_credentials": ["scratch-pg-admin"]        // MCP 自身が動くために要る資格情報（§9.2）
}
```

規則:

1. マニフェストは **できることの宣言** であり、権限ではない。どのセッションに何を許すかは、利用者が認可サーバー上で決める。
2. `constraints_schema` の `maximum` は、下流を守るために MCP（プロジェクト設定）が持つ上限。認可サーバーはこれを超える値を設定させない（MCP 側でも上限に丸める）。
3. **リソースの実体（接続先のホスト等）は MCP 側の設定が正**。認可サーバーは ID だけを持ち、二重管理しない。
4. 起動時・設定変更時に登録し直す。消えたツール・リソースを参照するセッションの範囲は、交換時に除外する。
5. GitLab 側のプロジェクト（`gitlab:group/proj`）と database-mcp のプロジェクト（`project:sales-analytics`）は、別のリソースとして扱う。セッション発行時に、MCP ごとに使えるリソースを指定する。

## 9. 下流資格情報の管理

### 9.1 セッションに紐づく資格情報（agent 用）

- 交換結果の `credentials` に **版（`version`）** を含める。MCP は版ごとに接続プールを持つ。
- 下流で認証に失敗したら、キャッシュを使わずに **一度だけ交換し直す**。新しい版なら接続を張り替える。それでも失敗したら回復しないエラーとして返す（gitlab-mcp の PrAT と同じ扱い）。
- ローテーションは認可サーバーが行う。DB の場合、agent 用ユーザーのパスワード変更には DB 側の権限が要るため、**agent 用ロールだけを変更できる専用のローテーション用アカウント**（PostgreSQL 16 以降なら対象ロールへの ADMIN OPTION のみ）を認可サーバーが持つ（案）。
- PostgreSQL は 1 ロールに 1 パスワードのため、変更直後は古いパスワードで新しい接続を張れない（張ってある接続は使える）。上記の取り直しで追従する。失敗の瞬間も避けたい場合は、2 つのユーザーを交互に使う方式にする。

### 9.2 MCP 自身が動くための資格情報（セッションに紐づかない）

- 例: database-mcp が作業用インスタンスで DB とロールを作るための管理用資格情報。
- 「鍵は認可サーバーが預かる」原則に合わせ、**認可サーバーで保管し、MCP 自身のクライアント認証（mTLS）で取得する**（案）。セッショントークンの交換とは別の口にする。

```http
POST /service-credentials   (mTLS: client = database-mcp)
{ "ref": "scratch-pg-admin" }
→ { "ref": "scratch-pg-admin", "kind": "postgres", "version": "…", "secret": { … }, "ttl": 3600 }
```

- 取得できるのは、マニフェスト登録時に宣言し、管理者が許可した `ref` だけ。
