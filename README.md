# Backlog Document for your agents

**Backlog Document** と Backlog の MCP サーバーを、AI エージェントの記憶装置として使うためのプロンプトとテンプレートです。
MCP サーバーは、公式の [backlog-mcp-server](https://github.com/nulab/backlog-mcp-server) と、自作の Remote MCP Server [backlog-remote-mcp-server](https://github.com/midnight480/backlog-remote-mcp-server) のどちらでも使えます。
Claude、Claude Code、ChatGPT などのエージェントが、同じ Backlog Document を **共通の記憶装置** として読み書きできるようにします。

## 使い方

1. Backlog の MCP サーバーをエージェントに接続する

   | | 公式 [backlog-mcp-server](https://github.com/nulab/backlog-mcp-server) | 自作 [backlog-remote-mcp-server](https://github.com/midnight480/backlog-remote-mcp-server) |
   |---|---|---|
   | 動かし方 | ローカルで `npx` 実行（デプロイ不要） | Cloudflare / AWS / Google Cloud / Azure にデプロイ |
   | Document の更新（タイトル・絵文字・本文） | あり（v0.24.0 以降） | あり |
   | Document の添付・タグ・削除・キーワード検索 | なし | あり |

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
3. エージェントの案内に従って、Guide の作成、カスタムインストラクションの貼り付け、日次ルーチンの登録（任意）を行う。日次ルーチンはクラウドで動くため、ローカルの MCP サーバーだけを使っている場合は作れません。

## ファイル構成

| ファイル | 役割 |
|---|---|
| `prompts/setup.md` | エージェント向けのセットアップ手順 |
| `templates/agent-operating-guide.md` | エージェントが最初に読むガイド |
| `templates/memory.md` | 記憶 1 件あたりの形式 |
| `templates/custom-instructions.md` | 各エージェントに貼る指示 |
| `prompts/daily-routine.md` | 日次の保存と新版チェック |
| `prompts/enable-update-api.md` | append-only で使ってきた環境を update モードへ切り替える手順 |

## Backlog Document の制約と、その対処

| 必要なこと | Backlog Document の現状 | このリポジトリでの対処 |
|---|---|---|
| 記憶を更新する | 2026-11-30 に更新 API が公開された。タイトル・絵文字の更新と本文の更新は別の API で、本文は **全体を置き換える**（Markdown）。ゲストは使えない | **update モード**: 最新 rev を読み、編集した全文で本文を置き換え、タイトルの `r<N>` と属性ブロックの `rev` を上げる。更新ツールがない環境（古い MCP サーバー、ゲスト）では **append-only**: 新しい rev を追加し、`supersedes` で前の rev を指す |
| 記憶を削除する | API はあるが **管理者だけ** が使える。公式 MCP にはツールがない（自作にはある） | 忘却は本文を空にした `status: forgotten` の墓標で表す（update モードではその場で書き換える）。古い rev は画面から削除してもらう |
| 状態を後から変更する | タグの追加・削除の API はある。公式 MCP にはツールがない（自作にはある） | タグツールが追加されたら `latest` / `superseded` / `forgotten` を付け替える（最新版の判定はタイトルの `r<N>` を正とする） |
| 本人だけが読める場所に置く | Document はプロジェクトのメンバー全員が読める | 本人だけがメンバーの個人プロジェクトを推奨する。チームプロジェクトを使う場合は同意を得る |
| 本文の Markdown を読み書きする | 読み直すと Pandoc 形式に正規化される（見出しの `{#ID}`、`\_` などのエスケープ）。山かっこ（`<key>`）は HTML として扱われ画面で消える | 正規化された形のまま編集して送る。山かっこを含む語はコード表記にする |
| 種類や状態などの属性を持たせる | 階層つきのドキュメントだけ | 本文の先頭に置いた属性ブロック（```` ```yaml ```` のコードブロック）をプロパティの代わりにし、親ドキュメントをフォルダとして使う。`---` で囲む front matter は Markdown の区切り線と見出しとして表示されるので使わない |
| 記憶を検索する | 一覧 API に `keyword` はある（タイトルと本文の両方が対象）が、作成から検索に出てくるまで数秒〜十数秒かかる。公式 MCP の `get_documents` からは渡せない（自作からは渡せる） | タイトルの規則（`[種別] <key> r<N>`）を索引にし、最新 rev はツリー取得で判定する。`keyword` は候補探しにだけ使う |
| スキルを保存する | なし（添付ファイルの追加 API は 2026-11-30 に公開。公式 MCP にはツールがない） | `Skills` 配下に、1 スキル = 1 親ドキュメント + 補足ファイルの子 として保存する。テキストでない補足ファイルは、添付ツールがあれば親ドキュメントに添付する |
| 手順のバージョンを管理する | なし | Guide の `setup_version` と日次ルーチンでバージョンを確認する |

## 書き込みモードの切り替え

この仕組みは **毎セッション、ツール一覧を見て書き込みモードを判定** します。Document の更新 API は 2026-11-30 に公開され、公式の backlog-mcp-server では v0.24.0 から `update_document`（タイトル・絵文字）と `update_document_content`（本文の置き換え）が使えます。

1. MCP サーバーを更新ツールの入った版にする
   - 公式: 設定が `backlog-mcp-server@latest` なら、エージェントを再起動する。npx が古い版をキャッシュしている場合は `backlog-mcp-server@0.24.0` 以降を指定する
   - 自作: `update_document` / `update_document_content`（と `add_document_attachment`）を含む版をデプロイする
2. エージェントが自動で update モードになり、最新 rev をその場で更新するようになる（新しい rev のドキュメントは作らなくなる）
3. append-only で使ってきた環境では、日次ルーチンが「更新 API が使えるようになりました」と報告するので、`prompts/enable-update-api.md` を実行して Guide を切り替え、必要なら古い rev を整理する

タイトルと属性ブロックの形式は両方のモードで共通なので、データの移行は必要ありません。ゲストユーザーは更新 API を使えないため、ツールがあっても更新に失敗します。その場合は append-only のまま使います。

同じ考え方で、添付、タグの追加・削除、ドキュメントの削除、一覧の `keyword` も、MCP ツールがあれば自動的に使われます。自作サーバーにはすでにあるので、つないだ時点で使われます（API の仕様: https://developer.nulab.com/ja/docs/backlog/api/2/update-document-content/ ほか）。

## バージョン

`prompts/setup.md` の front matter にある `version` がセットアップのバージョンです。変更したら、このバージョンを上げてください。日次ルーチンが Guide の `setup_version` と比べて差分を報告します。

## ライセンス

[MIT](LICENSE)
