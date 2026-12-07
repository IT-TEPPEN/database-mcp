# database-mcp 設計ドキュメント

AI agent（初期は Claude Agent SDK / Claude Code）が、MCP 経由で安全にデータベースを参照・解析するためのサーバー。

| 文書 | 内容 |
|---|---|
| [design/00-overview.md](design/00-overview.md) | 目的・優先順位・前提・全体構成・用語 |
| [design/01-shared-contract.md](design/01-shared-contract.md) | **境界 MCP 共通の取り決め**（認可サーバーとのインターフェース、トークン、交換 API、イベント、記録、エラー規約）。gitlab-mcp と共有する |
| [design/02-database-mcp.md](design/02-database-mcp.md) | database-mcp 本体の設計（ツール、クエリ評価パイプライン、結果ハンドル、作業用 DB） |
| [design/03-semantic-layer.md](design/03-semantic-layer.md) | 意味付け（オントロジー・用語集）と接続先の事前調査 |
| [design/04-threat-model.md](design/04-threat-model.md) | 脅威モデル（範囲の外に出ること・示せなくなること）と対策 |
| [design/05-tech-stack.md](design/05-tech-stack.md) | 言語・ライブラリ選定とサプライチェーン対策 |
| [design/06-roadmap.md](design/06-roadmap.md) | フェーズ計画と未決事項 |
| [design/07-communication.md](design/07-communication.md) | コンポーネント間の通信設計（シーケンス図） |

## 優先順位（合意済み）

1. **安全であること** — 渡した範囲の外に出られないこと（範囲の中では agent に自由に攻めさせる）。DB の資格情報は agent に渡さない。agent はセッションごとの一時トークンだけを持ち、各 MCP が認可サーバーで交換する。コンテキスト圧迫も考慮する。
2. **複数 DB 対応と意味付け** — PostgreSQL 必須、SQL Server は可能な限り、他は順次。MCP 側でオントロジー的な意味付けを持つ。
3. **作業用 DB** — 参照が主。必要に応じて本番と同じ方言の作業用 DB を払い出し、データをコピーして自由にクエリを試せるようにする。
