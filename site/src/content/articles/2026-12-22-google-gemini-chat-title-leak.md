---
title: "GoogleのAI「Gemini」、全ユーザーのチャット生成タイトルが流出する不具合"
publishedAt: 2026-12-22T11:46:52+09:00
sourceUrl: "https://paul.koeck.dev/writeups/gemini-chat-titles"
sourceTitle: "I got a live feed of everyone's Gemini chat titles"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50980867"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/paul.koeck.dev/writeups/gemini-chat-titles"
score: 846
comments: 221
tags: ["google", "gemini", "security", "idor", "websocket"]
model: "gemini-3.5-flash-lite"
generatedAt: 2026-12-22T02:46:52Z
---

## 元記事の要旨

- GoogleのAIチャットアプリ「Gemini」において、チャット生成中のタイトルがリアルタイムで外部に配信される不具合が確認されました。
- ブラウザがリアルタイム更新を受け取るための仕組みである「Punctual」の購読設定において、認証情報を外した状態でも他ユーザーのイベントを受信できる状態になっていました。
- イベントのパス部分には生成中のチャットタイトルやユーザーを識別するIDが含まれており、認証なしで他人のチャット活動が垣間見える状態でした。
- 発見者がGoogleに報告を行い、約70日後に修正が適用されたことが確認されています。

## 議論の論調

### 重大なプライバシー侵害に対する修正や対応の遅さへの疑問

他人のチャットタイトルが外部から見えてしまうという重大な欠陥が修正までに 70 日以上かかった点や、巨大企業における組織の管理体制やコードレビューのあり方に対して多くの懸念や批判の声が上がりました。

### バグ報奨金の金額設定やセキュリティ研究を巡る議論

今回の脆弱性発見に対して支払われた報奨金の額が適切かという点や、企業がセキュリティ研究者を扱う際の姿勢、意図せず法的なリスクに直面する可能性について議論が交わされました。

### リアルタイム通信機構におけるアクセス制御の難しさ

WebChannelやPub/Subなどのリアルタイムでデータを配信するアーキテクチャにおいて、厳格な行レベルのセキュリティやパーミッション管理を適切に実装することの難しさが指摘されました。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->
