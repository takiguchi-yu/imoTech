---
title: "Cloudflare、時系列の攻撃パターンを検知する自律型WAF発表"
publishedAt: 2026-12-24T10:27:52+09:00
sourceUrl: "https://blog.cloudflare.com/autonomous-waf/"
sourceTitle: "Introducing Autonomous WAF: The attack is in the pattern"
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/autonomous-waf/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/autonomous-waf/"
score: 0
comments: 0
tags: ["cloudflare", "security", "waf", "machine-learning"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-24T01:27:52Z
---

## 元記事の要旨

- 単一リクエストのシグネチャ判定に頼る従来のWAFに対し、IPやツールを切り替えながら低速に脆弱性を探るエージェント型フレームワークによる攻撃が増加しています。
- Cloudflareはこれに対抗し、ゾーン全体のトラフィックを約10分単位で分析して通常時の基準値と照合し、状態を伴う複合的な攻撃を捉える新機能を限定ベータとして公開しました。
- 検知処理は統計的ヒューリスティクス、軽量機械学習モデル、LLMによる検証の3段階で構成され、すべて同社インフラ上のWorkers AIを用いて安全に実行されます。
- 攻撃が確認されると管理者に通知し、IPアドレスに依存せずTLSフィンガープリントなどを組み合わせた遮断ルールを提案して、人間による迅速な適用判断を支援します。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **IPを分散させて低速に脆弱性を探るスキャナーを防ぎたいとき**: 個別には無害な探索リクエストでも、トラフィック全体の時系列パターンから異常を検知し、IPのローテーションに影響されにくいTLS指紋などを組み合わせたルールで遮断できます。
- **レート制限を回避する認証エンドポイントへの攻撃を抑えたいとき**: 制限値に達しないよう巧妙に送られるログイン試行であっても、過去の基準値との乖離や振る舞いの一貫性をモデルが分析し、通常トラフィックへの影響を抑えた対策を迅速に講じられます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **TLSフィンガープリント（TLS fingerprint、暗号化通信の特徴量）**: 通信開始時の暗号スイート等の組み合わせから、接続元の通信ライブラリやツールを識別する情報です。
- **レート制限（rate limit、アクセス頻度の制限）**: 同一送信元からの短時間のアクセス回数を制限し、過剰な負荷や辞書攻撃を防ぐ仕組みです。
- **ASN（Autonomous System Number、自律システム番号）**: インターネット上で独立した経路制御ポリシーを持つ事業者やプロバイダ網を識別する番号です。
