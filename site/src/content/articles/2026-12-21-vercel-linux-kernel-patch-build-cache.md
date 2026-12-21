---
title: "Vercel、Linuxカーネル修正でビルド初期化をP99で14秒短縮"
publishedAt: 2026-12-21T09:27:51+09:00
sourceUrl: "https://vercel.com/blog/patching-the-linux-kernel-for-99-faster-build-cache-initialization"
sourceTitle: "Patching the Linux kernel for 99% faster build cache initialization"
source: "vercel-blog"
discussionUrl: "https://vercel.com/blog/patching-the-linux-kernel-for-99-faster-build-cache-initialization"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/vercel.com/blog/patching-the-linux-kernel-for-99-faster-build-cache-initialization"
score: 0
comments: 0
tags: ["linux", "kernel", "performance", "vercel", "squashfs"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-21T00:27:51Z
---

## 元記事の要旨

- Vercelのビルド基盤で、定期的なLinuxカーネル更新後にビルドキャッシュの復元時間がミリ秒単位から数秒へと大幅に悪化する性能低下が発生しました。
- 調査の結果、Linux 6.15以降のループデバイスへのファイル接続処理において、メモリ上の未書き込みデータをディスクへ強制同期する変更が原因と判明しました。
- Vercelのビルド環境ではページキャッシュからの直接読み出しで十分であり、ダウンロード直後のSquashFSイメージをディスクへフラッシュする待機は不要でした。
- 同社はこの不要なフラッシュ処理を解消する修正パッチを作成してアップストリームへ提案し、ビルド初期化時間を平均2.3秒、P99で14秒短縮させました。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **短命なVMでダウンロードしたディスクイメージを即時マウントするとき**: 使い捨ての環境でループデバイス経由でイメージを読み出す構成において、不要なディスク書き戻し待機をスキップすることで初期化時間を大幅に短縮できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **loop device（ループデバイス、通常ファイルを擬似ディスクとして扱う機構）**: ファイルシステムイメージなどの単一ファイルを、物理ディスクのようにマウントして直接読み書き可能にするLinuxの機能です。
- **SquashFS（圧縮読み取り専用ファイルシステム）**: 高い圧縮率を持つ読み取り専用のファイルシステムで、展開不要でマウントして即座にオンデマンドでファイルを読める特徴があります。
- **page cache（ページキャッシュ、メモリ上に保持されるファイルデータのキャッシュ）**: LinuxカーネルがディスクI/Oを高速化するために、読み書きしたファイルデータを主記憶上に保持しておく仕組みです。
- **P99（99パーセンタイル、全体を小さい順に並べた99%目の値）**: 全処理のうち極端に遅い上位1%を除く大半が収まる境界値で、テールレイテンシの指標として使われます。
