---
title: "開発者、Rust製VS Code「RSCode」公開　442部品中412件で互換"
publishedAt: 2026-12-17T10:48:29+09:00
sourceUrl: "https://github.com/rokartur/rscode"
sourceTitle: "rscode: Visual Studio Code, rebuilt in Rust"
source: "github"
discussionUrl: "https://github.com/rokartur/rscode"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/rokartur/rscode"
score: 11865
comments: 0
tags: ["rust", "vscode", "editor", "opensource"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-17T01:48:29Z
---

## 元記事の要旨

- VS CodeをRustで再実装したプロジェクト「RSCode」が公開されました。macOS、Linux、Windowsに対応し、既存のVS Codeの設定、ショートカット、拡張機能がそのまま利用可能です。
- 対象とするVS Code 1.151.0の442部品のうち、412部品でテストに合格し1対1の互換を達成しています。全677タスク中647タスクが完了し、高い再現度を保っています。
- ネイティブ実装によりElectronやDOM層を刷新した一方で、テレメトリやAI機能、マイクロソフト独自サービスなどは設計方針として意図的に除外されています。
- 多言語対応も進められており、日本語を含む各言語パックにおいて7,000箇所以上のUI表示箇所でVS Codeとの対訳照合が完了しています。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **低スペックなPCでVS Code環境を動かしたいとき**: Electronの代わりにRustネイティブで実装されており、メモリ消費が抑えられているため、リソースが限られた環境でも既存の設定や拡張機能を活用して作業できます。
- **外部通信を制限した安全な開発環境を作りたいとき**: テレメトリ送信やマイクロソフトのクラウドサービスが設計上最初から省かれているため、外部への意図しないデータ流出を防ぐエディタとして導入できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **Electron（デスクトップアプリ開発基盤）**: HTMLやJavaScriptなどのウェブ技術を用いてデスクトップアプリを構築する基盤です。
- **Open VSX（拡張機能レジストリ）**: ベンダー中立でオープンソース運営されている、VS Code用拡張機能の配信プラットフォームです。
