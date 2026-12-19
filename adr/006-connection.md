# ADR-006: 接続 ― DB と役割、資格情報

## Status
Accepted（2026-12）

## Context

agent には、プロジェクトごとに要る DB を使わせる。同じ DB でも、目的（販売の分析、経理の集計など）によって、実行させたいクエリ（使える表・列・関数）が違う。それを決めるのは DB ユーザーの権限（GRANT）である。

DB の資格情報は agent に渡さない。資格情報は秘密の保管サービス（auth ADR-016）に預け、database-mcp が取り出す。

## Decision

### 1. 接続 ＝ DB ＋ 役割

- **接続**は、DB と役割の組とし、ID は `<DB の ID>:<役割の ID>`（例：`sales-db:analyst`）にする。
- **役割**は、1 つの DB ユーザーに対応する。どのクエリを実行できるかの正は、その DB ユーザーの権限である。役割の違いは DB ユーザーの違いとして表す。
- DB ユーザーは読み取り専用にし、プロジェクトごと・役割ごとに分ける（漏れたときの影響を絞る）。
- agent に見せない表・列は、その DB ユーザーに権限を与えないことで決める（プロジェクトの責任）。

### 2. どこに何を置くか

| 置き場所 | 持つもの |
|---|---|
| database-mcp の設定（正） | DB（ID、エンジン、ホスト・ポート・データベース）。DB ごとの役割（ID、DB ユーザー名、説明、負荷の上限） |
| 認可サーバー（API の登録） | 接続の ID の一覧（ADR-005 の 3）。渡す側は許可の `connections` で選ぶ |
| 秘密の保管サービス | 役割ごとの DB ユーザーのパスワード。space（渡す側）のグループの項目 |
| DB | 役割ごとの DB ユーザーの権限（プロジェクトの責任） |

```yaml
databases:
  - id: sales-db
    engine: postgres                 # postgres | sqlserver
    host: replica.sales.internal     # 参照は読み取りレプリカを勧める
    port: 5432
    database: sales
    roles:
      - id: analyst
        db_user: agent_sales_analyst
        description: 販売データの分析。顧客の連絡先列は権限なし
      - id: finance
        db_user: agent_sales_finance
        description: 売上の集計。大きな表の走査を許す
        limits_max: { max_estimated_rows_scanned: 100_000_000 }
limits_max:                          # 全体の上限。役割の limits_max で上書きできる
  max_rows_returned: 10000
  max_bytes_returned: 5MB
  statement_timeout: 30s
  max_estimated_rows_scanned: 10_000_000
  max_concurrency: 2
```

- 役割を足すときは、DB ユーザーを作って権限を付け（プロジェクト）、database-mcp の設定に役割を足し（登録し直しで認可サーバーに伝わる）、space のグループに項目を預ける。
- 渡す側が DB ユーザー名を直接指定する形は取らない。役割ごとの説明と上限を持てないため。

### 3. 資格情報の取り出し

- 項目の種類は `db:postgres`（SQL Server は `db:sqlserver`。認可サーバーに足してもらう）。属性はホスト・ポート・データベース・ユーザー名、秘密の欄はパスワード。使い方は ①（仲介）。
- 交換したトークンで、渡した側の分として取り出す（`sub`＝space、`act`＝database-mcp）。
- 項目の ID は持たず、**条件で選ぶ**：種類と、ホスト・ポート・データベース・**ユーザー名**が一致する項目をちょうど 1 つ選ぶ。0 件・2 件以上なら `OUT_OF_SCOPE`（ADR-004）にし、理由を添える。
- 返る「キャッシュしてよい秒数」を超えて持たない。下流で認証に失敗したら、一度だけ取り直す（L2）。
- 入れ替え（ローテーション）は、預けた DB ユーザーが自分のパスワードを自分で変える（auth ADR-016 の 9）。DB の管理者の資格情報は預けない。

コンテキストの外には、次のポートで見せる。L2 の形は auth アダプタの中で翻訳する。

```ts
interface CredentialProvider {
  get(ctx: AccessContext, connection: ConnectionId): Promise<DbCredential>;  // 版とキャッシュの秒数つき
  invalidate(ctx: AccessContext, connection: ConnectionId, version: string): void;
}
```

### 4. 接続プール

- プールは、接続と資格情報の版ごとに持つ。新しい版が出たら新しいプールで張り、古いプールは使い終わったら閉じる。
- 同時に実行する数は、許可ごとと全体で絞る。

## 未決事項

- 条件で選ぶ取り出し（ユーザー名まで含めて 1 件に絞る）を、認可サーバー側と確かめる。

## Consequences

### Positive
- 何を実行できるかを DB の権限に任せられ、database-mcp がデータの中身で判定せずに済む。
- 役割ごとに負荷の上限を変えられる（集計用の役割だけ大きな走査を許す等）。

### Negative
- 役割を足すたびに database-mcp の設定を変え、登録し直す。
