---
title: "Google、AI の消費トークンを半減させる「SpannerCG」公開"
publishedAt: 2026-12-23T10:47:35+09:00
sourceUrl: "https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner"
sourceTitle: "Google releases an open-source tool that reduces coding agent token usage"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50967147"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner"
score: 116
comments: 35
tags: ["ai", "mcp", "spanner", "llm", "devtools"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-23T01:47:35Z
---

## 元記事の要旨

- Google は、AI コーディングエージェントのトークン消費を抑えるオープンソースツール「Spanner code graph（SpannerCG）」を発表しました。
- リポジトリの構文構造やシンボル定義、呼び出し関係を Spanner 上でグラフ化し、Model Context Protocol（MCP）経由でエージェントに提供します。
- 従来のファイル走査をピンポイントなグラフ検索に置き換えることで、ベンチマークにおいてトークン消費を最大 50%、ツール呼び出しを最大 65% 削減できたと主張しています。
- CI/CD パイプラインで差分インデックスを作成し、ソースコード自体は手元に残したままメタデータのみを Spanner で一元管理する構成をとります。

## 議論の論調

### 既存のコード検索ツールとの重複や新規性への疑問

Sourcegraph をはじめとする既存のコードインデックス技術や SCIP プロトコルの活用例が既に存在しており、新奇性のある発表ではないという指摘が多く寄せられました。また、同様の試みを行うオープンソースプロジェクトが多数リストアップされています。

### Spanner をバックエンドに採用する必然性

コードグラフのサイズは比較的小さく収まる傾向があるため、SQLite などの軽量なローカル環境で十分であり、運用負荷やコストの高いクラウドの Spanner を強制する必要性に疑問の声が上がっています。早速 SQLite 向けにフォークする動きも見られました。

### エージェントの探索精度向上と実際の効果に対する見解

コードの探索精度が上がりトークンを節約できるアプローチ自体は歓迎されたものの、最近の高精度なモデルでは過剰な外部ツールを与えずに素直に探索させたほうが成果が良いという経験談や、実運用での節約効果は限定的ではないかという懐疑的な見方も示されました。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **大規模リポジトリでコーディング AI のトークン課金を抑えたいとき**: SpannerCG を CI/CD で導入してリポジトリ構造を事前インデックス化することで、エージェントが無駄な全文走査を行わずにピンポイントでコード位置を特定できるようになり、ターンごとのトークン消費を削減できます。
- **複数マイクロサービスに跨がる影響範囲を正確に把握したいとき**: Spanner 上に構築された呼び出しグラフと依存関係を活用することで、ローカルに全コードをチェックアウトせずとも関数変更の影響先や実行すべきテスト群を AI に提示させることができます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **MCP（Model Context Protocol）**: AI モデルが外部のツールやデータソースと安全に対話するための標準通信規格です。
- **SCIP（Source Code Intelligence Protocol）**: プログラムのシンボルや定義、参照関係を表現するための言語非依存なインデックス形式です。
- **blast-radius（影響範囲）**: コードの変更が依存する他の関数やサービスへ及ぼす影響の広がりを指します。
