---
title: "米Google、音声認識AI「Gemini Transcribe 1」公開　最長8時間処理"
publishedAt: 2026-12-12T20:07:37+09:00
sourceUrl: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/"
sourceTitle: "Gemini Transcribe 1"
source: "hackernews"
discussionUrl: "https://news.ycombinator.com/item?id=50841026"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/"
score: 583
comments: 294
tags: ["gemini", "speech-to-text", "google", "ai"]
model: "gemini-3.8-flash"
generatedAt: 2026-12-12T11:07:37Z
---

## 元記事の要旨

- Googleは、音声文字起こしモデル「Gemini Transcribe Live 1」および「Gemini Transcribe 1」を発表しました。
- Live 1は8kHz電話音声や短い相槌、騒音環境に強いリアルタイム配信向けで88言語に対応し、Transcribe 1は最長8時間の音声処理や単語単位のタイムスタンプ、話者分離に対応し93言語をカバーします。
- 両モデルとも最大1,000語のカスタム専門用語をリクエスト時に渡して誤認識を防ぐことが可能で、Google AI StudioやGemini APIで提供を開始しています。

## 議論の論調

### APIの従量課金とセルフホスト構成の費用対効果

AI Studioにおける推定利用料（Live 1で1時間あたり0.38ドル等）について、WhisperやParakeetなどのオープンソースモデルを独自運用する場合に比べて割高であると指摘する意見が出ました。一方、多言語運用の手間の削減やコールセンターの人件費削減効果を考慮すれば十分に安価であるという見方や、将来的な価格低下を見込む声もあります。

### 専門用語バイアス機能による後処理コスト削減への期待

議事録作成などの現場では、既存の音声認識モデルで人名や専門用語の誤変換を直すためにLLMの後処理パスが必要となり、費用や遅延が増えていました。最大1,000語の独自語彙を直接渡せる機能により、一回の推論で正確なテキストが得られる点が高く評価されています。

### 手軽な文字起こしの普及に伴う法的・倫理的懸念

高性能な文字起こしが身近になることで、私生活や業務の会話が常に記録される社会への警戒感が語られました。社内会議を個人で勝手に録音・要約しているユーザーに対し、相手の同意なしでの録音を取り締まる法律への抵触や、訴訟時の証拠開示リスクを警告する法務的な指摘も目立ちました。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **ノイズの多い電話窓口の音声をリアルタイム認識したいとき**: Live 1の8kHz電話音声向け耐性と高速な発話交代への追従性により、背景音の多い通話でも途切れずに文字起こしを行えます。
- **専門用語が飛び交う長時間の決算会見や会議を記録したいとき**: Transcribe 1が最長8時間の連続音声と最大1,000語の専門用語登録に対応するため、医薬品名や金融用語も高精度に一括処理できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **WER（Word Error Rate、単語誤り率）**: 音声認識の精度を測る指標で、元の発話に対する単語の置換・削除・挿入の割合を数値化したものです。
- **8kHz電話音声（サンプリング周波数8kHzの低帯域な通話音声）**: 従来の電話回線で一般的な帯域の狭い音声規格で、高音域が削られ音声認識の難度が高くなります。
