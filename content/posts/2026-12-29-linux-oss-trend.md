---
title: "パソコンを買い替える前に、手元の機械の伸びしろを確かめる（2026/12/29 Linux・OSSトレンド）"
date: 2026-12-29T00:00:00+09:00
draft: false
tags: ["Asahi Linux", "Apple Silicon", "KVM", "仮想化", "GCC", "AI", "LLM", "dav1d", "AV1", "AV2", "Mesa", "Intel", "GPU", "Vulkan", "Rust"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

新しいパソコンを買う前に、いま手元にある機械を更新すると、何が変わるのでしょうか。

2026年12月29日（火）の動画は、「そのパソコン、まだ伸びる! M3 MacのKVM、 多コアで4割速いdav1d、 IntelのJay 手元の機械で効くのはどれ? 2026年12月29日(火)」という題で、5本の話題を扱いました。年内最後の配信で、テーマは「買い替えなくても、ソフトの書き方しだいで手元の機械はまだ伸びる」です。動画の締めくくりは、1本目（M3 の Mac の Asahi Linux）、3本目（dav1d のスレッドの配り方）、4本目（Intel GPU のコンパイラ Jay）、5本目（av2-vulkan）を、このテーマに結び付けました。2本目（GCC の LLM スキル）は、このテーマには含めていません。話題どうしをテーマで結ぶのは書き手の考察で、各節では一次ソースの記述に沿って書きます。

確認時点は2026年12月29日（日本時間）です。一次ソースと食い違った発言の訂正は各節の末尾に書いていて、今回は4本目に2件あります。

{{< youtube "-Yr_YCvKcqo" >}}

## 1. M3 の Mac の Asahi Linux で、ハードウェア支援の仮想マシン

Asahi Linux は、2026年12月27日付けの[進捗報告「Linux 7.4」](https://asahilinux.org/2026/12/progress-report-7-4/)（James Calligeros 氏）で、M3 シリーズの SoC を積んだ機器での仮想マシンに触れています。

- 回避策の中身: Apple の SoC は Arm の割り込みコントローラを使わず、アプリケーションコアでは Arm の性能監視ユニット（PMU）も使いません。ゲストが仮想の割り込みコントローラに SEIS（SError Interrupt Support）を問い合わせると、対応しているという答えが返ります。しかし Apple の割り込みコントローラは SEIS に対応していないので、ゲストの VM が壊れます。同じように Apple のアプリケーションコアは、Arm の PMUv3 に対応していると答えるのに実際は対応しておらず、ハイパーバイザーはゲストの PMUv3 レジスタへのアクセスを正しくトラップできません。進捗報告によると、カーネルはこれらを、シリコンのバグと同じように errata として扱うことで回避できます。
- M1・M2 と M3: M1・M2 向けの回避策は、カーネルにすでにあります。Michael Reeves 氏が、M3 シリーズ向けの対応を足すパッチを upstream へ提出しました。報告の言葉では "all devices with an M3 series SoC"（M3 シリーズの SoC を積んだすべての機器）が対象です。
- 使える場所: Asahi は、自分たちが配る downstream のカーネルでも同じパッチを出荷していて、報告は "VMs should Just Work there too"（VM も動くはず）と書いています。upstream に取り込まれたとは、報告には書かれていません。
- 注意: 仮想化が使えることと、M3 の機器が丸ごと使えることは別です。同じ報告は、M3 の AVD ドライバー、macaudio ドライバー、USB 対応について、メーリングリストで議論が続いていると書いています。
- M5: Yureka 氏が M5 ファミリーの初期の DeviceTree を提出しました。報告によると、フレームバッファにペンギンが出るところまで起動できる段階です。
- トラックパッド: Yicong Hui 氏が、hid-magicmouse ドライバーで手のひらの接触を libinput へ伝えるようにしました。報告は、すべてのトラックパッドで既定の手のひらの判定が大きく改善し、すでに出荷している、と書いています。

動画の訂正はありません。

## 2. GCC の雑務に LLM スキルを使う Jeff Law 氏

Jeff Law 氏が、[gcc-patches への投稿](https://gcc.gnu.org/pipermail/gcc-patches/2026-December/746227.html)で、GCC の作業向けの LLM スキルを公開しました。投稿は GMT の2026年12月23日 16:45（日本時間では12月24日 1:45）です。

- 公開されたもの: [リポジトリ](https://github.com/JeffreyALaw/LLM-SKILLS)の4つのスキルは、gcc-p3-prioritize、gcc-patchwork-maintenance、sashiko-second-look、sashiko-sort です。投稿の説明では、gcc-p3-prioritize は P3 のリグレッションを、公開された基準に沿って P1・P2・P4・P5 のどれにするか推定し、判断の提案をメールで送ります。gcc-patchwork-maintenance は RISC-V のポートのパッチを見つけ、コミット済みか、承認されたかなどを判定して patchwork を更新します。sashiko-second-look は Sashiko のレビューの指摘を見直し、本物の指摘はツールチェーンを組んでテストケースで確かめ、既存の問題かリグレッションかに分けます。sashiko-sort は、本人が追跡しているパッチのメールを Sashiko の状態で並べ替えます。確認時点で、リポジトリにライセンスのファイルはありません。
- 作り方: 本人の説明では、スキルは本人との対話をもとに LLM が書き、そのあと反復して整えたものです。
- 未公開のもの: 投稿は、まだアップロードしていないものが2つあると書いています。bugzilla のスキャナーと、dead-bugs スキルです。dead-bugs は、バグ報告の問題がすでに解決しているように見えるかを確かめ、解決していれば、解決したとみられるコミットを bisect で探すスキルです。本人は、このスキルで過去数週間に約400本のデッドバグをクローズし、ほかの100本以上のバグから17個のリグレッションの印を外した、と報告しています。第三者の検証は示されていません。
- Sashiko: [gcc.sashiko.dev](https://gcc.sashiko.dev/) の説明では、Sashiko はパッチを自動でレビューする Linux Foundation のオープンソースプロジェクトです。主に Linux カーネル向けに作られ、GCC 向けのプロファイルもあります。
- GCC の AI ポリシー: [ポリシーのページ](https://gcc.gnu.org/ai-policy.html)は、最終更新が2026年7月29日で、LLM が生成した内容を含む、またはそれに由来する、法的に重要な貢献を、当面は断る方針です（テストケースへの貢献などの例外があります）。調査、分析、バグの発見と報告、パッチのレビュー、デバッグへの AI の利用は、出力が貢献に含まれない限り、このポリシーの対象外と書かれています。見直しは、遅くとも2027年の初めです。Law 氏の投稿は、このポリシーに触れていません。同じポリシーは、[2026年7月31日の記事](/posts/2026-07-31-linux-oss-trend/)でも扱いました。

動画の訂正はありません。

## 3. dav1d 1.6.0 のスケジューラとメモリ

dav1d 1.6.0 "Concorde" のタグは、2026年12月22日 21:01（UTC。日本時間では12月23日 6:01）に付けられました。Jean-Baptiste Kempf 氏の[ブログ](https://jbkempf.com/blog/2026/dav1d-1.6.0/)は12月26日付けで、[NEWS](https://code.videolan.org/videolan/dav1d/-/blob/1.6.0/NEWS)が変更点を並べています。

- スケジューラ: NEWS は、タスクのスケジューラを「ほぼロックフリー」（"mostly lock-free"）に作り直したと書いています。保留中のタスクをロックフリーのスタックに置き、フレームごとの mutex をなくし、ほかのスレッドを起こすのは仕事があるときだけにしました。ブログによると、1.5.5 ではスレッドがタスクを取るたびに別のスレッドを起こし、起きたスレッドはたいてい仕事が無くて、また眠っていました。
- 速度: ブログは、新しいスケジューラの前後を、1080p のクリップ（1万フレーム）で比べています。64スレッドでは、図の値が約1,500 fps から約2,120 fps で、ブログは約40%の高速化と書いています。32スレッドは約12%、4または8スレッドでも2〜3%です。計測した CPU はブログに書かれていません。ブログ自身が、自分の機械では違う数字になる、と書いています。
- コンテキストスイッチ: 64スレッドで、回数が20分の1になった、とブログは書いています。
- メモリ: Henrik Gramner 氏の計測で、フレームスレッドを使うときのピークのメモリは、1080p で6〜17%、4K で4〜13%、8K で2.5〜11%減りました。値は、サンプルとスレッド数をまたいだ最小と最大です。ブログは、メモリの大半はまだ画像そのものなので、奇跡は期待しないでほしい、と書いています。
- 体制: 1.5.5 から 1.6.0 までは137コミット、8人の貢献者で、100を超えるコミットが Gramner 氏のものです。
- 保守: Kempf 氏は、dav1d は保守モードだと以前に書いたことについて、"Well, yes and no."（そうとも、そうでないとも）と書いています。作業の大半は AV2 のデコーダ dav2d に移っているが、AV1 は長く使われるので dav1d も続く、という内容です。

動画の訂正はありません。

## 4. Mesa の Intel 向けコンパイラ Jay

Jay は、Mesa の Intel GPU 向けの新しいシェーダーコンパイラです。[README](https://gitlab.freedesktop.org/mesa/mesa/-/blob/main/src/intel/compiler/jay/README.md)は、Xe2（Lunar Lake と Battlemage）と Xe3（Panther Lake）に対応し、これらでは既定で有効、と書いています。

- 既定になった時期: [Mesa 26.3.0 のリリースノート](https://docs.mesa3d.org/relnotes/26.3.0.html)（2026年11月9日）に、"intel: enable Jay by default on Xe2 and Xe3" があります。既定にする変更は[マージリクエスト !44694](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/44694)で、2026年9月24日（UTC）に main へマージされました。この MR は、これらの GPU で適合テスト（CTS）の結果が旧コンパイラ brw と同等（"at parity between brw and jay"）と書いています。
- 数字: 約10%（ゲームの性能）と約55%（コンパイル時間）は、Alyssa Rosenzweig 氏の XDC 2026 の講演（2026年9月28日）の[スライド](https://indico.freedesktop.org/event/12/contributions/527/attachments/357/516/slides.pdf)の値で、比較相手はどちらも brw です。[Phoronix の報道](https://www.phoronix.com/news/Mesa-26.3-Intel-Jay-Compiler)は、55%を Fossil のコンパイル時間の比較と書いています。測定の機材や条件は、スライドに書かれていません。
- 戻し方: Mesa の[環境変数の文書](https://docs.mesa3d.org/envvars.html)に、`INTEL_DEBUG=no-jay` で Jay を無効にし、旧コンパイラ brw に戻せる、とあります。
- 開発者: Phoronix は、Rosenzweig 氏が Jay の開発を率いていて、2025年に Intel に加わった、と書いています。

動画の訂正です。

- 動画では、「Jay は NIR を直接受け取るので、あいだの変換が要りません」と話しました（台本254〜255行目）。NIR は、Mesa の各ドライバーが共通で使う中間表現です。Mesa のソースでは、brw も Jay も NIR を受け取り、自分の内部表現へ変換しています。Jay にも専用の内部表現と、NIR からの変換があります。Jay の違いは、全体が SSA 形式（"fully SSA"）であることと、SSA に基づくレジスタ割り当てを使うことです（[マージリクエスト !40835](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/40835)）。
- 動画では、「Skylake 以降なら設定で試せます」と話しました（台本280〜281行目）。Mesa 26.3.3 のソースは、Xe2・Xe3 以外では Jay はまだ動かないとし、強制する仕組みも Jay の開発者向けです。利用者向けに試せる、とは書かれていません。Rosenzweig 氏のスライドも、Skylake から Xe1 は "eventually"（いずれ）としています。

## 5. av2-vulkan: GPU のコンピュートで AV2 をデコードする

[av2-vulkan](https://github.com/fer-marino/av2-vulkan) は、AV2 のデコーダを、Vulkan のコンピュートシェーダーで動かすリポジトリです。リポジトリの作成は2026年12月25日（UTC）です。

- 段階: README の状態の欄は "Status: early work"（初期の取り組み）です。キーフレームとインターフレームをデコードでき、速度はこれから、とあります。
- AV2 の規格: [AV2 の公式サイト](https://av2.aomedia.org/)は、v1.0.0 を2026年5月28日としています。参照ソフトの AVM は、[v1.0.0 のタグ](https://github.com/aomediacodec/avm/releases/tag/v1.0.0)が2026年5月27日 21:59（UTC。日本時間では5月28日 6:59）で、GitHub の Release は作られていません。公式サイトの日付から、リポジトリの作成までは約7か月です。
- GPU の経路: README は、AV2 のハードウェアデコーダも、Vulkan Video の AV2 のプロファイルも無いので、今のところ GPU ではコンピュートシェーダーしか経路が無い、と書いています。Khronos の[コーデックの一覧](https://registry.khronos.org/vulkan/specs/latest/man/html/VkVideoCodecOperationFlagBitsKHR.html)でも、デコードは H.264・H.265・AV1・VP9 で、AV2 はありません。
- 速度: README は、1秒あたりの枚数を、出力を GPU に置いたまま、dav2d（CPU、スレッド数は自動）と比べた中央値（3回）で示しています。機材は AMD Ryzen 5 5600X と Radeon RX 7900 XT、Windows です。1080p の合成の映像が681枚対329枚で約2.1倍、実写は1080p が436枚対291枚、4K が162枚対106枚で、どちらも約1.5倍です。README は、計測した PC はほかの用途と共有で、バックグラウンドの負荷が約80〜90%だった、と書いています。
- dav2d: VideoLAN は [dav2d](https://code.videolan.org/videolan/dav2d) を、dav1d に似た AV2 向けのデコーダと説明しています。
- ライセンス: コードは BSD 2-Clause です。特許は、`PATENTS` に Alliance for Open Media Patent License 1.0 が別に入っています。条件の解釈はせず、使う前にリポジトリの `LICENSE` と `PATENTS` を読んでください。

動画の訂正はありません。

## まとめ

手元の機械で確かめておきたい点です。いずれも一次ソースが書いている範囲で、全員に効くわけではありません。

- Asahi Linux の M3 の機器: Asahi のカーネルを更新して、仮想マシンを試せます。報告は "should Just Work"（動くはず）と書いています。M3 の AVD・macaudio・USB の対応は議論中です（[進捗報告](https://asahilinux.org/2026/12/progress-report-7-4/)）。
- Intel の Xe2・Xe3 の GPU: Mesa が 26.3.0 以降かを確かめます（[リリースノート](https://docs.mesa3d.org/relnotes/26.3.0.html)）。問題が出たときの戻し方は `INTEL_DEBUG=no-jay` です（[環境変数の文書](https://docs.mesa3d.org/envvars.html)）。
- dav1d を使うソフト: 内蔵する dav1d が 1.6.0 以降かを確かめます。変更点は [NEWS](https://code.videolan.org/videolan/dav1d/-/blob/1.6.0/NEWS) にあります。約40%は64スレッドでの値で、4〜8スレッドでは2〜3%です（ブログの計測）。
- av2-vulkan: 試すなら、[README](https://github.com/fer-marino/av2-vulkan)の状態と、`LICENSE`・`PATENTS` を先に読みます。
- GCC の LLM スキル: 確認時点でライセンスのファイルが無いので、使う前に[リポジトリ](https://github.com/JeffreyALaw/LLM-SKILLS)の記載を確かめます。

動画の締めくくりで案内した、Bazel を Java から Rust へ移す計画は、[2026年12月28日（月）の記事](/posts/2026-12-28-linux-oss-trend/)で取り上げています。

## 参考リンク

- [Asahi Linux 進捗報告「Linux 7.4」](https://asahilinux.org/2026/12/progress-report-7-4/)
- [gcc-patches の Jeff Law 氏の投稿](https://gcc.gnu.org/pipermail/gcc-patches/2026-December/746227.html)
- [GCC の AI ポリシー](https://gcc.gnu.org/ai-policy.html)
- [dav1d 1.6.0 "Concorde"（Jean-Baptiste Kempf 氏）](https://jbkempf.com/blog/2026/dav1d-1.6.0/)
- [Mesa の Jay の README](https://gitlab.freedesktop.org/mesa/mesa/-/blob/main/src/intel/compiler/jay/README.md)
- [av2-vulkan](https://github.com/fer-marino/av2-vulkan)
