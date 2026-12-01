---
title: "erKam Yaman、コードベースの Rust 移行ツール「rust-anything」公開"
publishedAt: 2026-12-01T18:57:21+09:00
sourceUrl: "https://github.com/erkamyaman/rust-anything"
sourceTitle: "rust-anything: Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin and PowerShell."
source: "github"
discussionUrl: "https://github.com/erkamyaman/rust-anything"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/erkamyaman/rust-anything"
score: 12305
comments: 0
tags: ["rust", "migration", "cli", "testing"]
model: "gemini-3.5-flash-lite"
generatedAt: 2026-12-01T09:57:21Z
---

## 元記事の要旨

- TypeScript、Python、Go、Javaなど複数の言語で書かれたアプリケーションを、少しずつRustへ書き換えるためのツール「rust-anything」が公開されました。
- オリジナルのコードの動作を記録し、書き換えたRust製コードが同等の振る舞いをするかを各ステップで自動検証しながら移行を進めることができます。
- Jestやpytestなどの既存のテストスイートからテストケースを取り込んで記録に利用する機能や、時計や乱数を固定してテストの再現性を高める仕組みを備えています。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **Node.js製アプリケーションの一部をパフォーマンス改善のためにRustへ置き換えたいとき**: 既存のTypeScriptコードの振る舞いを記録してゲートとして利用できるため、動作仕様を維持したまま安全に部分的な書き換えと検証を行えます。
- **Pythonで書かれた重い処理を安全にRustへ移行したいとき**: 既存のpytestのテストケースをそのまま記録に流用できるため、移行先が元のコードと同じ入出力や例外の型を返すかを確実に検証しながら進められます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->
