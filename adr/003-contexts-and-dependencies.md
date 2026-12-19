# ADR-003: コンテキストの分け方と依存の向き

## Status
Accepted（2026-12）

## Context

- 認可サーバー（IT-TEPPEN/auth）は並行して作っており、口と形はまだ変わりうる。その変更に database-mcp の中身が引きずられないようにしたい。
- database-mcp には、認可・資格情報のような「他所の決まりに従うだけ」の部分と、クエリの安全な実行や結果の返し方のような「database-mcp にしかない価値」の部分がある。混ぜると、前者の変更が後者に及ぶ。
- DDD で進める。責務の境目をコンテキストとして先に決め、コードの置き場所と依存の向きをそれに合わせる。

## Decision

### 1. コンテキスト

| コンテキスト | 責務 | 種類 | 決めた ADR |
|---|---|---|---|
| **query** | クエリの安全な実行（解析・実行計画・負荷の判定・実行の制御） | 中核 | 007 |
| **result** | 結果をサーバー側に持ち、コンテキストに優しい形で返す | 中核 | 008 |
| **catalog** | 意味付け（オントロジー・用語集）と探索、接続先の事前調査 | 中核 | 009 |
| **scratch** | 作業用 DB の払い出し・コピー・任意 SQL・破棄 | 中核 | 010 |
| **connection** | DB と役割の設定、資格情報、接続プール | 支援 | 006 |
| **record** | 記録の形と出し先 | 支援 | 011 |
| **access** | 許可（誰が・何を・いつまで）を知る。認可サーバーの決まりに従う | 汎用（外に任せる） | 005 |

- 中核は database-mcp にしかない価値。ここに力をかける。
- access と connection の資格情報は、認可サーバーとそのライブラリ（L1・L2）に任せ、database-mcp では**翻訳するだけ**にする（腐敗防止層）。
- DB の方言（PostgreSQL・SQL Server …）の違いは、方言を使う各コンテキストの `infra` が持つ。方言だけを集めたコンテキストは作らない（解析・実行計画・事前調査・複製で、知りたいことが違うため）。

### 2. コンテキストどうしの関係

```
              access ──(許可が終わった・変わった)──→ query・result・scratch
                │
                ▼ AccessContext（呼び出しごとの許可）
  catalog ──→ connection ←── query ──→ result
                ▲              ▲
                └── scratch ───┘ （コピーの読み取りは query の判定を通す）

  すべて ──→ record（記録を出す）
```

- access は、認可サーバーに**従う**（Conformist）。認可サーバーの形は auth アダプタの中で `AccessContext` に翻訳する。
- connection は、秘密の保管サービスに従う。L2 の形は auth アダプタの中で `DbCredential` に翻訳する。
- record は記録を受け取るだけで、ほかのコンテキストを知らない。

### 3. コードの置き方

```
src/
├── main.ts              組み立て（composition root）。コンテキストどうしをつなぐのはここだけ
├── kernel/              共有する小さな型（GrantId、ConnectionId、ToolName、ToolError）。振る舞いは持たない
├── contexts/
│   └── <ctx>/
│       ├── domain/      値・規則（外の入出力なし）
│       ├── app/         ユースケース。外に要るもののポート（インターフェース）
│       ├── infra/       ポートの実装（DB の方言、ファイル、L1・L2）
│       └── tools/       MCP ツールの入り口。`(ctx: AccessContext, args) => Result` の素の関数
└── mcp/                 MCP サーバーの組み立て（ツールの登録・出し分け）
```

- 1 つのコンテキストの中は、要る層だけを作る（例：record に `tools/` はない）。
- access の `infra` に **dev アダプタ**（設定ファイルで許可を固定）と **auth アダプタ**（L1・L2）を置く。dev を先に作り、中核の開発と試験は dev だけで完結させる。
- ツールの関数は MCP SDK にも L1 にも依存させない。出し分け（`tools/list` の絞り込み、呼び出しごとの確かめ直し）は `mcp/` が行う。

### 4. 依存のルール

1. 層の向きは `tools → app → domain`、`infra → app・domain`。`domain` は何にも依存しない。
2. コンテキストは、ほかのコンテキストを直接 import しない。要るものは自分の `app` にポートとして書き、`main.ts` でつなぐ。
3. `kernel` はどこからでも使ってよい。`kernel` は何にも依存しない。
4. 外のライブラリ（`pg`・`tedious`・L1・L2・MCP SDK）は `infra` と `mcp/` だけが import する。

このルールは文書ではなく**テストで守る**（import を調べる vitest のテスト。依存を増やさない）。

## Consequences

### Positive
- 認可サーバーの変更は access・connection の auth アダプタに閉じる。中核のテストは認可サーバーなしで通る。
- コンテキストごとに 1 つの ADR があり、責務の置き場所に迷わない。

### Negative
- コンテキストをまたぐ呼び出しは、ポートと組み立ての分だけコードが増える。
