---
name: qiita-preview
description: このリポジトリの Qiita プレビューサーバ（npx qiita preview、localhost:8888）を立ち上げて、ブラウザペインで記事を開く。「ローカルサーバ立ち上げて」「プレビュー見せて」「記事の見た目確認して」と言われたときに使う。
---

# Qiita プレビューサーバの起動

リポジトリ: `/Users/heki/develop/heki-dm/qiita`

## 手順

1. Bash で起動しない。`.claude/launch.json` の `qiita-preview` 構成を使って `preview_start` を呼ぶ。
   - `mcp__Claude_Browser__preview_start` に `{ "name": "qiita-preview" }` を渡す
   - すでに起動していれば再利用される（`reused: true`）
   - `launch.json` がない場合は次の内容で作り直す:
     ```json
     {
       "version": "0.0.1",
       "configurations": [
         { "name": "qiita-preview", "runtimeExecutable": "npx", "runtimeArgs": ["qiita", "preview"], "port": 8888 }
       ]
     }
     ```
2. 開きたい記事があれば、その記事のページに移動する。
   - 未投稿（`id: null`）の記事: `http://localhost:8888/items/show?basename=<ファイル名から.mdを除いたもの>`
   - 投稿済みの記事: `http://localhost:8888/items/<id>`
   - URL が分からないときは、ページ内で `await fetch('/api/items').then(r => r.json())` を実行すると `items_show_path` の一覧が取れる
3. `get_page_text` で表示を確認し、エラー（フロントマターの不備など）が出ていないか見る。見た目を伝えたいときはスクリーンショットを撮る。
4. ログを見たいときは `preview_logs`、止めたいときは `preview_stop`（どちらも `serverId` を使う）。

## 注意

- ブラウザは Claude アプリのブラウザペインを使う（localhost のページのため）。
- プレビューを起動しても Qiita には投稿されない。投稿は `qiita-cli` Skill の `npx qiita publish` を参照。
- `credentials.json` が見つからないエラーが出たら、ユーザーに `npx qiita login` を自分のターミナルで実行してもらう（`qiita-cli` Skill 参照）。
