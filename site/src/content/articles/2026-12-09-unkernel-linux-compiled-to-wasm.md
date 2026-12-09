---
title: "開発者、WebAssembly版Linux「unkernel」公開　1秒未満で起動"
publishedAt: 2026-12-09T14:43:56+09:00
sourceUrl: "https://github.com/pithings/unkernel"
sourceTitle: "unkernel: A real Linux kernel, compiled to WebAssembly. It boots to a shell in less than a second."
source: "github"
discussionUrl: "https://github.com/pithings/unkernel"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/pithings/unkernel"
score: 6967
comments: 0
tags: ["linux", "webassembly", "kernel", "aarch64", "javascript"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-09T05:43:56Z
---

## 元記事の要旨

- 「unkernel」は、実MMUを備えた単一のWebAssemblyモジュールとしてLinuxカーネルをコンパイルし、1秒未満でシェルを起動できるOSSプロジェクトです。
- カーネル自体はエミュレーションではなくWasmコードとして直接動作し、システムコールやforkの処理をネイティブに近い速度で実行します。
- ユーザー空間の未変更aarch64バイナリをJITコンパイラ付きで実行可能で、AlpineやDebianの正規パッケージをそのまま導入して動かせます。
- ブラウザ上のWebGL2やWebGPUを通じたGUI描画、Web SerialやWebUSBによる実ハードウェア制御、ネットワーク接続にも対応しています。
- Node.jsや各種ブラウザ環境へLinux環境を直接組み込める、依存性のないTypeScript SDKも同時に提供されています。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **Webブラウザ上で完結するプログラミング学習環境を提供したいとき**: 10MB程度の初期ダウンロードでAlpine Linuxが手元で立ち上がり、実パッケージの追加やPython実行をサーバー不要で安全に提供できます。
- **WebアプリからマイコンやUSB機器のファームウェアを書き込みたいとき**: Web SerialやWebUSBを通じてesptoolやadbなどの標準Linuxツールがゲスト内で直接動くため、専用インストーラなしでハードウェア操作が完結します。
- **クライアント側でLinuxバイナリを含むテスト環境を隔離実行したいとき**: TypeScript SDK経由でNode.jsやブラウザ内に実Linuxカーネルを起動でき、共有メモリやpty端末を通じた入出力テストを高速に回せます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **MMU（memory management unit、メモリ管理機構）**: 仮想メモリと物理メモリのアドレス変換やアクセス保護を担うハードウェア機構です。
- **aarch64（64ビットARMアーキテクチャ）**: ARMの64ビット命令セット仕様で、多くのモバイル端末やサーバーで採用されています。
- **JIT（just-in-time compilation、実行時コンパイル）**: プログラムの実行中にコードを機械語やWasmへ動的に変換し、処理を高速化する手法です。
- **OPFS（Origin Private File System）**: Webブラウザがサイト専用の高速かつプライベートなファイルアクセスを提供するストレージ機能です。
