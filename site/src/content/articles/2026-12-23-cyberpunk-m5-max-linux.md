---
title: "開発者、M5 Max搭載MacBookのLinuxで「Cyberpunk 2077」70fps動作を報告"
publishedAt: 2026-12-23T10:29:33+09:00
sourceUrl: "https://weirdware.io/aurora/cyberpunk-performance.html"
sourceTitle: "Cyberpunk 2077 playable at 70fps on Linux on M5 Max MacBook"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50960211"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/weirdware.io/aurora/cyberpunk-performance.html"
score: 450
comments: 284
tags: ["linux", "apple-silicon", "gaming", "proton", "benchmark"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-23T01:29:33Z
---

## 元記事の要旨

- M5 Maxを搭載したMacBook Pro上のLinux環境において、DirectX 12対応ゲーム「Cyberpunk 2077」を実行した詳細なベンチマークログが公開されました。
- 解像度1024×768、1280×720、3840×2160（4K）の各設定で、平均フレームレートや最小フレームレートの推移が記録されています。
- レンダリングキューの調整やCPUスケジューラ、Protonの設定、AMD FSR 3.1によるフレーム生成など、多岐にわたる設定変更下での性能差が検証されています。

## 議論の論調

### ゲーム機としてのMacに対する割高感と性能の疑問

コメントでは、純粋にゲーム用途として見るとMacBook Proは非常に高価であり、同等の予算があれば高リフレッシュレートのOLEDディスプレイや高性能GPUを備えたWindowsノートPCを選んだ方が優れた体験を得られるという批判的な意見が多く寄せられました。

### 1台で作業とゲームを兼用できる実用性への評価

ゲーム専用PCを別に購入したくないユーザーからは、開発やローカルAIモデルの運用に普段使っているメインマシン上でAAAタイトルが動作すること自体を高く評価する声が集まりました。デスク上の省スペース化や持ち運びの簡素化といった実用面でのメリットが強調されています。

### 業務端末でのゲーム利用やセキュリティを巡る議論

企業支給のノートPCでゲームを遊ぶリスクやMDMなどの管理制限について懸念が示される一方、自前で購入した高機能端末を様々な用途に活用したい層との間で運用の現実性を巡る議論が交わされました。専用機を複数持たない身軽さを好むユーザーからの支持も見られます。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **Apple Silicon上でLinuxゲーム環境を構築したいとき**: M5 MaxとLinux環境の組み合わせにおける各種描画設定や最適化の効果がログで確認できるため、Protonやドライバの設定を詰める参考資料として活用できます。
- **1台のMacで開発業務と重量級ゲームを両立したいとき**: 高性能MacBookの計算能力を活かしてWindows機を買い足さずに済むか、実際のフレームレートの数値を元にプレイアビリティを判断する材料になります。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **FSR（FidelityFX Super Resolution、AMDの超解像・フレーム生成技術）**: ゲームの描画解像度を抑えて負荷を下げつつ、高画質化やフレーム補間を行ってFPSを高める技術です。
- **Proton（Valveが開発したWindows互換レイヤー）**: Linux上でWindows向けゲームを動作させるための互換ソフトウェア群です。
- **vkd3d（DirectX 12をVulkanへ変換するライブラリ）**: DirectX 12のAPI呼び出しをVulkanに変換し、Linux環境での描画を可能にするツールです。
