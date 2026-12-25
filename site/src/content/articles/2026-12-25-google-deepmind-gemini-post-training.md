---
title: "Google DeepMind、Gemini開発体制を公開　10万人の社内データで改善"
publishedAt: 2026-12-25T10:51:11+09:00
sourceUrl: "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/"
sourceTitle: "Google got Gemini back to the frontier"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=51012173"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/"
score: 489
comments: 254
tags: ["gemini", "llm", "machine-learning", "google"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-25T01:51:11Z
---

## 元記事の要旨

- Google DeepMindでGeminiの事後学習を率いるメルビン・ジョンソン氏が、エージェント型コーディングへの対応に向けて基盤モデル、強化学習、TPU基盤を再構築した経緯を明かしました。
- 同社は10万人以上の社内エンジニアをエージェント優先の開発環境に移行させ、日々の業務で発生した問題やブラインドテストの結果を即座にモデルの訓練タスクへ反映させています。
- 新モデル「Gemini Neon」では早すぎる作業中断を43%、指示を超えた過剰介入を13%削減し、思考プロセスを監視可能に保つことで安全性を確保したと説明しています。
- 軽量モデル「Gemini Helium」は、出力トークン数を40%以上削減しながら知能スコアを維持し、Neonなどの上位モデルと連携する並列サブエージェントとして設計されています。

## 議論の論調

### 社内エンジニア10万人規模の学習基盤に対する評価

Googleが10万人規模のエンジニア実務データを使ってモデルを評価・強化学習できる環境は、他社には真似できない大きな優位性であると評価されました。一方で、競合ラボも同様のA/Bテストを実施しており、具体的な技術的知見が十分に共有されていないとの不満も上がりました。

### Gemini各モデルの実務性能と競合比較

Gemini NeonやHeliumについて、アルゴリズム開発や低レベル最適化、業務ワークフローなどでClaudeやOpenAIの最新モデルより優れていると評価する報告がある一方、一般的な推論や数学問題の解決能力、トークン単価の面では依然として競合が先行しているという意見もあり、評価が分かれています。

### 公開されたインタビュー文体に対する疑念

公開されたVPの回答がAI生成テキスト特有のリズムや定型句に酷似していると指摘され、検出ツールでAI生成と判定されたことを根拠に、内容の具体性や信憑性を疑うコメントが多数寄せられました。一方で、企業の洗練された広報文書としては一般的な表現に過ぎないという擁護も見られました。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **開発チームで並列コード生成やレビューを低コストに走らせたいとき**: Gemini Heliumの出力トークン削減と20〜30%のコスト削減効果により、上位モデルが設計したタスクの調査やコード修正を並列サブエージェントとして大量に回せます。
- **AIによる勝手なコード改変や中途半端な停止を減らしたいとき**: Gemini Neonが作業放棄を43%、指示外の過剰介入を13%抑え込む調整を受けているため、開発者の意図から逸脱しない正確なコード編集作業を期待できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **RL（reinforcement learning、強化学習）**: モデルに行動の結果としての報酬を与え、望ましい振る舞いを学ばせる学習手法です。
- **TPU（Tensor Processing Unit、機械学習専用プロセッサ）**: Googleが独自開発した、大規模な機械学習の計算処理を高速に行うための専用半導体です。
- **サブエージェント**: 主モデルの指示を受け、特定の調査やコード記述などの小さなタスクを並列で実行する補助AIです。
