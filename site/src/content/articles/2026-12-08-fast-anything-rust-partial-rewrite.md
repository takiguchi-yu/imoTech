---
title: "開発者、「fast-anything」を公開　遅い関数だけRust化"
publishedAt: 2026-12-08T16:10:45+09:00
sourceUrl: "https://github.com/EL4CTEO/fast-anything"
sourceTitle: "fast-anything: Don't rewrite it in Rust. Rewrite the 5% that's slow: profile your app, port the hot functions with your coding agent, prove they behave the same. Python, JS/TS, Ruby, Java, Kotlin, Go, PHP, C/C++, C#, R."
source: "github"
discussionUrl: "https://github.com/EL4CTEO/fast-anything"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/EL4CTEO/fast-anything"
score: 6981
comments: 0
tags: ["rust", "profiling", "performance", "ai"]
model: "gemini-3.7-flash"
generatedAt: 2026-12-08T07:10:45Z
---

## 元記事の要旨

- 「fast-anything」は、アプリ全体を書き換えるのではなく、実行時間の大半を占める上位数パーセントの低速な関数だけをプロファイリングによって特定するツールです。
- 特定した関数をClaudeなどのコーディングエージェントを使って自動でRustに移植し、単一関数のクレートとして生成します。
- 最大500件の実呼び出しデータやエッジケースを用いて移植前後の挙動を検証し、一致が確認できた関数だけを差し替えることで安全性を担保します。
- PythonやJavaScript、Go、Java、PHPなど多数の言語に対応しており、テスト結果ではPythonの処理が最大116倍高速化された例などが示されています。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **スクリプト言語のバッチ処理で特定の計算ループが遅いとき**: プロファイラが重い関数を特定し、AI経由で並列化対応のRustへ移植して実引数の記録で検証するため、アプリ全体をRustで書き直す手間をかけずにピンポイントで高速化できます。
- **CIで高速化パッチのデグレや性能低下を防ぎたいとき**: 実際の入力値を使ったリプレイ検証機能とベンチマークが備わっており、出力不一致や期待した速度向上が得られない場合は自動で差し替えを差し戻せます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **プロファイリング（profiling、実行性能測定）**: プログラムを実行してどの関数にどれだけ処理時間がかかっているかを計測し、ボトルネックを突き止める作業です。
- **クレート（crate）**: Rustにおけるコードの配布やコンパイルの基本単位であり、ライブラリや実行バイナリを指します。
- **FFI（foreign function interface、外部関数インターフェース）**: あるプログラミング言語から別のプログラミング言語で書かれたコードを直接呼び出すための仕組みです。
