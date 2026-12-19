# ADR-011: 記録

## Status
Accepted（2026-12。保存期間と閲覧の権限は未決）

## Context

何をしたかを後で示せることは、database-mcp が引き受けること（ADR-001）の 1 つである。
認可サーバーは、許可の作成・延長・変更・打ち切りと、交換・取り出しの判断を自分の監査ログに残すが、**受け手の中の操作は残さない**（auth ADR-015 の 6）。

## Decision

### 1. 何を残すか

- database-mcp の操作を、**すべて**（許可・拒否・シャドー拒否とも）残す。事前調査のクエリも残す。
- 残すもの：許可（`grant_id`・渡した側）、ツール、接続と DB ユーザー名、判定と理由、クエリ本文、返した列名、行数、推定スキャン行数、バイト数、資格情報の版、かかった時間、結果。
- **残さないもの**：トークン、資格情報、取り出したデータそのもの。

```jsonc
{
  "ts": "2026-12-07T09:00:00.123Z", "record_id": "r_123",
  "grant_id": "g_abc", "requester": "systemuser:space-sales",
  "mcp": "database-mcp", "tool": "query_run",
  "connection": "sales-db:analyst", "db_user": "agent_sales_analyst",
  "decision": "allow",                 // allow | deny | shadow_deny
  "reason": null,
  "detail": { "query": "SELECT order_date, sum(amount) FROM orders GROUP BY 1",
              "columns": ["order_date", "sum"], "rows": 365,
              "est_rows_scanned": 5200000, "bytes": 812000, "secret_version": "3" },
  "duration_ms": 431, "outcome": "ok"  // ok | error | cancelled
}
```

### 2. どこに残すか

- 追記しかできない保存先（例：別アカウントの S3 と Object Lock）。database-mcp と AI 基盤には削除の権限を持たせない。
- 出し先はポートの外にする（`RecordSink`）。dev では JSON Lines のファイル。

### 3. 突き合わせ

- 認可サーバーの監査ログ、AI 基盤が残す agent の実行記録とは `grant_id` で突き合わせる。
- DB 側のログとは、接続に入れた `grant_id` で突き合わせる（ADR-007 の ④）。

## 未決事項

- 保存期間と閲覧の権限。agent の実行記録にはツールの結果（プレビュー）が入るので、閲覧の権限は絞る。gitlab-mcp 側と共通で決める。

## Consequences

### Positive
- 範囲の中で何が起きたかを、認可サーバー・agent・DB の記録とつないで示せる。

### Negative
- 記録の量が多くなる。保存期間で抑える。
