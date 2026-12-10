---
title: Terraform ってそもそも何？インフラをコードで管理すると何がうれしいのか
tags:
  - Terraform
  - IaC
  - cloudflare
  - インフラ
  - OpenTofu
private: false
updated_at: '2026-12-10T23:21:58+09:00'
id: 913de7903e10b0763c31
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

「インフラは Terraform で管理しています」という話はよく聞きますが、管理画面でポチポチ設定するのと比べて何が違うのかは、触ってみるまで分かりにくいものです。

この記事では、Terraform が何をするツールなのか、基本的な仕組み（`plan` / `apply` / state）、そしてなぜコードで管理するとうれしいのかをまとめます。例として、Cloudflare の DNS レコードを Terraform で管理するところまで書いてみます。

## Terraform とは

**Terraform** は、クラウドやサービスの設定をコード（HCL という設定言語）で書くと、そのとおりの状態にしてくれるツールです。HashiCorp が開発しています（HashiCorp は 2025 年に IBM の傘下になりました）。

このように、インフラをコードで定義・管理する考え方を **IaC（Infrastructure as Code）** と呼びます。

- 対応しているサービス: AWS、Google Cloud、Azure、Cloudflare、GitHub、GitLab、Datadog など数千種類
- 書き方: HCL（HashiCorp Configuration Language）
- 動かし方: CLI（`terraform` コマンド）

:::note info
2023 年に Terraform のライセンスが OSS の MPL 2.0 から BSL（Business Source License）に変わりました。これを受けて、OSS のまま開発を続けるフォークとして OpenTofu が生まれ、現在は Linux Foundation 傘下で開発されています。書き方やコマンドはほぼ同じで、`terraform` を `tofu` に読み替えれば動きます。個人や自社利用であれば、どちらを使っても大きな違いはありません。
:::

## 「宣言的」に書くということ

Terraform の一番の特徴は、**手順ではなく「あるべき状態」を書く** ことです。

たとえば「`www.example.com` の A レコードを作る」場合、手順で書くとこうなります。

1. 管理画面にログインする
2. DNS の設定画面を開く
3. レコードが既にあるか確認する
4. なければ追加、あれば値を更新する

Terraform では、最終的な状態だけを書きます。

```hcl
resource "cloudflare_dns_record" "www" {
  zone_id = var.zone_id
  name    = "www.example.com"
  type    = "A"
  content = "203.0.113.10"
  ttl     = 1 # 1 は「自動」
  proxied = true
}
```

「今あるかどうか」「追加か更新か」は Terraform が判断します。何度実行しても同じ状態に落ち着くので、何回流しても安全です。

## 基本の仕組み

### 構成要素

| 用語          | 意味                                                                 |
| ------------- | -------------------------------------------------------------------- |
| Provider      | 各サービスの API を操作するためのプラグイン（`cloudflare`、`aws` など） |
| Resource      | 管理する対象 1 つ 1 つ（DNS レコード、サーバー、バケットなど）       |
| Variable      | 外から渡す値（ゾーン ID、環境名など）                                |
| Output        | 作成後に取り出したい値（IP アドレス、URL など）                      |
| State         | Terraform が「今どうなっているか」を記録しておくファイル             |
| Module        | 複数の Resource をまとめて再利用できるようにしたもの                 |

### 基本のコマンド

| コマンド              | 何をするか                                                     |
| --------------------- | -------------------------------------------------------------- |
| `terraform init`      | Provider をダウンロードするなど、作業ディレクトリを初期化する  |
| `terraform plan`      | コードと現実の差分を計算して、何が変わるかを表示する（まだ変更しない） |
| `terraform apply`     | plan の内容を実際に反映する                                    |
| `terraform destroy`   | 管理しているリソースを削除する                                 |
| `terraform import`    | 既に手で作ったリソースを Terraform の管理下に入れる            |

### plan → apply の流れ

`plan` を実行すると、こんな出力が出ます。

