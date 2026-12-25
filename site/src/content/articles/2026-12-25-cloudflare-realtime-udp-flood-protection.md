---
title: "Cloudflare、STUN・TURN向けUDPフラッド防御を構築　遅延なしで遮断"
publishedAt: 2026-12-25T10:24:00+09:00
sourceUrl: "https://blog.cloudflare.com/dos-protection-stun-turn/"
sourceTitle: "How we built UDP flood protection for Cloudflare Realtime"
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/dos-protection-stun-turn/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/dos-protection-stun-turn/"
score: 0
comments: 0
tags: ["cloudflare", "webrtc", "ebpf", "udp", "security"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-25T01:24:00Z
---

## 元記事の要旨

- Cloudflare Realtimeは低遅延な通信基盤であり、パブリックなSTUNと認証付きのTURNを世界335都市以上のエッジから提供し、平均初回応答時間4.2ミリ秒を実現しています。
- STUNやTURNはUDPを主体とするためDoS攻撃を受けやすく、STUN応答が要求の1.5倍になる性質から、攻撃者によって増幅攻撃の踏み台として悪用される危険を抱えていました。
- 従来の防御機構ではエッジ全体の共有レートリミットを用いていたため、特定の送信元による大量トラフィックによって閾値を超え、一般利用者の正規通信まで巻き込まれる問題が発生しました。
- 遅延の追加が許されないリアルタイム通信を保護するため、同社はLinuxのeBPF技術を活用し、正規通信に影響を与えることなく高レートの発信元だけを破棄するフィルターを開発しました。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **独自のWebRTC通信サーバーでDoS対策を設計したいとき**: 全体のパケット総数による一律制限は巻き添え障害を起こすという教訓をふまえ、eBPFを活用して低遅延を保ちながら高レートの発信元だけを絞り込む防御設計に役立ちます。
- **世界規模のオンライン対戦ゲームで低遅延な中継網を用意したいとき**: 世界335都市以上に展開されたエッジと専用バックボーンを活用することで、公衆網の遅延やUDPフラッドの影響を回避しながら、安定した音声やゲームデータの送受信を実現できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **STUN（Session Traversal Utilities for NAT、NAT通過用ユーティリティ）**: ルーターなどの内側にある端末が自身の公開IPアドレスとポート番号を把握し、相手との直接通信を確立するために使うプロトコルです。
- **TURN（Traversal Using Relays around NAT、NAT越え用リレー）**: ファイアウォールなどの制約で端末同士が直接通信できない場合に、中継サーバーを介してデータを相互転送するためのプロトコルです。
- **eBPF（extended Berkeley Packet Filter、拡張パケットフィルター）**: Linuxカーネルのソースコードを変更することなく、カーネル空間で高速かつ安全にパケット制御などの処理を実行できる仕組みです。
