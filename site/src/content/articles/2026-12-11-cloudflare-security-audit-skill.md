---
title: "Cloudflare、脆弱性監査スキルをオープンソースで公開　1回15〜100ドルでコードベースを検査"
publishedAt: 2026-12-11T19:55:18+09:00
sourceUrl: "https://blog.cloudflare.com/new-security-audit-skill/"
sourceTitle: "Open-sourcing the new security-audit skill: Built from the bugs we found and the ones we missed"
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/new-security-audit-skill/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/new-security-audit-skill/"
score: 0
comments: 0
tags: ["security", "ai", "opensource", "cloudflare"]
model: "gemini-3.5-flash-lite"
generatedAt: 2026-12-11T10:55:18Z
---

## 元記事の要旨

- Cloudflareは、ソースコードのバグ発見の知見を元に改良した新しいセキュリティ監査スキルをオープンソースで公開しました。
- 特別なサイバーモデルを必要とせず、一般的な最先端のAIモデルを使用してコードベースの監査を実行できます。
- 典型的なサービスのフル監査にかかるモデル費用は約15〜100ドルで、大規模なコードベースでも実行可能です。
- 従来の単なるプロンプトによる指示ではなく、コードベースを小さな単位に分割して検証するハーネスを組み込んでいます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **CVSS（Common Vulnerability Scoring System、共通脆弱性評価システム）**: 情報セキュリティの脆弱性に対する深刻度を客観的に評価するための共通基準です。
- **CVE（Common Vulnerabilities and Exposures、共通脆弱性識別子）**: 個別に見つかったコンピュータセキュリティの脆弱性に割り当てられる識別子のことです。
- **CI（Continuous Integration、継続的インテグレーション）**: コードの変更を頻繁にビルドやテストを行い、問題の早期発見を目指す開発手法です。
