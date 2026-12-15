---
title: "Cloudflare、推論エンジン「Infire」をオープンソースで公開"
publishedAt: 2026-12-16T00:37:23+09:00
sourceUrl: "https://blog.cloudflare.com/open-sourcing-infire/"
sourceTitle: "Open-sourcing Infire: Lessons from building an inference engine in Rust"
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/open-sourcing-infire/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/open-sourcing-infire/"
score: 0
comments: 0
tags: ["rust", "ai", "gpu", "inference"]
model: "gemini-3.5-flash-lite"
generatedAt: 2026-12-15T15:37:23Z
---

## 元記事の要旨

- Cloudflareが、GPU効率の改善とスループットの向上を目的に開発した独自の推論エンジン「Infire」をオープンソースの参照実装として公開した。
- Rustで実装されており、バッチ処理やメモリ管理、CUDAカーネルを直接制御することで、効率的なモデルの実行を可能にしている。
- MetaのLlamaやKimiのモデル対応を進める中で、プリフィル処理とデコード処理を物理的に分離する「PDディスアグリゲーション」機能を実装した。
- 専用の高速ネットワークを介したRDMAによるKVキャッシュの転送や、独立したサーバー構成により、高負荷時の性能向上を実現している。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **大規模なLLMの推論基盤でスループットを改善したいとき**: InfireはRustによるCUDAカーネルやバッチ処理の直接制御により効率的な実行を可能にするため、限られたGPU資源でより多くのリクエストを処理できます。
- **入力と出力で異なる負荷がかかる推論サーバーを効率化したいとき**: プリフィル処理とデコード処理を分離するPDディスアグリゲーション機能を備えており、それぞれの処理フェーズに適したハードウェア構成や独立したスケーリングを行えます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->
