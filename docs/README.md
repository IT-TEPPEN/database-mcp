# database-mcp の文書

AI agent（初期は Claude Agent SDK / Claude Code）が、MCP 経由で安全にデータベースを参照・解析するためのサーバー。

## どこに何を書くか

| 置き場所 | 書くこと | 書かないこと |
|---|---|---|
| [`adr/`](../adr/) | **何を、なぜ決めたか**。1 つの ADR には 1 つの決定（1 つのコンテキストの責務か、1 つの横断の決まり）だけを書く | 順番・進み具合。ほかの ADR が決めたことの繰り返し（参照だけにする） |
| [system-overview.md](system-overview.md) | **今の形の地図**。外とのやりとり、コンテキストの分け方と責務、用語 | なぜそう決めたか（ADR へ） |
| [roadmap.md](roadmap.md) | **どの順番で作るか**。列と依存、認可サーバー側の合図、関門 | 何を・なぜ（ADR へ） |
| [threat-model.md](threat-model.md) | 守るものと脅威、どの ADR がそれを受け持つか | 対策の中身（ADR へ） |

- 文書と ADR が食い違ったら、ADR を正とし、文書を直す。
- 経緯（相談の途中で変えたこと）は書かず、PR に残す。
- コードが示せることは書かない。依存の向きは文書ではなくテストで守る（[ADR-003](../adr/003-contexts-and-dependencies.md)）。
- 認可サーバー（IT-TEPPEN/auth）が決めたことは繰り返さず、その ADR の番号で参照する（例：「auth ADR-015」）。

## ADR

| # | 決定 | 種類 |
|---|---|---|
| [001](../adr/001-purpose-and-stance.md) | 目的と立場（範囲の中で攻めさせる。防ぐことは目的ではない） | 横断 |
| [002](../adr/002-technology-and-supply-chain.md) | 言語・ライブラリとサプライチェーン対策 | 横断 |
| [003](../adr/003-contexts-and-dependencies.md) | コンテキストの分け方と依存の向き | 横断 |
| [004](../adr/004-tool-conventions.md) | ツールの共通の形（状態の持ち方、エラー） | 横断 |
| [005](../adr/005-access.md) | 許可：認可サーバーの受け手になる | access |
| [006](../adr/006-connection.md) | 接続：DB と役割、資格情報 | connection |
| [007](../adr/007-query.md) | クエリの安全な実行 | query |
| [008](../adr/008-result.md) | 結果の返し方 | result |
| [009](../adr/009-catalog.md) | 意味付けと探索 | catalog |
| [010](../adr/010-scratch.md) | 作業用 DB | scratch |
| [011](../adr/011-record.md) | 記録 | record |
