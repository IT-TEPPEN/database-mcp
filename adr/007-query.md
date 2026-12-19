# ADR-007: クエリの安全な実行

## Status
Accepted（2026-12。上限の既定値と、判定を効かせ始める時期は関門 G-Q で決める）

## Context

本番 DB に過大な負荷をかけない・壊さないことは、database-mcp の責任である（ADR-001）。
一方で、範囲の中では agent に自由にクエリを試させたい。データの中身で拒否はしない。

SQL の解析だけで安全を判定するのは危うい（方言、関数の副作用、パーサの抜け）。DB 自身はもっと確かなことを知っている（権限、実行計画）。

## Decision

### 1. 線の置き場所

- **書き込めないことの線は、DB ユーザーの権限（ADR-006）と読み取り専用トランザクション**に置く。静的解析は補助とする。
- **負荷の線は、DB の実行計画**に置く。
- 判定するのは「読み取りだけか」と「負荷が上限の中か」の 2 つ。どのデータを見るかでは判定しない。

### 2. 4 つの段

```
① 静的解析 → ② 実行計画 → ③ 負荷の判定 → ④ 実行
```

**① 静的解析**

| | PostgreSQL（`libpg-query`） | SQL Server |
|---|---|---|
| 文が 1 つだけ | 判定 | 複数バッチ・`GO` を文字列でも拒否 |
| 読み取りだけ | 最上位が `SelectStmt`。データを変える CTE を拒否 | 判定は DB の権限と ② に寄せる |
| 行ロック | `FOR UPDATE`・`FOR SHARE` を拒否 | — |
| 使えない関数・文 | `pg_sleep*`・`dblink*`・`lo_*`・`pg_read_*file`・`pg_ls_dir`・`set_config`・`pg_terminate_backend`・`pg_cancel_backend` など（許可リストへの移行も検討） | `EXEC`・`OPENROWSET`・`OPENQUERY`・`OPENDATASOURCE` |
| 触る表の抽出 | する（記録と見積もりの補助） | `node-sql-parser` で補助だけ。解析できなくても拒否しない |

違反は `NOT_ALLOWED_STATEMENT`（ADR-004）。

**② 実行計画**（実行はしない）

| | 方法 | 取り出すもの |
|---|---|---|
| PostgreSQL | `EXPLAIN (FORMAT JSON)`（ANALYZE なし） | 推定行数、総コスト、大きな表の Seq Scan |
| SQL Server | `SET SHOWPLAN_XML ON` | 推定行数、推定コスト、Table Scan |

**③ 負荷の判定**

- 上限は、許可の `limits`（ADR-005 の 2）を、接続の上限（ADR-006 の 2）に丸めた値。
- 結果は `allow`・`deny`（`OVER_LIMIT`。どう変えれば通るかを `hint` に）・`suggest`（同じ大きな表を何度も走査しているなら、作業用 DB へのコピーを勧める）。
- **シャドーモード**：はじめは `deny` を `shadow_deny` として記録するだけで実行させる。実データで上限を調整してから `enforce` に切り替える（設定 `limits_mode: shadow | enforce`）。

**④ 実行**

- PostgreSQL：`BEGIN READ ONLY` → `SET LOCAL statement_timeout・lock_timeout・idle_in_transaction_session_timeout` → カーソルで取り、行数・バイト数の上限で打ち切る。
- SQL Server：読み取り専用の DB ユーザー（`db_datareader` と要る `DENY`）、可用性グループがあれば `ApplicationIntent=ReadOnly`、`SET LOCK_TIMEOUT`、クエリのタイムアウト。
- DB 側のログと突き合わせられるよう、`grant_id` を入れる（PostgreSQL は `application_name`、SQL Server は `CONTEXT_INFO` など）。
- 結果は result（ADR-008）に渡す。
- 許可が終わったら（ADR-005 の 4）、実行中のクエリを取り消す（PostgreSQL は `pg_cancel_backend`、SQL Server は取り消し要求）。

### 3. 見張るもの

判定の内訳（`allow`・`deny`・`shadow_deny`・`suggest`）、上限を超えた理由、推定と実際（スキャン行数・時間）のずれ。関門 G-Q の材料にする。

### 4. ツール

| ツール | 中身 |
|---|---|
| `query_plan(connection, sql)` | ①〜③ だけを行い、推定行数・コスト・上限の中か・直し方を返す |
| `query_run(connection, sql, budget?)` | ①〜④。返し方は ADR-008 |

## Consequences

### Positive
- 解析の抜けがあっても、書き込みは DB の権限とトランザクションで止まる。
- agent は `query_plan` で先に確かめ、`hint` に沿って直せる。

### Negative
- 実行計画の推定は外れる。シャドーモードの記録で、推定と実際のずれを見て上限を調整し続ける。
