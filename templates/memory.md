<!--
記憶ドキュメントの形式。
タイトル: [mem] <key> r<rev>     例: [mem] pref-code-review-style r2
key: 英小文字とハイフン。1 トピックにつき 1 key。プレフィックスで種類を表す:
  pref-（好み） / fact-（事実） / proj-（プロジェクトの状態） / decision-（決定） / person-（協力者）
本文の先頭にある属性ブロック（```yaml のコードブロック）は、機械的に読み取れるよう項目名を変えないこと。
Backlog から読み直すと、開始行が ```yaml {#abc} のように ID 付きになることがある。これも属性ブロックとして扱い、ID は消さずに残す。
このコメント自体は Backlog の本文に含めないこと。本文に <key> のような山かっこを書くときはコード表記にすること（そのままだと画面で消える）。
Backlog Document は本文を Markdown として解釈するため、--- で囲む front matter にすると
区切り線と見出しとして表示されてしまう。必ずコードブロックで書くこと。
-->
```yaml
doc_type: memory
key: {{key}}
rev: {{rev}}
supersedes: {{前の rev のドキュメント ID。r1 なら空}}
status: active            # active | forgotten
type: {{preference | fact | project | decision | person}}
confidence: {{high | medium | low}}
source: {{出典 URL / 課題キー / 「ユーザーの発言 2026-11-11」など}}
observed: {{事実が確認された日}}
updated: {{このドキュメントを書いた日}}
```

# {{記憶を 1 行で要約したもの}}

{{本文。どちらのモードでも、過去の内容を統合した「全文」を書く。差分だけを書かない（update モードでは本文全体が置き換わる）}}

## 理由・背景

{{なぜそう言えるのか、なぜそう決めたのか}}

## 不確かな点

{{推測が混じる部分。なければ「なし」}}
