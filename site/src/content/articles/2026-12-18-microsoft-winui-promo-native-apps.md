---
title: "米Microsoft、WinUIの宣伝動画を公開　自社主要アプリはWeb技術依存が続く"
publishedAt: 2026-12-18T09:40:30+09:00
sourceUrl: "https://www.windowslatest.com/2026/12/14/microsoft-says-windows-runs-on-winui-and-shows-off-apples-native-apps-but-its-own-outlook-teams-and-weather-apps-are-still-web-based/"
sourceTitle: "Microsoft says \"Windows runs on WinUI\" and shows off Apple's apps"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50891433"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/www.windowslatest.com/2026/12/14/microsoft-says-windows-runs-on-winui-and-shows-off-apples-native-apps-but-its-own-outlook-teams-and-weather-apps-are-still-web-based/"
score: 131
comments: 82
tags: ["windows", "winui", "microsoft", "webview2", "gui"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-18T00:40:30Z
---

## 元記事の要旨

- 米MicrosoftのWindows開発チームがネイティブUIフレームワーク「WinUI」の紹介動画を公開しましたが、動画内で優れた実例として前面に出されたのは競合である米Appleの「Apple Music」や「Apple TV」でした。
- 一方で同社の主要アプリである新「Outlook」や「Teams」、標準の「天気」などはWebView2を利用したWebラッパーのままであり、検証では新Outlookが約630MB、天気アプリが1.2GB以上のメモリを消費することが指摘されています。
- OS内の一部標準機能やダイアログではWinUIへの移行が進められているものの、CopilotのWeb技術移行などを含め、開発者にネイティブ実装を促しながら自社製基盤アプリで実践できていない現状が浮き彫りになっています。

## 議論の論調

### 度重なるUI刷新の歴史に対する開発者の根強い不信感

コミュニティでは、WPFやSilverlight、UWPと移行を繰り返してきた同社の方針に対する不満が噴出しています。新しいUIフレームワークを提唱しては数年で梯子を外し、開発ツールやXAMLの互換性を損なってきた経緯から、WinUIへの投資も同様のリスクを孕んでいるのではないかという警戒感が強く語られています。

### SaaS事業への傾倒とWeb技術採用に伴う現実的な妥協

クライアントのネイティブ性能よりも、クロスプラットフォームでの保守効率やクラウドサービスの収益化を優先する経営方針が背景にあると分析されています。1つのコードベースでWebやmacOSにも展開できるWebView2やReactの利便性が社内で勝っており、ネイティブ回帰は現実的ではないという見解も示されています。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **WinUI（Windows UI Library）**: Windows向けデスクトップアプリの画面を構築するために同社が提供するネイティブGUIフレームワークです。
- **WebView2**: Edgeブラウザの描画エンジンをデスクトップアプリ内に組み込み、Web技術で画面を表示する仕組みです。
- **XAML（Extensible Application Markup Language、拡張可能アプリケーション記述言語）**: 画面のレイアウトやユーザーインターフェース要素をXML形式で定義するためのマークアップ言語です。
