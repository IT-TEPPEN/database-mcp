# 05. 技術スタックとサプライチェーン対策

## 言語

**TypeScript（Node.js LTS）**。MCP の公式 SDK が最も手厚く保守されている言語であり、必要な DB 処理系も揃う。
Python の利点（多方言パーサ sqlglot）は、安全境界を DB の権限と実行計画に置く設計のため決定的ではない。

## 主要ライブラリ（2026-12 時点の調査）

| 用途 | 採用 | 理由・扱い |
|---|---|---|
| MCP | `@modelcontextprotocol/server`（公式 v2）＋公式 Node アダプタ | 公式リファレンス実装。仕様 2026-07-28 版対応。版を固定し、更新は試験を通してから |
| PostgreSQL ドライバ | `pg`（node-postgres） | 10 年以上の実績、事実上の標準 |
| PostgreSQL COPY | `pg-copy-streams` | node-postgres 系で広く使われる。作業用 DB のコピーで使用（フェーズ 3） |
| PostgreSQL パーサ | `libpg-query`（WASM） | Postgres 本体のパーサ。WASM でネイティブビルド・インストールスクリプト不要。保守体制が小さいため版固定・更新時レビュー |
| SQL Server ドライバ | `tedious` | Microsoft も開発参加するコミュニティ実装。メンテナ複数 |
| T-SQL パーサ | `node-sql-parser` | 個人主導のため **安全判定には使わない**。補助情報のみ |
| DuckDB | `@duckdb/node-api`（公式 Neo） | 後のフェーズ |
| 入力検証 | `zod` | MCP SDK の依存でもある |
| ログ | `pino` | 広く使われ保守も活発 |
| テスト | `vitest`、`testcontainers` | 実 DB（PG / SQL Server）での結合試験 |

採用基準: 公式または長期の実績、複数メンテナ、更新が継続、依存が少ない、インストールスクリプトがない。満たさないものは用途を限定し、その旨をここに明記する。

## サプライチェーン対策

2026 年は npm で大規模な乗っ取り（axios、TanStack、400 パッケージ超のワーム等）が続いたため、次を必須とする。

1. **pnpm 11** を使う。`minimumReleaseAge`（公開から 1 日未満の版を入れない）を有効にしておく
2. 依存のインストールスクリプトは原則禁止。必要なものだけ許可リストに入れる
3. 版は完全固定、lockfile をコミット。CI は `--frozen-lockfile`
4. 依存更新は Renovate 等で遅延を入れ、差分をレビューしてから取り込む
5. CI で OSV / Socket 等による脆弱性・不審パッケージのスキャン
6. 直接依存を最小にする。Web フレームワークは追加しない（MCP SDK の公式アダプタのみ）
7. provenance / Trusted Publishing は「侵害されていない保証」ではない前提で運用する
8. 本番イメージは最小構成（distroless 等）、ビルドと実行を分ける
