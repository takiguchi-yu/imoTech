---
title: "Google Chrome、2027年3月にECDSA P-256鍵の信頼停止へ　PQC移行を加速"
publishedAt: 2026-12-08T16:30:12+09:00
sourceUrl: "https://blog.google/security/keeping-https-connections-safe-in-chrome/"
sourceTitle: "Keeping HTTPS Connections Safe in Chrome"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50756729"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.google/security/keeping-https-connections-safe-in-chrome/"
score: 527
comments: 277
tags: ["chrome", "https", "tls", "cryptography", "security"]
model: "gemini-3.5-flash-lite"
generatedAt: 2026-12-08T07:30:12Z
---

## 元記事の要旨

- Google Chromeは2027年3月15日以降、ECDSA P-256（secp256r1）を使用する認証局（CA）の鍵の信頼を停止すると発表しました。
- 該当する証明書チェーンを持つWebサイトは、P-256以外の鍵を使用するCAから新しい証明書を発行してもらう必要があります。
- 移行期限以降、対象の証明書を使用しているサイトにユーザーがアクセスすると、Chromeは全画面の警告を表示します。
- トラフィックを保護するため、サーバー鍵をP-256から移行し、ハイブリッド方式のML-KEM鍵交換（X25519MLKEM768）を採用することが強く推奨されています。

## 議論の論調

### P-256曲線に深刻な脆弱性があるのではないかという憶測

暗号解読の進展によりECDSA P-256が事実上破られたのではないかという議論が交わされています。専門家による「壊された」という表現の定義と、他の曲線（secp256k1やCurve25519）への影響を巡って様々な推測が飛び交っています。

### Google主導の移行スケジュールと要件に対する懸念

わずか数ヶ月という短い移行期間や、マークルツリー証明書（MTC）の義務化といったGoogleの方針に対し、ブラウザ以外のエコシステム（IoT機器や非ブラウザクライアント）への影響や中央集権化を懸念する声が多く挙がっています。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **Webサイトを運営しており証明書の更新が必要なとき**: 2027年3月以降にChromeで警告が表示されないよう、ECDSA P-256以外のアルゴリズムを使用する新しい証明書への切り替え準備を進められます。
- **通信の安全性を高めたいサーバー管理者**: 将来の量子コンピュータによる攻撃や新たな脅威からトラフィックを保護するため、ハイブリッド方式のML-KEM鍵交換への移行を検討できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **PQC（post-quantum cryptography、耐量子暗号）**: 将来の量子コンピュータによる解読を防ぐために設計された新しい暗号アルゴリズムの総称。
- **CA（certification authority、認証局）**: Webサイトの身元を証明するデジタル証明書を発行・管理する信頼された第三者機関。
- **ML-KEM（module-lattice-based key-encapsulation mechanism）**: 耐量子暗号の標準の一つとして選定された、格子暗号に基づく鍵カプセル化メカニズム。
- **MTC（merkle tree certificate、マークルツリー証明書）**: 耐量子暗号の大きな署名サイズによるオーバーヘッドを削減するため、証明書の正当性を効率よく検証する仕組み。
