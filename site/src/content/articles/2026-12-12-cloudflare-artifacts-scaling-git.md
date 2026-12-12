---
title: "Cloudflare、Git基盤「Artifacts」を一般公開　3か月で4000万件を収容"
publishedAt: 2026-12-12T20:03:57+09:00
sourceUrl: "https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/"
sourceTitle: "What we learned from scaling Git to 40 million repos in 3 months"
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/scaling-artifacts-to-40-million-repos/"
score: 0
comments: 0
tags: ["cloudflare", "git", "sqlite", "typescript"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-12T11:03:57Z
---

## 元記事の要旨

- Cloudflareはエージェント開発向けGit基盤「Artifacts」を一般提供しました。1つの巨大なモノレポを共有する従来手法と異なり、タスクやセッションごとに独立した小規模リポジトリをオンデマンドで生成する運用に特化しています。
- 同基盤のリポジトリ数は過去90日で約5倍の4000万件超へ急拡大し、1日あたり最大75万件のリポジトリ作成を処理しています。リポジトリ中央値は120KBと小さく、コンテナ不要で直接ファイルを読めるAPIが多用されています。
- アーキテクチャ面では、各リポジトリをSQLite内蔵のDurable Objectsで単一稼働させています。リポジトリ単位の完全な分離とアイドル時ゼロコストを実現し、単一スレッド処理によって排他的ロックなしで書き込み整合性を保ちます。
- 当初ZigとWebAssemblyで開発したGitエンジンは、TypeScriptへ書き直されました。プッシュ処理をSQLiteへ完全にストリーミングする設計へ刷新したことで、Durable Objectsの128MBメモリ制限を守りつつ開発効率を高めました。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **AIエージェントに隔離された作業リポジトリを動的発行したいとき**: Durable Objectsによる完全な計算分離とリポジトリ限定の短時間トークン生成により、エージェントが他プロジェクトに侵入する事故を防ぎつつ、ミリ秒単位でオンデマンドにGit環境をプロビジョニングできます。
- **WebアプリからGitの特定ファイルや履歴を軽量かつ高速に参照したいとき**: コンテナ起動やgit pullを介さず、SQLiteの構造化テーブルへ直接クエリするAPIにより、約42ミリ秒の中央値レイテンシで個別ファイルの読み取りやコミット確認が行えます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **Durable Objects**: CloudflareのWorkers環境で動作する、永続ストレージ（SQLite）を内蔵したステートフルな軽量サーバー機能です。
- **packfile**: Gitがコミットやファイルをネットワーク転送・保存する際に、複数のオブジェクトを1つに圧縮してまとめたデータ形式です。
