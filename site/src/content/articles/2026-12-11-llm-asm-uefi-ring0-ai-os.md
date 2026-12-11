---
title: "LLM.asm、RTX 3090向けベアメタルUEFI AI OSを公開　OSやドライバなしで動作"
publishedAt: 2026-12-11T19:56:07+09:00
sourceUrl: "https://github.com/alesha-pro/llm.asm"
sourceTitle: "llm.asm: Beyond Linux, CUDA, and the OS: bare-metal UEFI Ring-0 self-evolving AI OS running Qwen4-35B-A3B on a single RTX 3090 in pure x86-64 NASM & SM86 SASS (150 tok/s, 64K ctx in 22 GB VRAM, Tiny C + hot-reload)."
source: "github"
discussionUrl: "https://github.com/alesha-pro/llm.asm"
hatenaUrl: "https://b.hatena.ne.jp/entry/s/github.com/alesha-pro/llm.asm"
score: 7026
comments: 0
tags: ["assembly", "uefi", "ai", "gpu", "operating-system"]
model: "gemini-3.5-flash-lite"
generatedAt: 2026-12-11T10:56:07Z
---

## 元記事の要旨

- Linux、CUDA、NVIDIAドライバ、libcを一切使わず、UEFIから直接起動するx86-64アセンブリ製のRing-0 AIオペレーティングシステムです。
- RTX 3090上でQwen4-35B-A3Bモデルを動作させ、64Kコンテキストと22GBのVRAMフットプリントで150トークン/秒のデコード性能を達成しています。
- 手動でアセンブルされたSM86 SASS命令スロットを使用し、スケジューラ違反ゼロでGPUを直接制御します。
- 内蔵のTiny CコンパイラとRAM-FSにより、モデルが動作中にRing-0のC言語アプリを記述、コンパイル、ホットリロードできます。
- 分割ペインのフレームワーク上で、チャット、GPU HUD、ライブC/Webアプリを22Hzのループで非同期に実行します。

## 使いどころ

※ 元記事の内容をもとに生成 AI が考えた応用案です。元記事に書かれているとは限りません。

- **OSやドライバのオーバーヘッドを極限まで削ぎ落としてGPU推論を実行したいとき**: LinuxやCUDA、libcなどのランタイム依存が一切なく、UEFIから直接起動してRTX 3090のVRAM上で大規模言語モデルを高スループットで動かせるため、システム全体の無駄を排除した推論環境を構築できます。
- **AIモデル自身にコードの記述やコンパイル、ホットリロードを行わせたいとき**: 内蔵されたTiny Cコンパイラと16スロットのRAM-FSにより、モデルが動作中のシステム上で即座にC言語アプリケーションをコンパイルして安全にサンドボックス内で実行・更新できます。

## imo

<!-- imo: ここに所感を 1 行以上書く。このコメント行を消すまで、この記事はサイトに公開されません -->

## 用語

- **Ring-0（リングゼロ）**: CPUの最も特権的な保護リングで、ハードウェアへの直接アクセスを含むすべての命令を実行できる領域です。
- **UEFI（Unified Extensible Firmware Interface）**: 従来のBIOSに代わる、PCの起動やOSへの引き継ぎを行うファームウェアの標準規格です。
- **SASS（Streaming Assember）**: NVIDIA GPUの低レイヤーで実行される独自の機械語アセンブリ命令セットです。
