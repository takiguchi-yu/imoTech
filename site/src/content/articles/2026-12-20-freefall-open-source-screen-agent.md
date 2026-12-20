---
title: "freefall、音声と画面でPC操作を行うOSSエージェント公開　多様なLLMに対応"
publishedAt: 2026-12-20T08:57:24+09:00
sourceUrl: "https://github.com/walidboulanouar/freefall"
sourceTitle: "freefall: The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model."
source: "github"
discussionUrl: "https://github.com/walidboulanouar/freefall"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/walidboulanouar/freefall"
score: 33757
comments: 0
tags: ["ai", "agent", "macos", "opensource", "automation"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-19T23:57:24Z
---

## 元記事の要旨

- freefallは、ユーザーの音声指示と画面情報をもとにPC操作を実行するオープンソースのエージェントです。OpenAIやAnthropic、Gemini、ローカルモデルなど幅広いLLMに対応しています。
- ユーザーが話している最中から処理を開始し、迅速な判断モデルと全体計画を立てる大規模モデルを組み合わせることで、低遅延での画面操作を実現する仕組みを採用しています。
- バージョン0.3.0ではApple Silicon搭載のmacOS向けDMGやワンラインインストーラーに加え、WindowsやLinux向けプレビュー版のバイナリが公開されました。
- セキュリティ面に配慮し、実際の操作を行わずに計画とクリック予定箇所だけを確認できるドライラン機能や、権限の確認ツールを備えています。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **手元のMacで日常的なブラウザ操作を音声入力で自動化したいとき**: 話しかけながらリアルタイムに画面を認識して操作してくれるため、キーボードやマウスから手を離した状態でも画面上の作業を進められます。
- **社外へ画面情報を送信せずにローカル環境でUI操作エージェントを試したいとき**: Ollamaによるローカルモデル連携と事前のドライラン機能が用意されているため、外部APIに画面キャプチャを送らず安全に自動操作を検証できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **dry run（ドライラン、予行演習）**: 実際の変更やクリックを伴わずに動作計画だけを表示し、挙動を安全に確認する実行モードです。
- **AppImage（Linux向けの単一実行ファイル形式）**: 依存ライブラリをひとまとめにして、OSに個別インストールせずそのまま実行できるようにした配布形式です。
