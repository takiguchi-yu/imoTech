---
title: "開発者、M4 Macで旧Mac OS動く「Ptolemy」公開"
publishedAt: 2026-12-18T09:46:37+09:00
sourceUrl: "https://github.com/dadanobel/ptolemy"
sourceTitle: "Ptolemy – A 3D-accelerated Mac OS 9 and X emulator for Apple Silicon"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50866006"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/dadanobel/ptolemy"
score: 121
comments: 40
tags: ["macos", "emulator", "apple-silicon", "powerpc", "metal"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-18T00:46:37Z
---

## 元記事の要旨

- PtolemyはApple Silicon上でMac OS 9.2.2およびMac OS X 10.2〜10.5を動作させるオープンソースのエミュレータです。
- PowerPCコードをARM64に変換してHypervisor.frameworkで実行し、RadeonやVoodoo 5の描画処理をMetal経由でGPU処理します。
- M4搭載MacBook Air上のベンチマークでは実機の最速Power Mac G4の約5〜6倍のスコアを記録し、3Dゲームも高フレームレートで動作します。
- クリップボード共有、ファイルのドラッグ＆ドロップ、現在Webの閲覧を可能にするゲートウェイなど現代のmacOSと親和する機能を備えています。

## 議論の論調

### AIを活用したコード生成の是非と受容

開発者がAIを用いた開発について公開書簡を添えている点に対し、個人の趣味プロジェクトにおいてAIの支援を活用するのは合理的であり謝罪する必要はないと肯定する声が多く寄せられました。一方で、AI生成コードに対するコミュニティの冷ややかな反応を警戒する心理への共感も示されています。

### Mac OS 9の近代化や現代環境への復権の現実味

Mac OS 9の軽快で合理的なデスクトップ環境を現代のアプリ基盤として使いたいという要望が出た一方、当時のOSはメモリ保護やプリエンプティブマルチタスクを欠いており実用は困難という反論や、A/UXのようなUnixベース環境を起点にすべきだという技術的考察が交わされました。

### コード署名やセキュリティ要件への対応方針

Appleの開発者証明書による正式な署名がなされておらずGatekeeperの警告が出ることについて、オープンソースプロジェクトであれば手動で属性解除やビルドを行えば十分とする意見と、一般の導入しやすさや真正性確認のために署名を望む意見に分かれました。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **PowerPC向けの古いMac用ゲームをApple Silicon上で遊びたいとき**: RadeonやVoodoo 5のエミュレーションがMetal上で高速動作するため、実機よりも高いフレームレートや解像度でClassic環境や初期OS Xの3Dゲームを楽しめます。
- **当時のMac OS環境を正確に再現してレガシー検証を行いたいとき**: 無改造の公式OSイメージをそのままインストールでき、実機と同じOSドライバやカーネルが動くため、実環境と乖離のない動作確認が手元のMacで行えます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **Metal（Appleの低水準グラフィックスAPI）**: Appleプラットフォーム上でGPUを直接効率よく制御するための仕組みです。
- **プリエンプティブマルチタスク**: OSが各プロセスのCPU割り当てを強制管理し、特定ソフトの停止が全体に波及しない方式です。
- **Hypervisor.framework**: macOS上でカーネル拡張なしに仮想CPUを直接制御し、仮想化を行うための開発用機能です。
