# ADR-002: 言語・ライブラリとサプライチェーン対策

## Status
Accepted（2026-12。調査は 2026-12 時点）

## Context

database-mcp は DB の資格情報を扱い、境界ゾーンに置かれる。依存パッケージが汚染されると、範囲の線そのものが破られる。2026 年は npm で大規模な乗っ取り（axios、TanStack、400 パッケージ超のワーム等）が続いた。

## Decision

### 1. 言語

**TypeScript（Node.js LTS）**。MCP の公式 SDK が最も手厚く保守されており、要る DB の処理系も揃う。
Python の利点（多方言のパーサ sqlglot）は、安全の線を DB の権限と実行計画に置く（ADR-007）ので決め手にならない。

### 2. ライブラリ

採用の基準：公式か長期の実績がある、メンテナが複数いる、更新が続いている、依存が少ない、インストールスクリプトがない。
満たさないものは用途を限り、そのことを下の表に書く。

| 用途 | 採用 | 扱い |
|---|---|---|
| MCP | `@modelcontextprotocol/server`（公式 v2）と公式 Node アダプタ | 版を固定し、試験を通してから上げる |
| PostgreSQL ドライバ | `pg` | 事実上の標準 |
| PostgreSQL の COPY | `pg-copy-streams` | 作業用 DB のコピーで使う |
| PostgreSQL のパーサ | `libpg-query`（WASM） | Postgres 本体のパーサ。ネイティブビルド不要。保守体制が小さいので、版を固定し更新時にレビュー |
| SQL Server ドライバ | `tedious` | Microsoft も開発に加わる。メンテナ複数 |
| T-SQL のパーサ | `node-sql-parser` | 個人主導。**安全の判定には使わない**。表の抽出など補助だけ |
| DuckDB | `@duckdb/node-api`（公式） | 後で使う |
| 入力の確かめ | `zod` | MCP SDK の依存でもある |
| ログ | `pino` | |
| テスト | `vitest`、`testcontainers` | 実 DB（PostgreSQL・SQL Server）での結合試験 |

### 3. サプライチェーン対策

1. **pnpm 11** を使い、`minimumReleaseAge`（公開から 1 日未満の版を入れない）を有効にする。
2. 依存のインストールスクリプトは原則禁止。要るものだけ許可リストに入れる。
3. 版は完全に固定し、lockfile をコミットする。CI は `--frozen-lockfile`。
4. 依存の更新は Renovate 等で遅らせ、差分を見てから取り込む。
5. CI で OSV・Socket 等により、脆弱性と不審なパッケージを調べる。
6. 直接の依存を最小にする。Web フレームワークは足さない（MCP SDK の公式アダプタだけ）。
7. provenance・Trusted Publishing は「侵害されていない保証」ではない前提で扱う。
8. 本番のイメージは最小構成（distroless 等）にし、ビルドと実行を分ける。

## Consequences

### Positive
- 汚染された版が入る機会を、公開直後の版を避けることと、インストールスクリプトの禁止で減らせる。

### Negative
- 新しい版の取り込みが遅れる。急ぎの脆弱性修正は、差分を見たうえで手で例外にする。
