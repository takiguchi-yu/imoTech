---
title: "Cloudflare、1億件超の証明書を前倒し再発行　ブラウザの暗号廃止に対応"
publishedAt: 2026-12-14T18:31:58+09:00
sourceUrl: "https://blog.cloudflare.com/pq-your-domain/"
sourceTitle: "Ahead of the deadline: How Cloudflare is upgrading your domain's cryptography"
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/pq-your-domain/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/pq-your-domain/"
score: 0
comments: 0
tags: ["cryptography", "tls", "security", "cloudflare"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-14T09:31:58Z
---

## 元記事の要旨

- 米政府やNISTによる耐量子暗号への移行要請を受け、主要ブラウザやWindowsが2027年2月から3月にかけてP-256楕円曲線を用いた認証局証明書を無効化することを決定しました。
- Cloudflareは各社の失効期限に先立ち、同社が管理する1億件超の証明書を2027年1月15日までにP-384を用いたチェーンへ早期に一括再発行します。
- P-384への移行に伴うECDSA署名の計算負荷増大を抑えるため、BoringSSL向けに最適化コードを開発し、署名処理を汎用実装比で14倍に高速化してオープンソースへ提案しました。
- 独自証明書をアップロードしている利用者は2027年2月23日までに自己更新が必要ですが、Cloudflare管理の証明書を使っている利用者は追加作業なしで保護されます。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **Cloudflare経由で自社Webサービスを運用しているとき**: マネージド証明書を利用していれば自動で新仕様へ更新されますが、持ち込みの独自証明書がある場合は2027年2月の失効期限までにP-384等へ差し替える必要があります。
- **TLS終端サーバーの暗号処理による負荷を抑えたいとき**: BoringSSLにP-384向け最適化パッチが取り込まれれば、安全性の高い長鍵長へ移行しても署名処理が14倍高速化され、サーバーCPUの過剰な消費を防ぐことができます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **PQC（post-quantum cryptography、耐量子暗号）**: 量子コンピュータでも解読が困難とされる次世代の公開鍵暗号技術の総称です。
- **P-256（256ビットの楕円曲線暗号規格）**: TLS通信で広く普及してきた公開鍵暗号ですが、計算上の弱点が判明し無効化が進められています。
- **P-384（384ビットの楕円曲線暗号規格）**: P-256より長い鍵長を持つ規格で、耐量子証明書が実用化されるまでの安全な代替として用いられます。
