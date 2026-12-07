# 01. 境界 MCP 共通の取り決め

gitlab-mcp・database-mcp・今後の境界 MCP がすべて従う取り決め。認可サーバー（並行開発中）とのインターフェースでもある。
コードではなく **仕様と適合テスト** を共通資産とする（各 MCP の実装言語は自由）。

> 状態: 案（v0.1）。認可サーバー側の整理資料と突き合わせて確定する。

## 1. 役割分担

| 主体 | 責務 |
|---|---|
| 認可サーバー | セッション発行・失効、MCP ごとのトークン発行、交換（可否判定）、ツールと引数の範囲の指定、下流資格情報の保管・ローテーション、**セッション横断のデータフロー制御**、イベント通知、発行・判定・交換の監査 |
| 境界 MCP | トークン検証と交換、範囲外ツールの非表示と **呼び出しごとの再確認**、認可サーバーが返した範囲内での **ドメイン固有の追加判定**（例: git の ref 判定、DB のクエリ評価）、データフローの報告、監査ログ出力 |
| オーケストレーター | セッションの作成・延長・打ち切り、トークンのサンドボックスへの注入 |

原則: **権限の知識は認可サーバーに集める。** MCP はドメインのメタデータがないと判断できないことだけを判断する。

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
- 権限情報は **トークンに入れない**（途中変更・失効を即時に反映するため）。権限は交換で取得する。
- MCP は受信時に署名・`aud`・`exp` をローカルで確認し、明らかに不正なものは交換せずに拒否する。
- 最終的な有効性は交換で判断する（失効を反映するため）。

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
    { "name": "query_run", "constraints": { "connections": ["prod-pg"], "max_rows": 10000 } },
    { "name": "scratch_copy", "constraints": { "profiles": ["pg-same-dialect"] } }
  ],
  "credentials": [                            // 下流の資格情報（MCP 固有）
    { "ref": "prod-pg", "kind": "postgres", "version": "2026-12-01", "secret": { "...": "..." } }
  ],
  "constraints": { },                         // MCP 固有の追加制約（gitlab なら branch_prefix など）
  "data_flow": { "labels": ["internal"], "egress": "allow" },
  "cache_ttl": 60
}
```

規則:

1. 認可サーバーは `subject_token.aud` と **呼び出し元 MCP の登録 audience** が一致することを確認する。別の MCP 宛てのトークンは交換できない。
2. 交換結果は MCP 側で `cache_ttl` 秒（30〜60 秒）までキャッシュしてよい。
3. ただし **外部への持ち出しになり得る操作**（git push、外部送信、作業用 DB へのコピーなど）は、キャッシュを使わず `op` 付きで毎回交換する（§5 のデータフロー制御を即時に効かせるため）。
4. 下流資格情報は MCP のメモリ内だけで扱い、ログ・エラー・ツール結果に出さない。
5. 受け取ったトークンは下流へ素通ししない（MCP 仕様のトークンパススルー禁止）。

## 4. イベント通知（認可サーバー → 各 MCP）

キャッシュ TTL 待ちだけでは、MCP 側の後片付け（実行中クエリの停止、作業用 DB の破棄など）の契機がない。
認可サーバーは、そのセッションで交換実績のある MCP に対してイベントを送る。

| イベント | MCP 側の動作（database-mcp の例） |
|---|---|
| `session.revoked` / `session.ended` | キャッシュ破棄、実行中クエリの取り消し、結果ハンドル削除、作業用 DB 破棄 |
| `session.tools_changed` | キャッシュ破棄、`notifications/tools/list_changed` を送る |
| `session.flow_changed` | キャッシュ破棄（データフロー制約が変わった） |

- 配送: 各 MCP の受信エンドポイントへ mTLS + 署名付き Webhook（複数台構成では共有バス経由で各台に配る）。
- 取りこぼし対策: MCP はキャッシュ TTL と、セッション期限に基づく定期掃除を併用する。イベントは「早く反映するための仕組み」で、唯一の手段にしない。

## 5. データフロー制御（MCP をまたぐ持ち出し対策）

### 問題

各 MCP は自分の範囲しか見えない。同じセッションで DB と git を使えると、
「DB の結果 → ファイル → commit → push → GitLab / CI runner」という持ち出し経路ができる。外部送信系の MCP が増えるほど経路も増える。
これを判断できるのはセッション全体を知る認可サーバーだけである。

### 仕組み

1. **報告**: データを返す MCP は、agent に返す前に、返すデータの分類ラベルを認可サーバーへ報告する（同期）。

   ```http
   POST /sessions/{sid}/flow-events   (mTLS)
   { "source": "database-mcp", "labels": ["confidential", "pii"],
     "resource": "prod-pg:public.customers", "rows": 120, "audit_id": "a_123" }
   ```

2. **状態**: 認可サーバーはセッションの「触れたデータの最高分類」を保持する（下がることはない）。
3. **判定**: 持ち出しになり得る操作の交換（§3 規則 3）で、セッションの状態とプロジェクトのポリシーを照合する。
4. **通知**: 状態が変わったら `session.flow_changed` を関係 MCP に送る。

### ポリシー（セッション発行時に決める）

| 設定 | 動作 |
|---|---|
| `separate` | DB 系と持ち出し系（git push 等）を同じセッションで許可しない |
| `label_gate` | 一定以上の分類に触れたら、持ち出し系操作を拒否または承認制にする（**既定案**） |
| `allow` | 制限しない（public データのみのプロジェクト向け） |

拒否時、gitlab-mcp は report-status で「このセッションは機密データに触れたため push できない（再試行しても回復しない）」と返す。

## 6. 監査ログ共通形式

全 MCP が同じ形式で出力し、`sid` と `audit_id` で認可サーバーの記録と突き合わせる。トークン・資格情報・生データは記録しない。

```jsonc
{
  "ts": "2026-12-07T09:00:00.123Z",
  "audit_id": "a_123",
  "sid": "s_abc", "jti": "t_xyz",
  "requester": "user:yamada", "agent": "agent:analyst",
  "mcp": "database-mcp", "tool": "query_run", "op": "query",
  "resource": "prod-pg",
  "decision": "allow",                 // allow | deny | needs_approval | shadow_deny
  "reason": null,
  "detail": {                          // MCP 固有（DB: クエリ指紋・推定/実行行数・触ったテーブル・ラベル）
    "query_fingerprint": "f3a9…", "relations": ["public.orders"],
    "est_rows": 5200, "rows": 5000, "bytes": 812000, "labels": ["internal"]
  },
  "duration_ms": 431, "outcome": "ok"  // ok | error | cancelled
}
```

## 7. エラー規約

| 場面 | 返し方 |
|---|---|
| ツールの失敗・範囲外ツールの呼び出し・ポリシー拒否 | ツール結果のエラー（`isError: true`）。HTTP 401 は返さない |
| トークン無効・失効 | 同上。理由と「再試行しても回復しない」ことを明記 |
| 回復可能な失敗（タイムアウト等） | `isError: true` に `retryable: true` と、どう変えれば通るかのヒント |

エラー本文の形（構造化部分は `structuredContent`、人が読む部分はテキスト）:

```jsonc
{ "code": "POLICY_DENIED", "reason": "推定スキャン行数 4.2 億行が上限 1,000 万行を超えています",
  "retryable": false, "hint": "WHERE 句で order_date を絞るか、作業用 DB に集計済みデータをコピーしてください" }
```

## 8. ツール一覧の出し分け

- `tools/list` は交換結果の `tools` に含まれるものだけ返す。応答の `cacheScope` は `private`（MCP 仕様 2026-07-28）。
- 一覧から隠すだけでは制限にならないため、`tools/call` のたびに範囲を再確認する。
- 引数の範囲（`constraints`）も呼び出しごとに検査する。
- 範囲が変わったら `notifications/tools/list_changed` を送り、変わった内容は次のツール結果に一言添える。
- MCP の状態（結果ハンドル等）は MCP 接続ではなく `sid` に紐付ける（2026-07-28 版で接続単位のセッションがなくなったため）。
