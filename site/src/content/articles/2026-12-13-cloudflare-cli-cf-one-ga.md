---
title: "Cloudflare、新CLI「cf」1.0を公開　2900超のコマンドを網羅"
publishedAt: 2026-12-13T18:08:34+09:00
sourceUrl: "https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/"
sourceTitle: "Cloudflare CLI (cf) 1.0 is now generally available"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50814250"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/developers.cloudflare.com/changelog/post/2026-12-08-general-availability/"
score: 284
comments: 80
tags: ["cloudflare", "cli", "typescript", "vite", "devops"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-13T09:08:34Z
---

## 元記事の要旨

- Cloudflareは全プロジェクト向けの新標準CLI「cf」1.0を一般公開しました。APIスキーマから生成された2,900以上のコマンドを備え、管理画面の全機能に対応します。
- 出力は標準出力への構造化JSONと標準エラー出力への進捗表示に分離され、シェルスクリプトやAIコーディングエージェントとの連携が容易になっています。
- 設定ファイルは従来のWrangler形式からTypeScriptによる設定へ刷新され、エディタやエージェントの言語サーバーを通じた型検査や補完に対応しました。
- ビルド基盤にViteとRust製のRolldownを採用して高速化を図り、生成した成果物を再ビルド不要で使い回せるCI用アーティファクト仕様を提供します。

## 議論の論調

### AIエージェントの操作基盤としてのCLIへの期待

ダッシュボード操作をCLIで代替できる点や、標準出力の構造化JSONによりClaude CodeなどのAIエージェントから安全に扱える点が好評です。専用のMCPサーバーを用意するよりも、統一された高機能なCLIを渡す方が可搬性が高く実用的だという意見も見られました。

### Terraform等のIaCツールとの役割分担

全機能がCLIで設定可能になる一方で、本番インフラの構成管理や差分把握には引き続きTerraformやOpenTofuが適しているという指摘が多くありました。CLIは自動化の全権を委ねるのではなく、設定の確認や調査、読み取り専用のデバッグに限定して使うのが現実的だという見解が交わされています。

### Node.js依存や単一バイナリ非提供への不満

CLIがNode.jsやnpm経由で配布される点に対し、GoやRustによる依存関係のない単一バイナリを期待する声が上がりました。グローバルインストールのセキュリティ面への懸念や、パッケージサイズの肥大化、既存のWranglerと比較して未移植の機能が残っている点が批判されています。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **AIエージェントにインフラ操作を安全に自動実行させたいとき**: 全APIコマンドが標準出力へ構造化JSONを返し、--dry-runでの事前検証に対応しているため、エージェントが実行結果を正確に解釈しながら安全に構成変更を行えます。
- **WorkersのビルドとCIデプロイを高速化したいとき**: Rust製のRolldownを内蔵したVite統合によりビルド時間を短縮でき、標準化された出力成果物を保存することで、CI環境において再ビルドなしで同一アーティファクトを即座にデプロイできます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **Rolldown（ロールダウン）**: Rust言語で開発されている高速なJavaScriptバンドラ。Rollupと互換性を持つ。
- **HMR（hot module replacement、変更の即時反映）**: Webアプリの開発中に、サーバー全体を再起動せず変更箇所のモジュールのみを即座に差し替える機能。
