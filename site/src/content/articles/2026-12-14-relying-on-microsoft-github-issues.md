---
title: "開発者が指摘、GitHubなどマイクロソフト製品への依存と停止の悪循環"
publishedAt: 2026-12-14T18:51:04+09:00
sourceUrl: "https://matduggan.com/whoops-we-all-relied-on-microsoft-and-got-burned-again/"
sourceTitle: "Whoops We All Relied on Microsoft and Got Burned Again"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50851912"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/matduggan.com/whoops-we-all-relied-on-microsoft-and-got-burned-again/"
score: 403
comments: 161
tags: ["github", "microsoft", "gitops", "cicd", "devops"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-14T09:51:04Z
---

## 元記事の要旨

- Microsoft製品は初期に成功して他社競合を排除した後、後のバージョンで品質悪化を招くサイクルを繰り返してきたと筆者は振り返ります。
- 開発業界はGitHubにリポジトリだけでなくCI/CDや認証、コンテナ管理まで依存させ、単一障害点にしてしまったと指摘します。
- さらにLLMの普及で自動生成されるコードやPRが急増し、人間がコードを精読して承認する従来の開発モデルが破綻しつつあると論じています。

## 議論の論調

### GitHubの稼働率低下の原因は買収か、AI負荷の急増か

障害の主因について議論が交わされました。Microsoft傘下に入ったことによる組織文化の変化や管理体制の弛緩を責める声がある一方で、LLMや自動化エージェントによるプッシュ回数やコミット数の爆発的な増加こそが真の原因であり、どの事業者でも維持が困難な負荷に直面していると擁護する意見もあります。

### 記事後半の文章構成やAI生成への依存を疑問視する指摘

記事の前半にあるMicrosoftの歴史やユーモラスな語り口を評価する一方、中盤以降のトーン急変に戸惑う読者が続出しました。文脈の整合性が失われAI特有の曖昧な技術用語の羅列になっているとの指摘や、著者が途中で飽きてAIに続きを書かせたのではないかという冷淡な反応が多く寄せられました。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **自社のCI/CDや認証基盤をGitHubに全面依存しているとき**: GitHubの障害で本番デプロイが凍結するリスクを避けるため、自己ホスト型のGit環境や外部認証基盤を並行して準備し、クラウド障害時の回避ルートを確保する設計見直しに役立ちます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **Forgejo**: Gitリポジトリを自前でホストできるオープンソースのソフトウェアです。
- **GitOps**: Gitを唯一の情報源として、インフラ構成や運用の反映を自動化する手法です。
- **OIDC（OpenID Connect、認証基盤）**: 外部サービス同士がパスワードを共有せずに安全にID連携やアクセスを行うための仕組みです。
