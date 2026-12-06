---
title: "開発者、電池監視アプリ「BatteryHub」公開　常駐2MBで動作"
publishedAt: 2026-12-06T11:22:09+09:00
sourceUrl: "https://github.com/krisgfx9/Wireless-Device-Battery-Monitor"
sourceTitle: "Wireless-Device-Battery-Monitor: Show the battery level of wireless mice, headsets, keyboards and controllers on the Windows 10/11 taskbar. Lightweight tray app, no vendor software needed. Supports Logitech, Razer, SteelSeries, Corsair, HyperX, Glorious, PS4/PS5 DualSense, Xbox and Bluetooth devices."
source: "github"
discussionUrl: "https://github.com/krisgfx9/Wireless-Device-Battery-Monitor"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/krisgfx9/Wireless-Device-Battery-Monitor"
score: 6314
comments: 0
tags: ["windows", "cpp", "open-source", "hardware"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-06T02:22:09Z
---

## 元記事の要旨

- BatteryHubは、無線マウスやヘッドセット、キーボード、ゲームコントローラーなどのバッテリー残量をWindowsのタスクバーに表示する軽量ツールです。
- 専用のベンダー製ソフトウェアを常駐させずに、機器のドライバーを直接照会して残量を取得します。LogitechやRazer、PlayStation、Xboxなど多くのブランドに対応しています。
- C++およびWin32 APIで構築されており、ファイルサイズは約350KB、メモリ使用量は約2MBと極めて軽量です。管理者権限を要求しないユーザーごとの導入にも対応しています。
- 表示形式はアイコンや数値、残量リングなど多彩に設定でき、充電中や低残量の通知、マルチモニター環境におけるサブ画面タスクバーへの表示にも対応します。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **複数メーカーの無線機器を併用しているとき**: メーカーごとの重い常駐ソフトを個別に立ち上げることなく、約2MBのメモリ使用量で各社デバイスの電池残量をタスクバー上に集約して把握できます。
- **フルスクリーンのゲームをプレイしているとき**: マルチモニター対応機能により、ゲームを表示していないサブモニター側のタスクバー時計横に残量を常時表示し、電池切れを未然に防げます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **Win32（Windowsの基本API群）**: Windows向けのネイティブなC/C++プログラムを開発するためのAPI群です。追加の巨大なランタイムを介さず軽量に動作します。
- **DPIスケーリング（画面の表示倍率調整）**: 高解像度モニターで文字やアイコンが小さくなりすぎないよう拡大するWindowsの機能です。本ツールもこの倍率に自動で適応します。
