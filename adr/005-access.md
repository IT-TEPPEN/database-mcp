# ADR-005: 許可 ― 認可サーバーの受け手になる

## Status
Accepted（2026-12）

## Context

agent は、渡す側（AI 基盤の space）から許可ごとの一時トークンだけを受け取り、境界 MCP を呼ぶ。database-mcp は、そのトークンから「誰が・何を・いつまで許されているか」を知る必要がある。

認可サーバー（IT-TEPPEN/auth）は、この流れを汎用の仕組みとして決めている（auth ADR-015：一時トークンの発行と交換、ADR-010 の 1.3・2.1、ADR-024：システムユーザーの鍵、ADR-025：API の登録）。database-mcp はその「受け手の API」になる。仕組みは auth の ADR が正で、ここでは database-mcp に固有のことだけを決める。

## Decision

### 1. 認可サーバーの決まりに従い、翻訳だけをする

- 一時トークンの確かめ、交換、送り元の確かめ、`tools/list` の出し分けと呼び出しごとの確かめ直し、`list_changed`、知らせの受け口と重複の除去は、**L1（`@teppen/token-grant-receiver`・`@teppen/token-grant-mcp`）に任せる**。
- access の auth アダプタは、交換の結果を次の `AccessContext` に翻訳する。ほかのコンテキストは、認可サーバーの形を知らない。

```ts
interface AccessContext {
  grantId: GrantId;                  // auth の grant_id（一時トークンの sid）
  requester: string;                 // 渡した側（記録用）
  scope: GrantScope;                 // 下の 2 を database-mcp の設定の上限に丸めたもの
}
```

### 2. 許可の範囲（`authorization_details` の形）

database-mcp の許可の範囲を、次の `type` と JSON Schema で認可サーバーに登録する。渡す側はこの形で許可を作る。

```jsonc
{
  "type": "database-mcp:access",
  "tools": ["catalog_overview", "query_run", "..."],   // 使ってよいツール（ADR-004 の持ち主ごとの一覧から）
  "connections": ["sales-db:analyst"],                  // 使ってよい接続（ADR-006）
  "limits": {                                           // 負荷の上限（ADR-007）
    "max_rows_returned": 10000, "max_bytes_returned": 5000000,
    "max_estimated_rows_scanned": 10000000, "statement_timeout_ms": 30000, "max_concurrency": 2
  },
  "scratch": { "profiles": ["pg-same-dialect"], "max_copy_rows": 1000000 }   // 作業用 DB（ADR-010）
}
```

- 各欄の意味は、持ち主のコンテキストの ADR が決める。ここは形だけを持つ。
- JSON Schema の `maximum` は、database-mcp の設定にある上限の最大値にする。許可の値は、接続ごとの上限（ADR-006）にさらに丸める。
- `tools` の欄の名前と形は、L1 が決める共通の欄に合わせる。

### 3. API の登録

| 項目 | 値 |
|---|---|
| 識別子（`aud`） | `https://database-mcp.<dmz のドメイン>`（登録後は変えられない） |
| 受け付ける操作の形 | 上の 2 |
| リソースの ID の一覧 | 設定にある接続の ID（ADR-006）と、作業用 DB のプロファイル（ADR-010） |
| 知らせの先 | `https://database-mcp.<dmz のドメイン>/grant-events` |

- 起動時と設定を変えたときに、database-mcp 自身のシステムユーザーで登録し直す（L1）。
- 呼び出し元の確かめは `private_key_jwt` と送り元の制限（auth ADR-024）。システムユーザーは鍵を人に渡さない登録で作る。
- サンドボックスの送信元 IP を確かめられるよう、ALB の `X-Forwarded-For` を database-mcp まで正しく渡す。
- `list_changed` を送るために MCP の長いストリームを保つので、ALB のアイドルタイムアウトをそれに合わせる。

### 4. 許可が終わった・変わったとき

access は、許可が終わった・変わったことを、ほかのコンテキストに知らせる（`GrantEvents`）。

```ts
interface GrantEvents {
  onEnded(handler: (grantId: GrantId) => Promise<void>): void;
  onChanged(handler: (grantId: GrantId) => Promise<void>): void;
  isActive(grantId: GrantId): Promise<boolean>;   // 定期掃除で消す前に確かめる（延長された許可の資源を消さない）
}
```

受け取った側が何をするか（取り消し・削除・破棄）は、各コンテキストの ADR が決める。

### 5. dev アダプタ

認可サーバーなしで中核を作り、試すために、dev アダプタを置く。

| 流れ | dev アダプタでは |
|---|---|
| 一時トークンと交換 | 設定ファイルの許可（`grant_id` と上の 2 の範囲）を、固定のトークンに対応付ける |
| 登録 | しない |
| 知らせ | CLI かテストから起こす |

## 未決事項

- API の登録で持つスコープ。一時トークンの宛先としてだけ使うなら最小限でよい（認可サーバー側と確かめる）。

## Consequences

### Positive
- 認可サーバーの口と形が変わっても、直すのは auth アダプタだけ。
- 許可の範囲の形が database-mcp の登録で決まるので、渡す側はほかの MCP と同じ手順で許可を作れる。

### Negative
- 交換したトークンの期限（30〜60 秒）と知らせの取りこぼしが重なると、範囲の変更の反映が遅れる。
