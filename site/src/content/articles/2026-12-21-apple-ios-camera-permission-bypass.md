---
title: "Apple、カメラ権限を迂回される脆弱性を修正　iOSで拒否時も映像取得が可能に"
publishedAt: 2026-12-21T09:39:19+09:00
sourceUrl: "https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/"
sourceTitle: "Tapping Don't Allow did not stop an app from accessing camera in iOS"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50924548"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/"
score: 577
comments: 164
tags: ["ios", "security", "apple", "privacy", "cve"]
model: "gemini-3.7-flash"
generatedAt: 2026-12-21T00:39:19Z
---

## 元記事の要旨

- iOSやiPadOSなどのCMCaptureフレームワークにおいて、カメラ利用を拒否したサンドボックス環境のアプリでもカメラのライブ映像を取得できる脆弱性（CVE-2026-86990）が報告されました。
- 原因は、カメラデーモンが要求元アプリの所有権を照合せず、Apple純正の「計測」アプリ向けに生成されたトークン等の別アプリの権限をそのまま流用してアクセスを許可していた設計不備にありました。
- トークン番号は連番カウンタで割り当てられていたため、悪意あるアプリが推測して他アプリの有効なトークンを指定することで、自身の権限状態にかかわらず映像フレームを取得可能となっていました。
- Appleはこの問題を受け、iOSやiPadOS、macOS、visionOSの各アップデートにて、トークン要求元の監査トークンが所有者と一致するか検証する修正を適用しました。

## 議論の論調

### カメラ表示ランプの迂回とハードウェア制御の是非

PoC実行時にカメラ作動を示す緑色のインジケーターが表示されなかったことに対し、多くのユーザーが強い不満を示しました。かつてのMacBookのように回路レベルで物理LEDと給電を連動させるべきだという意見や、ソフトウェア制御では脆弱性に耐えられないという批判が上がりました。一方で、最新のSecure Exclaveによる保護の進展や、薄型デバイスにおけるハードウェア設計上の制約を挙げて理解を示す声もありました。

### 単なる実装上のバグか設計思想の問題か

今回の事象を単なる実装ミスとして捉え、迅速に修正パッチが提供されたことを評価する声がある一方で、Appleが掲げるプライバシー重視の姿勢と実態の乖離を批判する意見も出ました。特に、他アプリの動作や広告追跡などの挙動と重ね合わせ、OSのセキュリティが過信されているのではないかという疑念が語られています。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **audit token（監査トークン）**: AppleのOSでプロセスを一意に識別し、権限やタスク情報をカーネル間で安全に検証するためのデータ構造。
- **Secure Exclave**: Appleの比較的新しいチップで導入された、メインOSから独立してセンサーや表示の安全性を担保する専用の隔離実行環境。
