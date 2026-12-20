---
title: "TailRemote、0.5MBの軽量リモートデスクトップを公開　最大120fps"
publishedAt: 2026-12-20T08:57:55+09:00
sourceUrl: "https://github.com/LewisOrton/tailremote"
sourceTitle: "tailremote: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Omarchy), ultra-low-latency, butter smooth, over Tailscale & LAN."
source: "github"
discussionUrl: "https://github.com/LewisOrton/tailremote"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/LewisOrton/tailremote"
score: 11747
comments: 0
tags: ["remote-desktop", "webrtc", "tailscale", "hevc"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-19T23:57:55Z
---

## 元記事の要旨

- TailRemoteは、ホスト側のバイナリサイズが約0.5MBという極めて軽量なオープンソースのリモートデスクトップ環境です。macOS、Windows、Arch Linux（Hyprland）に対応しています。
- 閲覧側に専用クライアントアプリの導入を必要とせず、TailscaleのWireGuardトンネルやLANを介して、標準的なWebブラウザからP2PのWebRTC接続で画面操作を行えます。
- 巨大なフレームワークに依存せず独自のC言語製WebRTCスタック「TailRTC」を採用し、ハードウェアHEVCエンコードにより最大120fpsの低遅延ストリーミングを実現しています。
- 外部のクラウド中継サーバーや専用アカウントを介さず、AGPL-3.0ライセンスのもとでローカルネットワークやメッシュVPN経由での自己完結した運用が可能です。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **外出先から私用PCをブラウザ経由で操作したいとき**: 専用クライアントを入れられない端末からでも、TailscaleとWebブラウザだけで接続できます。ハードウェアHEVCによる最大120fps伝送により、手元の画面のように滑らかに操作可能です。
- **開発機に負荷の小さいGUI接続環境を用意したいとき**: ホスト側のプログラムが約0.5MBと極小でシステムリソースを圧迫しません。サードパーティのクラウド中継を介さず、安全な暗号化トンネル経由で直接操作環境を整えられます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **WebRTC（Web Real-Time Communication）**: ブラウザ同士で映像や音声などのデータを直接リアルタイム通信するための標準技術規格です。
- **HEVC（High Efficiency Video Coding、高効率ビデオコーディング）**: H.264の後継にあたる動画圧縮規格で、高解像度の映像をより低いビットレートで伝送できます。
- **Tailscale**: 複数の端末同士をメッシュ状の暗号化トンネルで安全に相互接続できるWireGuardベースのVPNサービスです。
