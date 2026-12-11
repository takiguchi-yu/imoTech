---
title: "英AI安全研究所、Kimi K3.1 Proのサイバー攻撃性能がClaude Mythos 5と同等であると発表"
publishedAt: 2026-12-11T19:59:26+09:00
sourceUrl: "https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges"
sourceTitle: "Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50826435"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges"
score: 454
comments: 156
tags: ["ai", "cybersecurity", "llm", "open-weight", "benchmark"]
model: "gemini-3.5-flash-lite"
generatedAt: 2026-12-11T10:59:26Z
---

## 元記事の要旨

- 英AI安全研究所（AISI）は、オープンウェイトモデルの攻撃的サイバータスクにおける性能評価結果を発表した。
- Moonshot AIのKimi K3.1 Proは、新規構築した3つのサイバー演習において、AnthropicのClaude Mythos 5と同等の性能を示した。
- Kimi K3.1 Proはタスクに対して一度も拒否応答を示さず、ジェイルブレイクや重みの改変をすることなくAPI経由でそのまま使用できた。
- 両モデルとも、リアルタイムのアンチウイルス回避やベースラインのセキュリティ制御を備えた小規模な模擬ネットワークの自動攻撃に成功した。

## 議論の論調

### モデルのバージョン管理や比較の妥当性に疑問の声

Anthropic側のモデルが頻繁に更新されたり挙動が変わったりするため、公開時点が異なるモデル同士の直接比較には不確実性があるという指摘がなされた。また、ベンチマークテストの環境固定や決定論的な評価手法の重要性が議論されている。

### オープンウェイトモデルの性能向上に対する評価と懸念

中国発のオープンウェイトモデルが米国のフロンティアモデルと同等の水準に到達していることに対し、コスト削減やプライバシー保護の観点から歓迎する声がある一方で、高度なサイバー攻撃能力がオープンに利用可能になることへの安全性の懸念が示されている。

### サイバー攻撃を自律実行するAIリスクの捉え方

AIが自律的にインフラを破壊するような終末論的シナリオに対しては現実的ではないとする意見がある一方で、小規模企業を標的とした自動化された攻撃や、国家・組織を狙ったコスト効率の高い攻撃手法として現実的な脅威になり得るという議論が行われた。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **自社システムのセキュリティ耐性を検証したいとき**: リアルタイムのアンチウイルスやベースライン制御を突破する自律的な攻撃手順をAIにシミュレートさせることで、組織のネットワークにおける弱点を事前に特定し、基本的なセキュリティ対策を強化することができます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **AISI（Artificial Intelligence Security Institute、人工知能安全研究所）**: フロンティアAIモデルの安全性を評価・研究するために設立された英国の政府機関。
- **オープンウェイト（open weight）**: モデルの重みパラメータが一般に公開されており、誰でもダウンロードして実行や改変ができるAIモデルのこと。
- **サイバー演習（cyber range）**: サイバー攻撃や防御のスキルをテスト・訓練するために構築された、模擬的なネットワーク環境。
