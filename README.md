# Backlog Document for your agents

**Backlog Document** と Backlog の MCP サーバーを、AI エージェントの記憶装置として使うためのプロンプトとテンプレートです。
MCP サーバーは、公式の [backlog-mcp-server](https://github.com/nulab/backlog-mcp-server) と、自作の Remote MCP Server [backlog-remote-mcp-server](https://github.com/midnight480/backlog-remote-mcp-server) のどちらでも使えます。
Claude、Claude Code、ChatGPT などのエージェントが、同じ Backlog Document を **共通の記憶装置** として読み書きできるようにします。

## 使い方

1. Backlog の MCP サーバーをエージェントに接続する

   | | 公式 [backlog-mcp-server](https://github.com/nulab/backlog-mcp-server) | 自作 [backlog-remote-mcp-server](https://github.com/midnight480/backlog-remote-mcp-server) |
   |---|---|---|
   | 動かし方 | ローカルで `npx` 実行（デプロイ不要） | Cloudflare / AWS / Google Cloud / Azure にデプロイ |
   | Document のタグ・削除・キーワード検索 | なし | あり |
   | 更新 API が公開されたら | 公式のリリースを待って `@latest` に更新 | 自分でツールを追加してデプロイ |

   公式を使う場合は、次のように設定します（`document` ツールセットを有効にする）。自作を使う場合は、そのリポジトリの README を参照してください。

   ```json
   {
     "mcpServers": {
       "backlog": {
         "command": "npx",
         "args": ["backlog-mcp-server@latest"],
         "env": {
           "BACKLOG_DOMAIN": "your-space.backlog.com",
           "BACKLOG_API_KEY": "your-api-key"
         }
       }
     }
   }
   ```

2. エージェントに `prompts/setup.md` を渡し、「これに沿ってセットアップして」と頼む。
3. エージェントの案内に従って、Guide の作成、カスタムインストラクションの貼り付け、日次ルーチンの登録（任意）を行う。

## ファイル構成

| ファイル | 役割 |
|---|---|
| `prompts/setup.md` | エージェント向けのセットアップ手順 |
| `templates/agent-operating-guide.md` | エージェントが最初に読むガイド |
| `templates/memory.md` | 記憶 1 件あたりの形式 |
| `templates/custom-instructions.md` | 各エージェントに貼る指示 |
| `prompts/daily-routine.md` | 日次の保存と新版チェック |
| `prompts/enable-update-api.md` | 更新 API 公開後に update モードへ切り替える手順 |

## Backlog Document の制約と、その対処

| 必要なこと | Backlog Document の現状 | このリポジトリでの対処 |
|---|---|---|
| 記憶を更新する | **更新 API がまだ公開されていない**（公式・自作どちらの MCP にも更新ツールはない） | **append-only**: 新しい rev を追加し、`supersedes` で前の rev を指す。タイトル `[mem] <key> r<N>` の N が最大のものを最新版とする |
| 記憶を削除する | API はあるが **管理者だけ** が使える。公式 MCP にはツールがない（自作にはある） | 忘却は `status: forgotten` の墓標で表す。古い rev は画面から削除してもらう |
| 状態を後から変更する | タグの追加・削除の API はある。公式 MCP にはツールがない（自作にはある） | タグツールが追加されたら `latest` / `superseded` / `forgotten` を付け替える（最新版の判定はタイトルの `r<N>` を正とする） |
| 本人だけが読める場所に置く | Document はプロジェクトのメンバー全員が読める | 本人だけがメンバーの個人プロジェクトを推奨する。チームプロジェクトを使う場合は同意を得る |
| 種類や状態などの属性を持たせる | 階層つきのドキュメントだけ | 本文の先頭に置いた属性ブロック（```` ```yaml ```` のコードブロック）をプロパティの代わりにし、親ドキュメントをフォルダとして使う。`---` で囲む front matter は Markdown の区切り線と見出しとして表示されるので使わない |
| 記憶を検索する | 一覧 API に `keyword` はある（タイトルと本文の両方が対象）が、作成から検索に出てくるまで数秒〜十数秒かかる。公式 MCP の `get_documents` からは渡せない（自作からは渡せる） | タイトルの規則（`[種別] <key> r<N>`）を索引にし、最新 rev はツリー取得で判定する。`keyword` は候補探しにだけ使う |
| スキルを保存する | なし | `Skills` 配下に、1 スキル = 1 親ドキュメント + 補足ファイルの子 として保存する |
| 手順のバージョンを管理する | なし | Guide の `setup_version` と日次ルーチンでバージョンを確認する |

## 更新 API が公開されたら

この仕組みは **毎セッション、ツール一覧を見て書き込みモードを判定** します。そのため、使っている MCP サーバーに更新ツールが入れば、次の手順で切り替わります。

1. MCP サーバーに更新ツールを入れる
   - 公式: 更新ツールを含む版のリリース後に、エージェントを再起動する（設定が `backlog-mcp-server@latest` の場合）
   - 自作: `update_document` ツールを追加してデプロイする
2. エージェントが自動で update モードになり、最新 rev をその場で更新するようになる（新しい rev は作らなくなる）
3. 日次ルーチンが「更新 API が使えるようになりました」と報告するので、`prompts/enable-update-api.md` を実行して Guide を切り替え、必要なら古い rev を整理する

タイトルと属性ブロックの形式は両方のモードで共通なので、データの移行は必要ありません。

同じ考え方で、タグの追加・削除、ドキュメントの削除、一覧の `keyword` も、MCP ツールがあれば自動的に使われます。自作サーバーにはすでにあるので、つないだ時点で使われます（API の仕様: https://developer.nulab.com/docs/backlog/api/2/get-document-list/ ほか）。

## バージョン

`prompts/setup.md` の front matter にある `version` がセットアップのバージョンです。変更したら、このバージョンを上げてください。日次ルーチンが Guide の `setup_version` と比べて差分を報告します。