```txt
Terraform will perform the following actions:

  # cloudflare_dns_record.www will be updated in-place
  ~ resource "cloudflare_dns_record" "www" {
      ~ content = "203.0.113.10" -> "203.0.113.20"
        id      = "xxxxxxxx"
        name    = "www.example.com"
        # (4 unchanged attributes hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

`+` は追加、`~` は変更、`-` は削除です。**反映する前に「何が起きるか」を必ず確認できる** のが、手作業との大きな違いです。

### State（状態ファイル）

Terraform は、自分が作ったリソースと実際のリソース ID の対応を **state ファイル**（`terraform.tfstate`）に記録します。`plan` は「コード」「state」「実際のサービスの状態」の 3 つを比べて差分を出しています。

:::note warn
state ファイルには、パスワードや API トークンなどの機密情報が平文で入ることがあります。**Git にコミットしてはいけません**。チームで使う場合は、S3 や R2、GCS、HCP Terraform などのリモートバックエンドに置いて、ロックをかけて共有するのが基本です。
:::

## なぜコードで管理するとうれしいのか

ここが一番伝えたいところです。

### 1. 何がどう設定されているかが、コードを見れば分かる

管理画面で設定していると、「このレコードは誰がなぜ追加したのか」「この設定はどこにあるのか」が分からなくなりがちです。Terraform なら今のインフラの状態がそのままコードとしてリポジトリにあるので、ドキュメントを別に書かなくても構成が分かります。

### 2. 変更をレビューできる

インフラの変更も、アプリのコードと同じように Pull Request / Merge Request でレビューできます。

- 差分が Git で見える
- `plan` の結果を CI でコメントに貼れる
- 「いつ・誰が・なぜ」変えたかがコミット履歴に残る

管理画面での変更は、操作した本人以外には見えにくいものです。コードにすると、インフラの変更がチームから見えるようになります。

### 3. 同じ構成を何度でも作れる

コードがあれば、本番と同じ構成のステージング環境を作ったり、別のアカウントに同じ構成を作ったりできます。Variable で値だけ差し替えれば、環境ごとの違いも明確になります。

| 環境        | 違い                       |
| ----------- | -------------------------- |
| 本番        | `env = "production"`       |
| ステージング | `env = "staging"`          |

「本番だけなぜか設定が違う」といった事故を防げます。

### 4. 手で変更されたことに気づける

誰かが管理画面で直接設定を変えると、次の `plan` でコードとの差分（ドリフト）として表示されます。意図しない変更に気づけるので、設定がこっそり変わったまま放置されることがなくなります。

### 5. 複数のサービスをまとめて扱える

1 つのアプリでも、実際には複数のサービスにまたがって設定があります。

- Cloudflare: DNS、Tunnel、Workers、R2
- GitHub / GitLab: リポジトリ、CI の変数
- AWS: S3、IAM

Terraform なら、これらを同じ書き方・同じコマンドで管理できます。たとえば「Cloudflare Tunnel を作って、そのトークンを GitHub Actions のシークレットに入れる」といった、サービスをまたぐ設定も 1 回の `apply` で済みます。

### 6. 消すときに漏れがない

検証用に作った環境を片付けるとき、手作業だと消し忘れが出がちです。Terraform で作ったものは `terraform destroy` で、作ったものだけをまとめて削除できます。

## 逆に、つらいところ

いいことばかりではありません。

| つらいところ             | 内容                                                                 |
| ------------------------ | -------------------------------------------------------------------- |
| 最初の学習コスト         | HCL、state、Provider ごとのリソース定義を覚える必要がある            |
| state の管理             | リモートバックエンドやロックの準備が必要。state が壊れると復旧が大変 |
| 既存リソースの取り込み   | 手で作ったものを管理下に入れるには `import` が必要で、地味に手間     |
| Provider の更新          | メジャーバージョンでリソース名や属性が変わることがある（Cloudflare Provider の v4 → v5 など） |
| 小さい構成だと過剰       | DNS レコード数個だけなら、管理画面のほうが早い                       |

:::note
「全部を最初から Terraform にする」必要はありません。**変更頻度が高いもの、複数環境で同じものを作るもの、間違えると影響が大きいもの** から始めると、効果を感じやすいです。
:::

## 試してみる：Cloudflare の DNS を Terraform で管理する

最後に、最小構成で動かしてみます。

### 1. API トークンを用意する

Cloudflare のダッシュボードで、対象ゾーンの **DNS 編集権限だけ** を持つ API トークンを作成し、環境変数に入れます。

```bash
export CLOUDFLARE_API_TOKEN="xxxxxxxx"
```

### 2. コードを書く

```hcl:main.tf
terraform {
  required_providers {
    cloudflare = {
      source  = "cloudflare/cloudflare"
      version = "~> 5"
    }
  }
}

provider "cloudflare" {
  # API トークンは環境変数 CLOUDFLARE_API_TOKEN から読まれる
}

variable "zone_id" {
  type = string
}

resource "cloudflare_dns_record" "www" {
  zone_id = var.zone_id
  name    = "www.example.com"
  type    = "A"
  content = "203.0.113.10"
  ttl     = 1
  proxied = true
}

output "www_record_id" {
  value = cloudflare_dns_record.www.id
}
```

```hcl:terraform.tfvars
zone_id = "your-zone-id"
```

### 3. 実行する

```bash
terraform init
terraform plan
terraform apply
```

`apply` を実行すると確認を求められます。`yes` と入力すると、レコードが作成されます。あとは `content` の値を変えて `plan` を実行すると、変更内容が差分で表示されるのを確認できます。

:::note warn
`.gitignore` に `*.tfstate`、`*.tfstate.*`、`.terraform/`、`*.tfvars`（機密情報を含む場合）を入れておきましょう。`.terraform.lock.hcl` は Provider のバージョンを固定するファイルなので、こちらはコミットしておきましょう。
:::

## まとめ

- Terraform は、インフラの「あるべき状態」をコードで書いて、その通りにしてくれる IaC ツール
- `plan` で **変更前に差分を確認** してから `apply` で反映する
- state ファイルで現実との対応を管理する。**Git に入れず、リモートバックエンドで共有** する
- コードにすると、構成が見える・レビューできる・再現できる・ドリフトに気づける
- 学習コストや state 管理の手間はあるので、効果の大きいところから始める
- ライセンスが気になる場合は、互換性のある OSS フォークの OpenTofu も選べる

Cloudflare 自体のサービス構成については、IaaS と比べた記事を別に書いています。

## 参考

- [Terraform ドキュメント](https://developer.hashicorp.com/terraform/docs)
- [Cloudflare Terraform Provider](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs)
- [Cloudflare: Terraform の使い方](https://developers.cloudflare.com/terraform/)
- [OpenTofu](https://opentofu.org/)
