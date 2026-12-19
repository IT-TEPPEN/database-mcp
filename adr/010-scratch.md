# ADR-010: 作業用 DB

## Status
Accepted（2026-12。インスタンスの置き場所は関門 G-W で決める）

## Context

参照が主だが、agent がデータをコピーして加工し、いろいろなクエリを試せると、より自由に動ける。本番 DB では書き込みも重いクエリも許せない。主な使い方は、**本番と同じ方言での検証**で、次が分析（DuckDB）。どれだけのデータを使うかはプロジェクトしだいなので、上限を設けてよい。

## Decision

### 1. 方針

- 作業用 DB は**許可ごと**に払い出し、**本番とは別のインスタンス**に置く。
- 人がプロファイル（エンジン・インスタンス・TTL・容量・コピーの行数）を定義し、agent はプロファイルを選ぶだけ。渡す側は、許可の `scratch`（ADR-005 の 2）で使えるプロファイルとコピーの上限を決める。
- サンドボックスから作業用 DB への経路は持たせない。ツールからだけ操作する。

```yaml
scratch_profiles:
  - id: pg-same-dialect
    engine: postgres
    instance: scratch-pg
    ttl: 4h
    max_size: 5GB
    max_copy_rows: 1_000_000
```

### 2. PostgreSQL

| 項目 | やり方 |
|---|---|
| 払い出し | 作業用インスタンスに `CREATE DATABASE scratch_<grant_id>`。許可ごとのロール（スーパーユーザーでない。パスワードは database-mcp だけが持つ）を所有者にする |
| 定義の複製 | コピーする表の定義を、元の DB のカタログから作る（列・型・制約・インデックス） |
| データの複製 | 元の DB で `COPY (SELECT …) TO STDOUT`、作業用 DB に `COPY FROM STDIN`（database-mcp が中継）。元の DB の読み取りは、接続の DB ユーザーの権限の範囲で、**query の ①〜③（ADR-007）を通す** |
| 制限 | `dblink`・`postgres_fdw` などの拡張を使わせない。`COPY … PROGRAM` 不可。インスタンスから外への通信なし。容量を見張り、超えたら書き込みを止める |
| 破棄 | `scratch_drop`、許可の終了（ADR-005 の 4）、定期掃除（消す前に `isActive` で確かめる） |

- 作業用インスタンスでロールと DB を作る管理用の資格情報は、database-mcp を動かすチームのグループの項目として預け、database-mcp のシステムユーザー（`secrets:read`）で取り出す（auth ADR-016 の使い方 ②）。一時トークンは使わない。

### 3. あとで足すもの

- SQL Server：払い出しとデータの複製（BulkLoad）はできるが、定義の複製（DDL の生成）の手間が大きいので、PostgreSQL の運用を見てから決める。
- DuckDB：分析用。許可ごとのファイルとして作る。DB をまたぐ結合もここで行う。

### 4. ツール

| ツール | 中身 |
|---|---|
| `scratch_create(profile)` | 作業用 DB を払い出す |
| `scratch_copy(source_connection, sql, target_table)` | 接続から作業用 DB にコピーする（行数・容量の上限の中） |
| `scratch_exec(sql, budget?)` | 作業用 DB で任意の SQL（DDL・DML 可）。結果は ADR-008 の形 |
| `scratch_drop()` | 作業用 DB を破棄する |

## 未決事項

- 作業用インスタンスの置き場所（RDS か、ECS 上のコンテナか）。関門 G-W。

## Consequences

### Positive
- agent は本番に触れずに、書き込みや重いクエリを試せる。

### Negative
- コピーしたデータは許可の終わりまで残る。破棄の取りこぼしを定期掃除で拾う。
