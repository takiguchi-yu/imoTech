---
title: "Vercel、AI SDK 7.1 を公開　長期実行エージェント制御を強化"
publishedAt: 2026-12-06T11:21:09+09:00
sourceUrl: "https://vercel.com/blog/ai-sdk-7-1"
sourceTitle: "AI SDK 7.1"
source: "vercel-blog"
discussionUrl: "https://vercel.com/blog/ai-sdk-7-1"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/vercel.com/blog/ai-sdk-7-1"
score: 0
comments: 0
tags: ["vercel", "ai-sdk", "agent", "llm", "typescript"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-06T02:21:09Z
---

## 元記事の要旨

- Vercel は AI SDK 7.1 をリリースしました。大規模な長期実行タスクやループを管理するための制御機能を追加し、実行中のターン方向修正やエラーからの復旧、大規模ツールセットへの拡張などに対応しています。
- Cursor や GitHub Copilot など 5 つのハーネスアダプターを新たに追加したほか、Codex の実行中に指示を割り込ませるステアリング機能や、モデル非依存の Bash・Web 取得ツールを導入しました。
- 単一の呼び出しで複数の分類やスコアリングを型安全に処理する experimental_decide や、テキスト・画像生成をバックグラウンドで実行するバッチ処理 API などの新機能を追加しました。
- リリース方針が定期化され、1 年に 1 回のメジャーリリースと、1 月を除く毎月のマイナーリリースを行うスケジュールに移行することが発表されました。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **開発支援エージェントを自社ツールに組み込むとき**: Cursor や GitHub Copilot のハーネスが正規化されているため、実行レイヤーを書き換えることなく統一的な API で制御できます。
- **問い合わせ内容のトリアージを自動化したいとき**: experimental_decide により、対応部署の選択や重要度スコアの判定を 1 回のモデル呼び出しで型安全に取得し、条件分岐に活用できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **ハーネス（agent harness、エージェント実行環境）**: エージェントのセッションやツール実行、イベント処理を統一的に管理・仲介するための枠組みです。
- **ステアリング（steering、途中指示）**: モデルが処理を実行している最中に、完了を待たずに新たな指示を割り込ませて軌道修正する機能です。
