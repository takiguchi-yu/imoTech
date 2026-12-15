---
title: "Gravity Linux、M4 Mac向けアルファ版を公開　Vulkan 1.4やAAAゲームに対応"
publishedAt: 2026-12-16T00:38:35+09:00
sourceUrl: "https://gravitylinux.org/blog/m4-release/"
sourceTitle: "Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50880229"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/gravitylinux.org/blog/m4-release/"
score: 658
comments: 332
tags: ["linux", "apple-silicon", "vulkan", "gaming", "reverse-engineering"]
model: "gemini-3.5-flash-lite"
generatedAt: 2026-12-15T15:38:35Z
---

## 元記事の要旨

- Gravity Linuxは、すべてのM4クラスのデバイスおよびMacBook Neoに向けたアルファ版の提供を開始した。
- Vulkan 1.4やD3D12への対応により、M4 Mac miniで『エルデンリング』などのAAAタイトルが快適に動作する。
- ユーザー空間のオーディオデーモン「beatdropd」を採用した新しいオーディオスタックを搭載している。
- Swiftでゼロから書き直された新しいGUIインストーラーを採用し、信頼性とエラーハンドリングを向上させた。

## 議論の論調

### AIを活用したリバースエンジニアリングと開発手法への評価

従来の手法では数年かかるような複雑なGPUやオーディオドライバの開発において、LLMを活用して急ピッチで成果を出している点を評価する声がある一方で、手動でのクリーンルーム設計を重視する従来プロジェクトとの方針の違いや、法的リスクや品質を懸念する声も挙がっている。

### 既存のMac向けLinuxプロジェクトとの関係性

Asahi Linuxなどの既存プロジェクトの成果や未マージの分岐をベースにしている点について、車輪の再発明ではないかという指摘がある一方、AIを活用して進捗を加速させるフォークの存在意義を認める意見もある。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **M4搭載のMacで最新のLinux環境やゲームを動かしたいとき**: Vulkan 1.4と各種翻訳レイヤーの対応により、M4 Mac上で『エルデンリング』などのAAAタイトルを動作させることが可能です。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **Vulkan 1.4**: 高効率なグラフィックスとコンピュートを制御するためのクロスプラットフォーム対応低レベルAPIのバージョン1.4。
- **FEX**: x86-64アーキテクチャのバイナリをARM64上で実行できるようにするためのCPUエミュレーション／翻訳レイヤー。
