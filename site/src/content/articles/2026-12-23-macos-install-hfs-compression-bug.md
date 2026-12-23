---
title: "Astral開発者、macOSの「install -C」でファイルが空に見える17年前からのバグを報告"
publishedAt: 2026-12-23T10:36:46+09:00
sourceUrl: "https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug"
sourceTitle: "A 17 year old macOS bug"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50979750"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug"
score: 249
comments: 35
tags: ["macos", "security", "c", "filesystem"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-23T01:36:46Z
---

## 元記事の要旨

- macOSの「install -C」コマンドやchflags等のAPIでファイルフラグを操作すると、透過圧縮されたファイルが空に見えてしまう長年の不具合が報告されました。
- 発端はeMudhra中間CA侵害の緩和策として、AstralのmacOS CI環境で証明書バンドル「/etc/ssl/cert.pem」を直接編集してinstallで上書きしたことでした。
- macOSにはAPI向けのTrust StoreとCLI向けのcert.pemという2系統の信頼ストアがあり、後者はOS全体のアップデート以外で迅速に更新されない構造的課題があります。
- Apple側がcert.pemを更新した新イメージ上で同一スクリプトを実行したところ、圧縮フラグが意図せず解除され、ファイルサイズが0バイトとして認識されGitなどが失敗しました。

## 議論の論調

### ファイルシステム側の設計意図とバグの所在

問題の原因はコマンドではなくファイルシステム層にあるという指摘が多く寄せられました。HFSのソースコードにおいて、圧縮フラグの解除は内部検証用の意図的な挙動として残されていることが言及されています。APFSへの移行時にも互換性維持のためにリソースフォーク構造が引き継がれ、完全な透過圧縮にならなかった点への不満も挙がりました。

### macOSにおける2重の証明書ストア管理への課題感

macOSがGUI・API用とCLI用で異なるルートストアを保持し、後者の失効反映にOSアップデートが必要となる遅延について議論されました。システム側のキーチェーンからcert.pemを自動生成する案も出ましたが、キーチェーン内の失効設定や制約ポリシーを単純なPEM形式へ変換することの難しさが指摘されています。

### スクリプトでinstallコマンドを使用したことへの疑問

ファイルを書き戻す処理において、標準的なcpではなく属性やパーミッションを明示するinstallコマンドを選んだことの是非が議論されました。POSIX準拠のcpを使うべきだったという意見に対し、macOS固有の証明書問題を扱う処理であり、所有者や権限を1行で厳密に固定できる手法を選んだのは自然であると説明されています。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **macOSのCI環境でシステムファイルをパッチしたいとき**: macOS標準の圧縮ファイルに対してchflagsやinstall -Cを適用すると内容が消失したように見えるため、cpなど代替コマンドの利用やフラグ保持の確認を行う指針になります。
- **macOS上でcurlやgitの失効証明書を迅速に除外したいとき**: macOSのCLIがTrust Storeではなく/etc/ssl/cert.pemを参照する性質を把握し、OS更新を待たずに安全な証明書バンドルを明示的に指定して通信エラーを防げます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **中間CA（Intermediate Certificate Authority、中間認証局）**: ルート認証局から委任を受けてエンドユーザーのSSL証明書を発行する認証局です。
- **HFS Compression（HFS圧縮）**: Macのファイルシステムで透過的なデータ圧縮を行う機能です。
- **リソースフォーク（Resource Fork）**: 古いMac OSでデータの本体とは別にメタデータなどを格納していた領域です。
