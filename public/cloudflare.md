---
title: Cloudflare のサービスを IaaS と比べて整理する：何が置き換えられて、何が置き換えられないか
tags:
  - cloudflare
  - AWS
  - CloudflareWorkers
  - インフラ
  - 個人開発
private: false
updated_at: '2026-12-05T16:41:46+09:00'
id: 22ceaeda839ca6eebc51
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

Cloudflare というと「CDN」「DNS」のイメージが強いですが、今は Workers・R2・D1 などを組み合わせて、アプリをまるごと載せられるようになっています。

一方で、AWS の EC2 や VPS のような IaaS で組む構成と比べて「何が楽になって、何ができなくなるのか」は、サービス一覧を眺めるだけでは分かりにくいところです。

この記事では、Cloudflare の主なサービスを役割ごとに整理したうえで、IaaS で組む場合と Cloudflare で組む場合の違いを比べます。

:::note info
料金や無料枠の数値は執筆時点（2026 年 12 月）のものです。変更されることがあるので、使う前に [公式の料金ページ](https://developers.cloudflare.com/workers/platform/pricing/) を確認してください。
:::

## Cloudflare の主なサービス

まずは「何に使うか」でざっくり分類します。

### 動かす（コンピュート）

| サービス                | 何に使うか                                                    |
| ----------------------- | ------------------------------------------------------------- |
| Workers                 | JavaScript / TypeScript（Wasm 経由で他言語も）をエッジで実行する。API や SSR の本体 |
| Pages                   | 静的サイトのホスティング。ただし公式は、新しく作るなら Workers（静的アセット配信）から始めることを推奨している |
| Durable Objects         | 状態を持つ単一インスタンスのオブジェクト。WebSocket、チャット、排他制御など |
| Containers              | Docker コンテナを Workers から呼び出して動かす。Workers で動かせない処理の受け皿（有料プランのみ） |
| Workflows / Queues      | 長い処理の分割実行、非同期ジョブのキュー                      |

### 保存する（ストレージ・DB）

| サービス        | 何に使うか                                                      |
| --------------- | --------------------------------------------------------------- |
| R2              | S3 互換のオブジェクトストレージ。**エグレス（転送量）が無料**   |
| D1              | SQLite ベースのサーバーレス RDB                                 |
| KV              | 結果整合性のキーバリューストア。設定値やキャッシュ向け          |
| Hyperdrive      | 既存の PostgreSQL / MySQL への接続をプール・キャッシュする      |

### つなぐ・守る（ネットワーク・セキュリティ）

| サービス              | 何に使うか                                                    |
| --------------------- | ------------------------------------------------------------- |
| DNS / CDN / SSL       | いわゆる「Cloudflare」の基本機能。無料プランで使える         |
| Tunnel                | サーバーからの外向き接続だけで公開できる。ポート開放が不要    |
| Access                | 社内ツールなどの前に認証を挟む（Zero Trust）                  |
| WAF / DDoS 対策       | 攻撃の遮断。DDoS 対策は無料プランでも有効                     |
| Turnstile             | CAPTCHA の代替。無料                                          |

### その他

| サービス                         | 何に使うか                                     |
| -------------------------------- | ---------------------------------------------- |
| Registrar                        | ドメインを原価で取得・更新                     |
| Email Routing / Email Service     | 独自ドメインのメール受信転送、送信（送信はベータ） |
| Workers AI                       | エッジで推論モデルを実行                       |

数が多いですが、アプリを載せるときに主役になるのは **Workers + R2 + D1（または KV）** の組み合わせです。

## IaaS の構成と並べてみる

よくある Web アプリの構成を、AWS で組む場合と Cloudflare で組む場合で並べてみます。

![AWS で組んだ構成と Cloudflare で組んだ構成の比較図](https://raw.githubusercontent.com/heki-dm/qiita/main/images/cloudflare/cloudflare-vs-aws.png)

図の AWS のアイコンには [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) を使っています。Cloudflare 側は汎用のアイコン（[Lucide](https://lucide.dev/)）です。

役割ごとに対応させると、次のようになります。

| 役割                     | IaaS（AWS の例）                    | Cloudflare                     |
| ------------------------ | ----------------------------------- | ------------------------------ |
| アプリの実行             | EC2（+ Auto Scaling）/ ECS          | Workers / Containers           |
| ロードバランサー         | ALB                                 | 不要（Workers が受ける）       |
| 静的ファイル配信         | S3 + CloudFront                     | Workers 静的アセット / Pages   |
| ファイル保存             | S3                                  | R2                             |
| RDB                      | RDS（PostgreSQL / MySQL）           | D1（または Hyperdrive で既存 DB） |
| キャッシュ・セッション   | ElastiCache                         | KV / Durable Objects           |
| 非同期ジョブ             | SQS + Lambda / ワーカー用 EC2       | Queues / Workflows             |
| DNS                      | Route 53                            | DNS（無料）                    |
| 証明書                   | ACM                                 | 自動（無料）                   |
| 攻撃対策                 | AWS WAF / Shield                    | WAF / DDoS 対策                |
| メール送信               | SES                                 | Email Service                  |

表にすると対応が取れているように見えますが、中身の性質はかなり違います。ここからはその違いを見ていきます。

## 違い 1: 管理しなくていいものの範囲

いちばん大きいのはここです。

| 項目                     | IaaS                                | Cloudflare                     |
| ------------------------ | ----------------------------------- | ------------------------------ |
| OS・ミドルウェアの更新   | 自分でやる                          | 不要                           |
| スケーリング             | 台数や閾値を設計する                | 自動                           |
| 冗長化（AZ・リージョン）  | 自分で構成する                      | 最初からグローバルに分散       |
| TLS 証明書               | ACM などで設定                      | 自動                           |
| ポート・SSH の管理       | Security Group などで絞る           | そもそもサーバーがない         |
| VPC・サブネット設計      | 必要                                | 不要                           |

IaaS は「何でもできる」代わりに、上の表の左側をすべて自分で決めて、維持し続ける必要があります。Cloudflare ではこの大半が最初から用意されているので、アプリのコードを書いてデプロイするだけで済みます。

## 違い 2: 料金の考え方

IaaS は基本的に「確保したリソース × 時間」で課金されます。EC2 も RDS も、アクセスがゼロでも起動している間は料金がかかります。

Cloudflare のサーバーレス系は「使った分」だけの課金で、無料枠も大きめです。

| サービス  | 無料枠（執筆時点の目安）                                 |
| --------- | -------------------------------------------------------- |
| Workers   | 1 日 10 万リクエスト、CPU 時間はリクエストあたり 10ms     |
| R2        | 保存 10 GB / 月、書き込み系 100 万回 / 月、読み取り系 1,000 万回 / 月、エグレス無料 |
| D1        | 保存 5 GB（合計）、1 日 500 万行の読み取り、10 万行の書き込み |
| KV        | 1 日 10 万回の読み取り、1,000 回の書き込み、保存 1 GB    |

KV は読み取りに比べて書き込みの無料枠がかなり小さいので、頻繁に更新するデータには向きません。

特に差が出やすいのが **エグレス（外への転送量）** です。S3 や EC2 からインターネットへの転送は GB 単位で課金されますが、R2 は転送量が無料です。画像や動画、ダウンロードファイルを配るサービスでは、この差がそのまま請求額に出ます。

:::note
逆に、常に高い負荷がかかり続けるサービスだと、リクエスト単位の課金より「サーバーを 1 台確保して使い倒す」ほうが安くなることもあります。アクセスの波が大きい・少ないサービスほど、Cloudflare の課金体系が有利になります。
:::

## 違い 3: できないこと・制約

ここが一番伝えたいところです。Cloudflare で組む場合、IaaS では気にしなくてよかった制約があります。

| 制約                     | 内容                                                                 |
| ------------------------ | -------------------------------------------------------------------- |
| 実行時間・CPU 時間       | Workers はリクエストごとに CPU 時間の上限がある（無料プランは 10ms、有料プランは標準 30 秒・最大 5 分）。重い計算や長時間の処理には向かない |
| メモリ                   | Workers は 1 インスタンスあたり 128 MB                               |
| ランタイム               | Node.js そのものではない。`nodejs_compat` で多くの API は使えるが、ネイティブモジュールや一部のライブラリは動かない |
| 常駐プロセス             | 「ずっと動いているワーカー」は作れない。Cron Triggers や Queues、Durable Objects で組み替える必要がある |
| DB                       | D1 は SQLite。PostgreSQL の機能（拡張、細かいロック制御など）が必要なら Hyperdrive で外部 DB をつなぐことになる |
| DB サイズ                | D1 は 1 データベースあたり最大 10 GB（無料プランは 500 MB）で、引き上げはできない。大きなデータはテナントごとに DB を分けるなどの設計が前提 |
| 既存のフレームワーク     | Django や Rails などをそのまま載せることはできない（有料プランの Containers を使えば動かせる） |

IaaS では「Linux で動くものならだいたい何でも動く」のに対して、Workers は **Workers 向けに書かれたコード** を動かす場所です。Hono、Next.js（OpenNext）、Remix / React Router、Astro など、Workers に対応したフレームワークを選ぶ必要があります。

## 違い 4: ロックイン

| 項目       | 移しやすさ                                                         |
| ---------- | ------------------------------------------------------------------ |
| R2         | S3 互換 API なので、他の S3 互換ストレージに移しやすい             |
| D1         | 中身は SQLite なので、データのエクスポートは簡単                   |
| Workers    | Web 標準 API（`fetch`、`Request`、`Response`）ベースなので、Hono などで書いておけば他のランタイムにも持っていける |
| KV / Durable Objects / Queues | Cloudflare 独自。移行時は作り直しになる          |

「独自サービスを使うほどロックインが強くなる」のは IaaS でも同じです。AWS の Lambda や DynamoDB に寄せた構成も、他のクラウドに移すのは大変です。

## どちらを選ぶか

ここまでの違いをまとめると、こうなります。

| 状況                                                         | 向いているもの            |
| ------------------------------------------------------------ | ------------------------- |
| 新しく作る API・Web アプリで、Workers 対応のフレームワークを使える | Cloudflare                |
| 静的サイト、ドキュメント、LP                                  | Cloudflare                |
| 画像・動画・ファイルの配信が多い                              | Cloudflare（R2）          |
| アクセスが少ない・波が大きい                                  | Cloudflare                |
| Django / Rails / Laravel などの既存アプリをそのまま動かしたい | IaaS（または Containers） |
| 長時間のバッチ、重い計算、常駐ワーカーが必要                  | IaaS                      |
| PostgreSQL の機能に強く依存している                           | IaaS（または Hyperdrive） |
| データの保存場所（リージョン）に厳しい要件がある              | IaaS（※ Cloudflare にも一部の地域指定機能はある） |

### 組み合わせる選択肢

「全部 Cloudflare」か「全部 IaaS」の二択にする必要はありません。

- **VPS + Cloudflare Tunnel**: アプリは VPS の Docker で動かし、入口だけ Cloudflare にする。ポートを開けずに公開でき、DNS・TLS・DDoS 対策は Cloudflare 側に任せられる
- **IaaS のアプリ + R2**: ファイルだけ R2 に置いて、エグレスの料金を抑える
- **Workers + Hyperdrive**: フロントと API は Workers、DB は既存の PostgreSQL を使う
- **Workers + Containers**: 基本は Workers で、ネイティブライブラリが必要な処理だけコンテナで動かす

既存のシステムがある場合は、まず入口（DNS・Tunnel）やファイル置き場（R2）から Cloudflare に移していくと、影響を小さく抑えて始められます。

## まとめ

- Cloudflare は CDN / DNS だけでなく、Workers・R2・D1 などでアプリをまるごと載せられる
- IaaS との一番の違いは **管理しなくていい範囲の広さ**。OS 更新・スケーリング・冗長化・証明書を考えなくてよい
- 料金は「使った分」だけで、R2 はエグレス無料。アクセスが少ない・波があるサービスほど有利
- その代わり、**CPU 時間・メモリ・ランタイムの制約** がある。既存のフレームワークや常駐プロセスはそのままでは動かない
- 二択ではなく、Tunnel や R2 だけ使うといった組み合わせも現実的な選択肢

Cloudflare の設定もコードで管理したい場合は、Terraform の Cloudflare プロバイダーが使えます。Terraform については別の記事でまとめています。

## 参考

- [Cloudflare Developers](https://developers.cloudflare.com/)
- [Workers の制限](https://developers.cloudflare.com/workers/platform/limits/)
- [Workers の料金](https://developers.cloudflare.com/workers/platform/pricing/)
- [R2 の料金](https://developers.cloudflare.com/r2/pricing/)
- [D1 の制限](https://developers.cloudflare.com/d1/platform/limits/)
