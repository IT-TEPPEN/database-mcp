# 08. コアと境界（認可サーバーの変更に引きずられない作り）

認可サーバー（IT-TEPPEN/auth）は別スレッドで並行して作っている。認可の口・形はまだ変わりうるので、
database-mcp は **認可に関わる部分をポート（自前の小さなインターフェース）の外に押し出し、コアをそれに依存させない**。

## 1. database-mcp のコア

database-mcp にしかない価値、つまり認可サーバーや L1 ライブラリが肩代わりしない部分をコアとする。

| # | コア | 中身 | 設計書 |
|---|---|---|---|
| C1 | **クエリの安全な実行** | 静的解析、実行計画（EXPLAIN / SHOWPLAN）による負荷の判定、読み取り専用トランザクション・タイムアウト・行数上限、シャドーモード、取り消し | [02 §4](02-database-mcp.md) |
| C2 | **コンテキストに優しい結果** | 結果ハンドル、要約・プレビュー・プロファイル、ページング、トークン予算 | [02 §3.2・§5](02-database-mcp.md) |
| C3 | **意味付けと探索** | 段階的なスキーマ開示、オントロジー・用語集、接続先の事前調査、下書き生成 | [03](03-semantic-layer.md) |
| C4 | **作業用 DB** | 払い出し・コピー・任意 SQL・破棄 | [02 §6](02-database-mcp.md) |
| C5 | **DB アダプタ** | PostgreSQL（必須）、SQL Server、以降順次。方言差（解析・実行計画・統計の取り方）を吸収 | [02](02-database-mcp.md)、[03 §4](03-semantic-layer.md) |
| C6 | **記録の中身** | クエリ本文・列名・行数など、DB 固有の記録項目を作る | [01 §6](01-shared-contract.md) |

コアでないもの（認可サーバーと L1・L2 ライブラリに任せる）:

- トークンの検証、交換、許可（grant）の状態と使える操作、送り元の確認
- `tools/list` の絞り込みと、呼び出しごとの再確認、`list_changed`
- 秘密（DB 資格情報）の取り出し・キャッシュ・取り直し
- 知らせ（Webhook）の受け口
- 認可まわりのエラーの共通形

## 2. ポート

コアは次のポートだけを知る。実装（アダプタ）は差し替えられる。

```ts
// 呼び出しごとの「誰が・何を許されているか」
interface AccessContext {
  grantId: string;                     // 記録の突き合わせ用（auth の grant_id = sid）
  requester: string;                   // 記録用
  allowedTools: ReadonlyMap<ToolName, ToolConstraints>;  // 上限に丸めた後の値
}

// 接続名から、今使ってよい DB 資格情報を得る（版付き）。認証失敗時は invalidate して取り直す
interface CredentialProvider {
  get(ctx: AccessContext, connection: ConnectionRef): Promise<DbCredential>;   // { engine, host, port, database, user, secret, version, cacheSeconds }
  invalidate(ctx: AccessContext, connection: ConnectionRef, version: string): void;
  getService(ref: ServiceCredentialRef): Promise<DbCredential>;              // 作業用 DB の管理用など、MCP 自身の資格情報
}

// 許可の終了・変更を知る（後片付けと一覧の更新のため）
interface GrantEvents {
  onEnded(handler: (grantId: string) => Promise<void>): void;
  onChanged(handler: (grantId: string) => Promise<void>): void;
  isActive(grantId: string): Promise<boolean>;    // 定期掃除の前の確認
}

// 記録の出し先（追記のみ）
interface RecordSink { append(record: AuditRecord): Promise<void>; }
```

ツールの実装は「`(ctx: AccessContext, args) => Result`」の素の関数にし、MCP SDK にも L1 にも直接依存させない。
MCP サーバーへの組み立て（ツールの登録・絞り込み）は、アダプタ側の薄い層で行う。

## 3. アダプタ

| アダプタ | 用途 | 実装 |
|---|---|---|
| **dev**（先に作る） | ローカル開発、結合試験、Claude Code からの試用 | 設定ファイル（YAML）で許可ツール・制約・接続を固定。資格情報は環境変数かローカルファイル。イベントは CLI / テストから発火。記録はファイル（JSON Lines） |
| **auth**（認可サーバーの公開の区切り 1 のあと） | 本番 | L1（`@teppen/token-grant-receiver`・`@teppen/token-grant-mcp`）と L2（`@teppen/secrets-client`）で、ポートを実装する |

依存の向き:

```
tools / core（C1〜C6） ──→ ports ←── adapters/dev
                                  ←── adapters/auth ──→ L1・L2（IT-TEPPEN/auth の clients/）
```

- コアのテストは dev アダプタ（またはテスト用の偽物）だけで完結させる。
- auth アダプタだけが L1・L2 の版に追従する。認可サーバー側の変更の影響は、このアダプタの中に閉じる。

## 4. 認可サーバーに先に渡しておくもの（コアから決まる）

コアの設計から決まり、認可サーバー側の作り（列 E・V）の確かめに使えるもの。実装を待たずに、文書で渡す。

1. database-mcp の **`authorization_details` の `type` と JSON Schema の案**（[01 §3](01-shared-contract.md)）。ADR-010 の 1.3「受け付ける操作の形」の、受け手側の具体例になる。
2. **DB 資格情報の種類**：`db:postgres`（V9 にある）に加え、`db:sqlserver` が要る。
3. **送り元の確認**：受け手が「トークンを使ってよい送り元」を確かめるには、サンドボックスの送信元 IP が database-mcp まで届く必要がある（ALB の `X-Forwarded-For` をどこまで信じるか）。
4. **L1 への要望**：ツールの実装を素の関数のまま組み込める形（ハンドラーを渡すだけで、絞り込みと再確認は L1 が行う）。
