# Claude Code のフック（任意）

フックはシェルコマンドを動かすだけで、Backlog の MCP ツールは呼べません。Backlog への書き込みはエージェント自身が行うので、フックは **セッションの最初に、Guide を読むことと AI Inbox への置き方を思い出させる** ためだけに使います。

クラウドでは何も動かさないので、日次ルーチンを作らない方針とも両立します。

## 入れるもの

`~/.claude/settings.json` の `hooks` に、次の `SessionStart` を足します。すでに `hooks` がある場合は、既存の項目を消さずに `SessionStart` の配列へ追加します。

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Backlog コンテキスト: 個人やプロジェクトの作業を始める前に Agent Operating Guide の最新 rev を読む。調査・計画・文書が完成したら、その場で AI Inbox に新規作成してリンクを返す。'"
          }
        ]
      }
    ]
  }
}
```

`SessionStart` のフックが標準出力に書いた内容は、セッションの最初にコンテキストとして渡されます。

## 入れないもの

- **毎ターンの終わりに「AI Inbox に置くものはあるか」と聞く `Stop` フック**: 完成していない作業でも毎回確認が出て、うるさくなります。指示文の「完成したらその場で置く」で足ります。
- **Backlog に直接書き込むフック**: API キーをフックのスクリプトに持たせることになり、書き込みの判断もできません。
