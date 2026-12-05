---
title: API クライアント Bruno を使って、リクエスト集を Git でチームに配る
tags:
  - API
  - Git
  - Bruno
  - Postman
  - 開発環境
private: false
updated_at: '2026-11-29T18:07:10+09:00'
id: e218a6c34c64ce811ae2
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

API の動作確認には Postman を使うことが多いのですが、リクエスト集（コレクション）をチームで共有しようとすると、アカウントを作ってもらい、ワークスペースに招待して……という手順が必要になります。

**Bruno** は、コレクションをただのファイルとしてリポジトリに置き、**Git でそのまま配れる** API クライアントです。アカウントもクラウド同期もありません。`git clone` すれば、誰でも同じリクエスト集を開けます。

この記事では、Bruno の考え方、ファイル構成、環境変数とシークレットの扱い、CLI での CI 実行、Postman からの移行までをまとめます。

:::note info
この記事の内容は 2026 年 11 月時点の公式ドキュメントをもとにしています（Bruno 3.x 系）。料金やプランごとの機能は変わることがあるので、最新の情報は [公式サイト](https://www.usebruno.com/) で確認してください。
:::

## Bruno とは

[Bruno](https://www.usebruno.com/) は、オープンソース（MIT ライセンス）のデスクトップ API クライアントです。macOS / Windows / Linux に対応しています。

公式が掲げている方針はかなりはっきりしています。

- コレクションは **コードとして** ローカルのフォルダに保存する
- **クラウド同期なし、アカウントなし、ログインなし**
- 共有したいときは **Git を使う**

README には「今後もクラウド同期を追加する予定はない」とまで書かれています。

### Postman との違い

| 観点                       | Postman                                                          | Bruno                                         |
| -------------------------- | ---------------------------------------------------------------- | --------------------------------------------- |
| コレクションの保存先       | クラウド（ワークスペース）                                       | ローカルのフォルダ（テキストファイル）        |
| アカウント                 | 基本は必要（サインインなしで使えるのは機能を絞った API Client のみ） | 不要                                          |
| 共有方法                   | ワークスペースへの招待                                           | Git リポジトリ                                |
| 無料で共同作業できる人数   | Free プランは 1 ユーザーまで                                     | 制限なし（Git で配るだけ）                    |
| 権限管理                   | Postman のワークスペース側で管理                                 | リポジトリのアクセス権がそのまま使える        |
| リクエストの送信経路       | Web 版は Postman のクラウド（Cloud Agent）を経由する場合がある   | 手元の PC から直接送信                        |
| 変更履歴・レビュー         | Postman 内の機能                                                 | Git の diff / プルリクエスト                  |
| ライセンス                 | プロプライエタリ                                                 | MIT（OSS）                                    |

Postman のようにクラウド上で同期される便利さはありませんが、そのぶん **API のコードと同じリポジトリにコレクションを置ける** のが大きな違いです。API の仕様を変えたプルリクエストに、コレクションの変更も一緒に含められます。

特に効いてくるのが人数です。2026 年 11 月時点の Postman の料金ページでは、**Free プランで使えるのは 1 ユーザーまで** で、チームで共有するには Team プラン（年払いで $19 / ユーザー / 月）以上が必要です。Bruno なら、リポジトリにアクセスできる人は何人でも同じコレクションを使えます。

:::note
Bruno 公式にも [Bruno vs Postman の比較ページ](https://www.usebruno.com/compare/bruno-vs-postman) があり、ここでは保存方法やオフライン動作のほか、セキュリティ、ベンダーロックイン、運用負荷などの観点でも比較しています。ただし Bruno 側が書いたページなので、Postman についての記述には古いものも含まれます。たとえば「ローカルでのコレクション実行は月 25 回を超えると課金」とありますが、Postman の現在のプランではコレクション実行は無制限です。Postman 側の条件は [Postman の料金ページ](https://www.postman.com/pricing/) で確認するのがおすすめです。
:::

## コレクションはただのファイル

Bruno のコレクションは、フォルダとテキストファイルの集まりです。v3.0.0 からは **OpenCollection YAML** 形式が推奨になりました。

```txt
my-collection/
├── opencollection.yml      # コレクションの設定
├── environments/
│   ├── local.yml
│   └── staging.yml
├── users/
│   ├── folder.yml          # フォルダの設定
│   ├── create-user.yml
│   └── get-user.yml
└── orders/
    └── create-order.yml
```

1 リクエスト = 1 ファイルなので、Git の diff がそのまま「どのリクエストのどこを変えたか」になります。プルリクエストでレビューしやすく、コンフリクトも起きにくい構成です。

:::note
以前からの形式である `.bru`（Bru Markup Language）も引き続きサポートされています。古いコレクションは `bruno.json` と `.bru` ファイルで構成されていますが、YAML への移行機能も用意されています。同じワークスペース内で両方の形式を混在させることもできます。
:::

実際に `.bru` 形式のコレクションを開くと、こんな感じです。左のファイル一覧がそのままリクエスト集で、ファイルを開くとリクエストの編集と実行ができます。

![VS Code の Bruno 拡張でコレクションを開き、リクエストを実行した画面](https://raw.githubusercontent.com/heki-dm/qiita/main/images/bruno/bruno-vscode.png)

:::note info
この画面は VS Code の Bruno 拡張です。デスクトップアプリと同じようにリクエストの編集・実行ができるので、普段 VS Code を使っているならエディタから出ずに済みます。コレクションは [Ramen API](https://github.com/yusukebe/ramen-api) を叩くサンプル（[heki-dm/ramen-api-bruno](https://github.com/heki-dm/ramen-api-bruno)）です。
:::

## Git で配る

ここが一番伝えたいところです。

![Bruno のコレクションを Git で配る全体像](https://raw.githubusercontent.com/heki-dm/qiita/main/images/bruno/bruno-git.png)

コレクションは API と同じリポジトリに置き、受け取る側は clone して Bruno で開くだけです。API キーなどのシークレットは各自のローカルに置き、リポジトリには含めません。

### 配る側

API のリポジトリにコレクションのフォルダを置いて、コミットするだけです。

```txt
my-api/
├── src/
├── tests/
└── bruno/                  # ここにコレクションを置く
    ├── opencollection.yml
    ├── environments/
    └── users/
```

### 受け取る側

1. Bruno をインストールする（Homebrew や winget などで入れられます）
2. リポジトリを `git clone` する
3. Bruno で「Open Collection」から `bruno/` フォルダを開く

これだけで、同じリクエスト集が使えます。誰かがリクエストを追加・修正したら、`git pull` すれば反映されます。アカウントの発行や招待の手間がないので、プロジェクトに途中から入ったメンバーや、社外の協力会社にも渡しやすくなります。

### 無料版でどこまでできるか

Bruno にはアプリ内に Git の UI もありますが、プランによって使える機能が分かれています。

| 操作                                             | Open Source（無料） | Pro / Ultimate（有料） |
| ------------------------------------------------ | ------------------- | ---------------------- |
| clone / init / pull / diff の表示 / 更新チェック | ○                   | ○                      |
| commit / push / ブランチ操作 / コンフリクト解消  | ×                   | ○                      |
| アプリ内から private リポジトリを扱う            | ×                   | ○                      |

アプリ内の UI で commit や push をするには有料プランが必要ですが、**ファイルはただのテキストなので、普段どおりターミナルや IDE の Git で操作すれば無料版で困ることはありません**。公式ドキュメントでも、無料版では CLI 経由での共同作業ができると案内されています。

:::note info
料金は年払いで Pro が $6 / ユーザー / 月、Ultimate が $11 / ユーザー / 月です（執筆時点）。アプリ内で Git 操作を完結させたい場合や、Postman からの一括移行が必要な場合に検討する、くらいの位置づけで十分だと思います。
:::

## 環境変数とシークレット

Git で配るとなると、気になるのが API キーやトークンの扱いです。

### 環境ファイル

環境ごとの変数は `environments/` フォルダにファイルとして保存されます。`local` / `staging` のように環境を分けておけば、Bruno の右上で切り替えられます。

ベース URL のように **共有してよい値** は、環境ファイルに書いてコミットして問題ありません。

### シークレットはコミットしない

API キーなど **共有してはいけない値** には、次の 3 つの方法が用意されています。

| 方法                   | 内容                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| Secret Variables       | 変数を「secret」に指定すると、値はファイルに書かれずローカルに暗号化して保存される         |
| DotEnv ファイル        | `.env` ファイルから値を読み込む。`.env` は `.gitignore` に入れておく                       |
| Secret Manager 連携    | HashiCorp Vault、AWS Secrets Manager、Azure Key Vault、1Password などから値を取得する      |

いちばん手軽なのは Secret Variables です。変数名は環境ファイルに残るので「何を設定すればいいか」は共有され、値だけが各自のローカルに保存されます。

:::note warn
環境ファイルに API キーを直接書いてコミットしてしまうと、Git の履歴に残ります。secret に指定し忘れていないか、コミット前に diff を確認しましょう。
:::

## CLI で CI から実行する

Bruno には CLI もあるので、コレクションをそのまま API の自動テストとして CI で回せます。

```bash
npm install -g @usebruno/cli
```

コレクションのルート（`opencollection.yml` があるフォルダ）で実行します。

```bash
# コレクション全体を実行
bru run

# フォルダを指定して実行
bru run users

# 環境を指定し、シークレットはオプションで渡す
bru run --env staging --env-var API_KEY=$API_KEY

# JUnit 形式でレポートを出力
bru run --env staging --reporter-junit results.xml
```

アプリで secret に指定した変数は CLI からは読めないので、CI では `--env-var` で CI のシークレットから渡します。

:::note
v3.0.0 から、CLI のスクリプト実行はデフォルトで Safe Mode になりました。スクリプト内で npm パッケージやファイルシステムを使っている場合は `--sandbox=developer` を付ける必要があります。
:::

GitHub Actions 用の公式 Action や、Docker イメージ（`usebruno/cli`）も用意されているので、GitLab CI や Jenkins にも組み込めます。

## Postman から移行する

既存の Postman のコレクションも取り込めます。

1. Postman でコレクションの「…」→ Export を選び、**Collection v2.1** 形式の JSON で保存する
2. Bruno で「Import Collection」から JSON を読み込む
3. 環境も同様に JSON で Export し、Bruno の環境設定から Import する

`pm.test` や `pm.environment` などのスクリプトは、Bruno の API に自動で書き換えられます。

:::note warn
`pm.require()` や、Postman / Newman 固有のパッケージは変換されません。取り込んだあと、スクリプトを使っているリクエストは一度実行して確認しておきましょう。また、Postman のデータを一括で取り込む機能は Ultimate プラン限定です。コレクション単位のインポートは無料版でもできます。
:::

## まとめ

- Bruno は、コレクションを **ローカルのテキストファイル** として保存する OSS の API クライアント
- アカウントもクラウド同期もなく、共有は **Git** で行う
- 1 リクエスト = 1 ファイルなので、diff やプルリクエストでのレビューがしやすい
- アプリ内の Git 操作（commit / push）は有料だが、**普段の Git で操作すれば無料版で十分**
- シークレットは Secret Variables や `.env` で、リポジトリに含めずに扱える
- CLI（`bru run`）でそのまま CI の API テストとして使える

API のコードと同じリポジトリにリクエスト集を置いておくと、「この API どうやって叩くんだっけ」を聞かれたときに、リポジトリを渡すだけで済むようになります。

## 参考

- [Bruno 公式サイト](https://www.usebruno.com/)
- [Bruno 料金プラン](https://www.usebruno.com/pricing)
- [Bruno vs Postman - Bruno](https://www.usebruno.com/compare/bruno-vs-postman)
- [Pricing - Postman](https://www.postman.com/pricing/)
- [About the Postman Agent - Postman Docs](https://learning.postman.com/docs/getting-started/basics/about-postman-agent/)
- [Bruno Docs](https://docs.usebruno.com/)
- [usebruno/bruno - GitHub](https://github.com/usebruno/bruno)
- [Git Integration - Bruno Docs](https://docs.usebruno.com/git-integration/overview)
- [OpenCollection YAML - Bruno Docs](https://docs.usebruno.com/opencollection-yaml/overview)
- [Secrets Management - Bruno Docs](https://docs.usebruno.com/secrets-management/overview)
- [Bruno CLI - Bruno Docs](https://docs.usebruno.com/bru-cli/run/overview)
- [Migrating from Postman - Bruno Docs](https://docs.usebruno.com/get-started/import-export-data/postman-migration)
