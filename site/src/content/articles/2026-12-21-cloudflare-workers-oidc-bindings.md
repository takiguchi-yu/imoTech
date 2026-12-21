---
title: "Cloudflare、Workers向けに認証情報を隠すOIDCバインディング公開"
publishedAt: 2026-12-21T09:26:51+09:00
sourceUrl: "https://blog.cloudflare.com/oidc-workers-bindings/"
sourceTitle: "You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers"
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/oidc-workers-bindings/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/oidc-workers-bindings/"
score: 0
comments: 0
tags: ["cloudflare", "oidc", "security", "serverless", "aws"]
model: "gemini-3.7-flash"
generatedAt: 2026-12-21T00:26:51Z
---

## 元記事の要旨

- 静的なAPIキーや標準OIDCでは、アプリや中継プロキシのメモリ上にトークンが残るため、誤ったログ出力やSSRF、サプライチェーン攻撃による漏洩リスクが依然として存在します。
- CloudflareはWorkersランタイムの新機能として、コードから認証トークンを完全に隔離する「federated_credentials」と「oidc_tokens」の2つのバインディングをオープンベータで公開しました。
- federated_credentialsを利用すると、Workerは認証情報を一切保持せず、ランタイム側がOIDC署名やトークン交換、AWS SigV4署名などを自動処理して外部通信を実行します。
- 初期サポートとしてAWS、Google Cloud、Anthropic、OpenAIに対応しており、静的キーやサイドカープロキシを用意することなく安全な外部連携を可能にします。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **WorkersからAWS S3などのリソースへ安全にアクセスしたいとき**: federated_credentialsでIAMロールと連携することで、静的アクセスキーをWorker環境変数に置かずにSigV4署名付き通信を行えます。
- **外部の生成AIサービスと連携するアプリでAPIキー漏洩を防ぎたいとき**: AnthropicやOpenAIへのリクエストをバインディング経由で送ることで、万一コードや依存パッケージが侵害されてもメモリからキーを読み取られません。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **OIDC（OpenID Connect、ID連携の標準プロトコル）**: 外部サービス間で安全に認証情報をやり取りし、ワークロードの身元を証明する仕組みです。
- **SigV4（Signature Version 4、AWS署名形式）**: AWS APIへのリクエストを認証し、改ざんを防ぐために暗号化ハッシュを付与する署名方式です。
- **エグレスプロキシ（egress proxy、外向き通信プロキシ）**: 内部環境から外部インターネットへの発信トラフィックを一元管理し、認証情報を注入する中継機能です。
