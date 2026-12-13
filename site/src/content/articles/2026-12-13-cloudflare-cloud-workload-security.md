---
title: "Cloudflare、クラウドAPI変更を事前遮断する「CWS」を公開"
publishedAt: 2026-12-13T18:07:14+09:00
sourceUrl: "https://blog.cloudflare.com/introducing-cloud-workload-security/"
sourceTitle: "Introducing Cloud Workload Security: A policy check before cloud changes"
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/introducing-cloud-workload-security/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/introducing-cloud-workload-security/"
score: 0
comments: 0
tags: ["cloudflare", "security", "aws", "devops", "rego"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-13T09:07:14Z
---

## 元記事の要旨

- 従来のクラウドセキュリティツールはデプロイ後に誤設定を検知するため、リスクが露呈する期間が生じる課題がありました。Cloudflareはこの課題に対し、APIリクエストの経路に直接セキュリティ検査を挟み込む仕組みを提案しています。
- 新機能「Cloud Workload Security（CWS）」はローカルプロキシとして動作し、AWS、Google Cloud、CloudflareのAPI呼び出しを監視します。ポリシーに違反した操作をインラインで即座に遮断し、開発者に修正フィードバックを返します。
- CWSはCLIやTerraform、SDKなどのデプロイ手段を問わず、最終的なAPI要求レベルで共通のポリシーを一元適用します。これにより、インフラ作成前に誤設定を根本から防ぐことが可能になります。
- また、実行時ワークロードが外部APIを呼ぶ際にも、送信先アカウントが承認済みかを検証して不正なデータ送信を阻止します。ポリシー記述にはOpen Policy Agentで採用されているRego言語を使用します。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **クラウドインフラの公開設定ミスをCI/CDで未然に防ぎたいとき**: ローカルプロキシがAPI呼び出しをインライン評価するため、Terraform実行時などに危険な権限やパブリック設定を含む要求を即座に遮断し、修正指示を返せます。
- **侵害されたサーバーからの不正な別アカウントへのデータ送出を防ぎたいとき**: 実行時のワークロードが行うAPI呼び出しの宛先アカウントを検証できるため、正規の認証情報を使った別組織アカウントへの不正なデータ持ち出しをAPIレベルで阻止できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **IAM（Identity and Access Management、認証・認可管理）**: クラウド上のリソースに対して、誰がどのような操作を行えるかを集中管理する仕組みです。
- **SIEM（Security Information and Event Management、セキュリティ情報イベント管理）**: サーバーやネットワーク機器のログを一元収集し、不審な挙動の分析やインシデント検知を行うシステムです。
- **Rego（レゴ）**: 認可ポリシーを宣言的に記述するためにOpen Policy Agentで使われるポリシー言語です。
