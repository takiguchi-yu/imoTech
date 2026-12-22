---
title: "Cloudflare、クローラー要求の32％が無駄と報告　検索用で頻発"
publishedAt: 2026-12-22T11:43:01+09:00
sourceUrl: "https://blog.cloudflare.com/crawler-waste-freshness/"
sourceTitle: "So much crawling goes to waste. We looked at how to make it smarter."
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/crawler-waste-freshness/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/crawler-waste-freshness/"
score: 0
comments: 0
tags: ["cloudflare", "web-crawler", "bot", "caching"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-22T02:43:01Z
---

## 元記事の要旨

- Cloudflareが自社ネットワークを通過する正規クローラーを調査したところ、全リクエストの32％が以前と同一内容を取得する無駄な巡回であることが判明しました。
- 無駄なアクセスのうち約4割は同一URLを1分以内に再要求するループ現象で、上位100組のクローラーとサイトの組み合わせだけでループ全体の51％を占めていました。
- 最新状態を保つ必要がある検索用クローラーは要求の3分の1が重複しており、一度きりの収集が多いAIモデル学習用クローラー（17％）に比べて約2倍の頻度で無駄が生じています。
- 静的ファイルはキャッシュで保護される一方、Webページは動的生成される都合上、無駄なリクエストの79％がオリジンサーバーまで到達して負荷を与えています。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **ボット巡回によるオリジンサーバーの負荷を下げたいとき**: Webページへの無駄な巡回の79％がサーバーへ直接届いているため、適切なキャッシュ設定や条件付きリクエストへの応答を整備して無駄なHTML再生成を防げます。
- **自社開発のクローラーの巡回効率を改善したいとき**: 1分以内の過剰な再試行ループやrobots.txtの頻繁な再取得を避ける実装に改めることで、クロール制限にかかるリスクを回避しつつ収集効率を高められます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **robots.txt**: クローラーに対してサイト内のどのURLの巡回やインデックスを許可するかを指示する設定ファイルです。
- **304 Not Modified**: 前回の取得から内容が更新されていないことを伝え、データの再転送を省くためのHTTP状態コードです。
- **content fingerprint（コンテンツ指紋）**: ページ本文の特徴から算出した識別値で、HTMLの細かな差分を除外して本文の変化だけを検知する技術です。
