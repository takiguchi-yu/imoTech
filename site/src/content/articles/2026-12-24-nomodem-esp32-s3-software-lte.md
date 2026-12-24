---
title: "NoModem、ESP32-S3上で外付けモデム不要のLTE通信を実現"
publishedAt: 2026-12-24T10:29:26+09:00
sourceUrl: "https://github.com/jonathanmuller/NoModem"
sourceTitle: "NoModem: LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi radio becomes a software-defined LTE phone with a SoftSIM, real IP, UDP and TCP sockets. Includes a receive-only cell scanner."
source: "github"
discussionUrl: "https://github.com/jonathanmuller/NoModem"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/jonathanmuller/NoModem"
score: 11039
comments: 0
tags: ["esp32", "lte", "sdr", "embedded", "firmware"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-24T01:29:26Z
---

## 元記事の要旨

- オープンソースプロジェクト「NoModem」は、約5ドルのマイコン「ESP32-S3」の内蔵Wi-Fi無線をソフトウェア無線として利用し、追加のモデムチップや物理SIMカードなしで4G LTE通信を行う実装を公開しました。
- esp-sdrを基盤に生I/Qサンプルの送受信を行い、オープンソースのLTEスタック「srsRAN」の一部とSoftSIMを統合することで、ESP-IDF上で標準的なUDPやTCPソケット通信を可能にしています。
- チップが対応する1840〜2780MHzの周波数帯を活用してバンド1などの送受信に対応するほか、電波を送信せずに周辺の基地局情報を探索・取得できるセルスキャナー機能も備えています。
- 現在はシールド環境下の実験室にて端末機能および基地局機能の検証が進められており、5G基地局のスキャン機能を含むさらなる機能開発が続けられています。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **安価なマイコンでLTE通信の仕組みを検証したいとき**: 高価なSDR機器や外付けLTEモデムを導入しなくても、5ドル程度のESP32-S3とSoftSIMを使い、実験室環境で低コストにLTEスタックの動作実験を行えます。
- **周辺のLTE基地局の電波状況を手軽に調査したいとき**: 電波を送信しない受信専用のセルスキャナー機能が用意されているため、ESP32-S3をUSB接続するだけで手軽に周辺セルの信号強度やIDを収集できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **SDR（software-defined radio、ソフトウェア無線）**: ハードウェアではなくソフトウェアの処理によって無線の変復調や周波数制御を行う技術。
- **SoftSIM（ソフトウェアSIM）**: 物理的なSIMカードを使わず、ソフトウェア上のプロファイルファイルとして扱う加入者認証機能。
- **I/Qサンプル**: 電波の波形データを振幅と位相を表す同相（I）成分と直交（Q）成分の数値として記録したもの。
