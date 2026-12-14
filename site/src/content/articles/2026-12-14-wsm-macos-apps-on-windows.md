---
title: "WSM、Windows上でmacOSアプリを実行可能に　Xcodeやシミュレータ対応"
publishedAt: 2026-12-14T18:34:37+09:00
sourceUrl: "https://github.com/mxhm11cr/WSM"
sourceTitle: "WSM: Run macOS apps on Windows in their own windows. WSM manages the runtime, with Xcode, iOS Simulator, USB device forwarding and desktop integration. macOS 27 support is experimental."
source: "github"
discussionUrl: "https://github.com/mxhm11cr/WSM"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/mxhm11cr/WSM"
score: 7379
comments: 0
tags: ["macos", "windows", "virtualization", "xcode", "qemu"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-14T09:34:37Z
---

## 元記事の要旨

- WSM（Windows Subsystem for macOS）は、WSLに着想を得て開発された仮想化環境マネージャーで、Windowsデスクトップ上でmacOSアプリを個別ウィンドウとして並べて実行できます。
- タスクバーへのアプリアイコン統合やスタートメニューショートカット、クリップボード共有、Windowsドライブへのアクセスに対応し、約60fpsの描画ストリーミングを実現しています。
- 仮想GPUを通じたMetalグラフィックス処理をサポートし、初回起動の自動セットアップを含むXcodeワークフローやiOS Simulatorの動作に対応しています。
- Windows 10および11のx64環境とARM64環境に対応しており、初期セットアップ時にはmacOSインストーラーをAppleから自動でダウンロードして構築を行います。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **Windows端末でiOSアプリの開発や画面検証を行いたいとき**: WSMがXcodeのセットアップやiOS Simulatorの実行を支援するため、Mac実機を常時立ち上げることなく手元のWindowsデスクトップ内でアプリのビルドと動作確認が行えます。
- **macOS専用のツールをWindowsデスクトップと併用したいとき**: クリップボード共有やWindowsドライブへの参照が維持されるため、GarageBandやmacOSユーティリティをWindowsアプリと並行してシームレスに操作できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **WSM（Windows Subsystem for macOS、Windows向けmacOSサブシステム）**: Windows上でmacOSのランタイムを管理し、Macアプリをネイティブ風にウィンドウ表示する仮想化環境です。
- **WHPX（Windows Hypervisor Platform、Windowsハイパーバイザープラットフォーム）**: 外部の仮想化ソフトがWindows標準のハイパーバイザーを利用してCPUアクセラレーションを行うためのAPIです。
- **TCG（Tiny Code Generator、極小コード生成器）**: QEMUに搭載されている動的コード変換機能で、異なるCPUアーキテクチャをソフトウェア上でエミュレーションします。
