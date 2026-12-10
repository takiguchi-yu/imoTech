---
title: "Cloudflare、全サイトのページ情報を検索・AIサービスへ提供へ　2027年1月開始"
publishedAt: 2026-12-10T18:33:54+09:00
sourceUrl: "https://blog.cloudflare.com/ai-discovery/"
sourceTitle: "Making sites using Cloudflare easier to find"
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/ai-discovery/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/ai-discovery/"
score: 0
comments: 0
tags: ["cloudflare", "ai", "search", "crawling"]
model: "gemini-3.5-flash-lite"
generatedAt: 2026-12-10T09:33:54Z
---

## 元記事の要旨

- Cloudflareは、ネットワークを通過するトラフィックから得られるサイトやページの存在、更新状況などのインサイトを検索やAIサービスに共有する機能を発表しました。
- 2027年1月15日より、すべてのプランの全サイトでデフォルトで有効化され、新しい設定画面からいつでもオフにすることができます。
- 共有されるのはページの存在や変更の有無、アクセスの傾向などのメタデータであり、ページのコンテンツや訪問者の個人情報は含まれません。
- この取り組みにより、リンクをたどりづらい埋もれたページがAIサービスや検索エンジンに発見されやすくなり、無駄なクロールリクエストの削減も目指します。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **小規模なサイトや更新頻度の低いページを検索やAIに見つけてほしいとき**: リンクが張られにくく通常のクローラーに見落とされがちなページでも、Cloudflareのネットワーク上のトラフィックを元にしたインサイトを通じて検索やAIサービスに発見されやすくなります。
- **ボットによる無駄なクロールリクエストやサーバー負荷を減らしたいとき**: ページが変更されていないことや存在しないことを検索・AIサービスが事前に把握できるため、不要なフェッチリクエストをスキップし、サーバーのリソース消費を抑えることができます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **WAF（Web Application Firewall、ウェブアプリケーションファイアウォール）**: ウェブアプリケーションの脆弱性を突く攻撃からサイトを保護するためのセキュリティシステム。
