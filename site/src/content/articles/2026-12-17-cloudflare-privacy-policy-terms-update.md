---
title: "Cloudflare、利用規約を改訂　脅威分析に使うデータ定義を明確化"
publishedAt: 2026-12-17T10:47:38+09:00
sourceUrl: "https://blog.cloudflare.com/terms-and-privacy-policy-update/"
sourceTitle: "Building for the next era: Updates to Cloudflare’s Privacy Policy and Subscription Agreements"
source: "cloudflare-blog"
discussionUrl: "https://blog.cloudflare.com/terms-and-privacy-policy-update/"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.cloudflare.com/terms-and-privacy-policy-update/"
score: 0
comments: 0
tags: ["cloudflare", "security", "privacy", "ai", "compliance"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-17T01:47:38Z
---

## 元記事の要旨

- Cloudflareは、AI普及に伴うサイバー攻撃の高速化や自社サービスの利用実態に合わせ、エンタープライズ契約、セルフサーブ契約、プライバシーポリシーの改訂を発表しました。
- 脅威検知やサービス改善に利用する「ネットワークデータ」の定義を明確化し、JA4フィンガープリントやDNS、URLなどが含まれることを明記しました。顧客コンテンツの所有権は顧客側に維持されます。
- 背景として、AIを用いた攻撃ツールのリクエストが6,000％以上急増しており、ネットワーク全体から得られる脅威データを即座に全顧客の防御へ反映させる運用の透明性を高める狙いがあります。
- WorkersやR2などの従量課金サービスの普及に合わせ、営業担当者を介さずにオンラインで柔軟に製品を追加できるよう注文手続きや超過料金の規定も整理されました。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **Cloudflare上で従量課金サービスを追加導入したいとき**: 改訂された契約条件により、WorkersやWorkers AIなどの従量課金製品を営業担当を介さずオンライン上で即座に契約・スケールさせることができます。
- **自社データの取り扱いに関する社内規程を審査するとき**: 顧客が保有するコンテンツとCloudflareが脅威検知に用いるネットワークデータの境界が明文化されたため、社内の法務やセキュリティ審査を円滑に進められます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **JA4フィンガープリント（JA4 fingerprint、TLS通信の特徴量識別子）**: TLS暗号化通信の設定パターンを文字列化し、通信を復号せずに接続元のクライアントや不正ボットを識別する技術です。
- **DPA（Data Processing Addendum、データ処理追加契約）**: サービス提供者が顧客の個人データを扱う際の条件を定め、GDPRなどの法令遵守を保証するための付属契約です。
