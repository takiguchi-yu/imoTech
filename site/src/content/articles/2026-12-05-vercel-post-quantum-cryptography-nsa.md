---
title: "米Vercel、耐量子暗号の導入状況を公開　鍵交換を既定で有効化"
publishedAt: 2026-12-05T11:55:06+09:00
sourceUrl: "https://vercel.com/blog/vercels-response-to-the-nsa-guidance-on-post-quantum-cryptography"
sourceTitle: "Vercel’s response to the NSA guidance on post-quantum cryptography"
source: "vercel-blog"
discussionUrl: "https://vercel.com/blog/vercels-response-to-the-nsa-guidance-on-post-quantum-cryptography"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/vercel.com/blog/vercels-response-to-the-nsa-guidance-on-post-quantum-cryptography"
score: 0
comments: 0
tags: ["vercel", "security", "cryptography", "tls"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-05T02:55:06Z
---

## 元記事の要旨

- 米NSA（国家安全保障局）が耐量子暗号への移行を促すガイダンスを発行したことを受け、米Vercelがプラットフォーム全体の耐量子暗号への対応状況と今後の計画を公開しました。
- インバウンドのTLS通信では、従来方式と耐量子暗号を組み合わせたハイブリッド鍵交換アルゴリズム「X25519MLKEM768」を既定で有効化しており、主要ブラウザからの通信を保護しています。
- アウトバウンド通信ではNode.jsランタイムで同暗号に対応済みで、Pythonも更新予定です。TLS証明書は更新時にECDSA P-384へ順次移行し、OIDCトークンもML-DSAなどの耐量子方式へ移行を進めます。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **外部の機密APIと通信するWebアプリを運用するとき**: Node.js 24など最新のマネージドランタイムを使うことで、Vercelからのアウトバウンド通信に自動でハイブリッド耐量子鍵交換が適用されます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **PQC（post-quantum cryptography、耐量子計算機暗号）**: 実用的な量子コンピューターでも容易に解読できないよう設計された暗号アルゴリズムです。
- **NSA（National Security Agency、米国家安全保障局）**: 米国の情報収集や暗号・サイバーセキュリティ基準の策定を担う国防総省の機関です。
- **OIDC（OpenID Connect、認証プロトコル）**: 外部サービス間でユーザーの本人確認や権限委譲を安全に行うための標準仕様です。
