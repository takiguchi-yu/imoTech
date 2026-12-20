---
title: "OpenCode、Electron廃止で最大100倍高速化　Rust製Runeに刷新"
publishedAt: 2026-12-20T08:58:47+09:00
sourceUrl: "https://opencode.ai/changelog/v2.6.0"
sourceTitle: "Goodbye Electron: Native desktop and web on Rune"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50936753"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/opencode.ai/changelog/v2.6.0"
score: 1034
comments: 625
tags: ["rust", "electron", "desktop", "performance"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-19T23:58:47Z
---

## 元記事の要旨

- OpenCodeはデスクトップ版およびWeb UIを刷新し、従来のElectronとSolidJSからRustベースのRuneフレームワークへ移行しました。
- 起動時のChromium読み込みをなくし、最大100倍の高速化とメモリ消費の削減（タスクマネージャー上でCPU 40MB、GPU 90MB程度）、インストーラーの最大40%軽量化を実現しました。
- プラグイン機構はビルド不要な素のJavaScriptと設定ファイルで拡張可能になり、GUIプラグインのランタイムはPsychoscriptへ移行します。
- 長時間のセッション向けにトークンの自動圧縮機能を追加し、ClaudeモデルやOpenAIモデルでコンテキスト上限や自動最適化が適用されます。

## 議論の論調

### 脱Electronとネイティブ化の潮流を歓迎する意見

Electronによる極端なメモリ消費やアプリの肥大化に不満を抱いていた開発者からは、Rust採用による起動の速さやリソース消費の劇的な改善を歓迎する声が上がっています。Tauriなどと同様に、AIの普及やメモリ価格の上昇を背景に、ネイティブコードへの回帰が進む好例として受け止められています。

### Rustのビルド時間と開発サイクルへの懸念

Rustへの全面移行に対しては、コンパイル時間が極めて長いことやキャッシュによるディスク容量の圧迫が指摘されています。AIエージェントを活用した素早い反復開発や小規模なツール開発においては、GoやTypeScriptと軽量フレームワークを組み合わせる方が現実的ではないかという意見も出ています。

### 独自UI再構築によるアクセシビリティ低下の懸念

既存のWeb技術を捨ててゼロから独自GUIを構築することは、長年Webプラットフォームが培ってきたアクセシビリティ対応やOS標準のUI挙動を損なうリスクがあると懸念されています。真にネイティブを目指すのであれば、各OS標準のUIフレームワークを使うべきではないかとの指摘もあります。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **限られたメモリのリモート開発機でAIコーディングツールを常駐させたいとき**: Electronを廃止しメモリ消費が数十MB程度まで削減されたため、スペックが限られるサーバーやPC環境でも他のプロセスを圧迫せずに長時間起動しておけます。
- **大規模なコード修正でLLMセッションが長引くとき**: トークン数の自動圧縮機能が導入されたため、長大なやり取りでもコンテキスト上限による極端な動作遅延やAPI費用の急騰を抑えながら作業を継続できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **Electron（クロスプラットフォームデスクトップアプリフレームワーク）**: ChromiumとNode.jsを内包し、HTMLやJavaScriptでデスクトップアプリを作る仕組みです。
- **TUI（text user interface、文字表示による操作画面）**: ターミナルやコンソール画面の文字と記号だけで描画・操作を行うUI方式です。
- **MCP（Model Context Protocol、AIモデル接続規約）**: AIアシスタントが外部のツールやデータソースと通信するための標準プロトコルです。
