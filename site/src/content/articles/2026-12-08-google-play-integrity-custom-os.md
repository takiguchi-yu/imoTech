---
title: "Google Play Integrity、カスタム OS 排除で欧州の行政・自動車アプリに影響"
publishedAt: 2026-12-08T16:28:07+09:00
sourceUrl: "https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems"
sourceTitle: "Google Play Integrity locks out alternative operating systems"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50770970"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems"
score: 888
comments: 470
tags: ["android", "security", "grapheneos", "privacy", "mobile"]
model: "gemini-3.5-flash-lite"
generatedAt: 2026-12-08T07:28:07Z
---

## 元記事の要旨

- Google は SafetyNet Attestation API を完全に廃止し、Play Integrity API への移行を進めている。
-  Play Integrity は Android 13 以降のデバイスで Google 認定の OS とデバイス環境を強要する。
- GrapheneOS などのカスタム ROM を使用するユーザーが、フォルクスワーゲンの車両制御アプリや EU のデジタル身分証明・年齢確認アプリから締め出される事例が報告されている。
- GrapheneOS 側は、この制限がセキュリティではなく Google Mobile Services のライセンス強制を目的としたビジネス上の判断であると主張している。

## 議論の論調

### カスタム OS 排除への懸念とプラットフォーム独占の問題

Google が Play Integrity を通じてプラットフォームを厳しく管理し、カスタム OS の利用を制限している点について、ユーザーの自由や独占的支配に対する強い批判が交わされた。銀行や行政サービスがアプリの動作要件としてデバイスの整合性チェックを義務付けることで、利用者が標準以外の選択肢を取れなくなる状況が問題視されている。

### サプライチェーンの安全性と信頼の根拠をめぐる議論

一方で、偽造品やプリインストールされたマルウェアによる被害を防ぐためには、ハードウェアレベルでのアテスト（整合性検証）や信頼の根拠が必要であるという擁護の意見も示された。ただし、その信頼の根拠を Google のみが独占し、特定の署名鍵やエコシステムを強制する仕組みの是非については、開発者やユーザーの間で意見が分かれている。

### 生活におけるスマートフォン依存への対応と代替手段の限界

銀行取引や公共サービスの認証がスマートフォンアプリに完全に移行しつつある現状において、デバイスや OS の制限によってアクセスを失うリスクが議論された。パソコンやウェブブラウザといった代替手段が徐々に削られている現状に対し、ユーザーが受ける制約の大きさが指摘されている。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **プライバシー重視のカスタム OS 環境で車両や公的サービスを利用したいとき**: Play Integrity の要件によってカスタム ROM で公式アプリが動作しない場合、記事で触れられているようなハードウェアアテストの仕組みや代替の検証手段に対応したアプリや環境を選ぶことで、セキュリティを保ちつつ外部サービスへのアクセスを維持する判断材料になります。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **Play Integrity API**: Android アプリが、正式な Google Play からインストールされ、改ざんされていない認定デバイス上で実行されているかを検証するための Google の API。
- **カスタム ROM（custom ROM）**: メーカーが提供する公式のファームウェアを置き換えるために開発された、非公式の Android オペレーティングシステムのこと。
- **ハードウェアアテスト（hardware attestation）**: デバイスのハードウェアに組み込まれた安全な領域を利用して、実行中のソフトウェアやシステムが改ざんされていないことを暗号学的に証明する機能。
