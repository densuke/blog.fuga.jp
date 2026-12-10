---
title: "Cisco の脆弱性、CVSS 6.5 でも SIR は Critical（2026/12/11 Linux・OSSトレンド）"
date: 2026-12-11T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "Linux カーネル", "BPF", "Cisco", "Neovim", "Rust", "Zed", "GPU", "オープンソース"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

同じ脆弱性に 6.4 と 7.8 という別々の点数が付いていたら、どちらを見て対応の順番を決めればよいのでしょうか。この問いは、2026年12月11日（金）の動画の1本目と5本目に共通しています。1本目の Linux カーネルの CVE-2026-52910 は、採点者によって 6.4 と 7.8 に分かれています（いずれも CVSS 3.1 で、6.4 は Red Hat、7.8 は kernel.org の採点）。5本目の Cisco Secure Email Gateway の CVE-2026-131530 は、CVSS 3.1 では 6.5（Medium）ですが、Cisco は別の指標である SIR を Critical としています。確認時点は2026年12月11日（日本時間）です。

残りの3本は、Neovim 0.13、rustc に TPDE をつなぐ取り組み、GPUI の独立リポジトリ化で、5本はそれぞれ別の発表です。動画のテーマは、点数や速さの数字の奥にある条件を見ることでした。rustc と TPDE も、速い部品に替えた最初の計測では時間がほとんど縮まなかった例として並んでいます。この共通点は動画と書き手が読み取ったもので、各社がそう述べているわけではありません。各節では数値や日付を一次ソースの言葉で確かめ、CVSS には版と採点者を添えました。一次ソースと食い違った動画の発言は、1本目と4本目の節の最後に「動画の訂正」として載せています。

動画の題「メール1通でroot奪取! カーネルとCiscoの穴 スコアMediumを信じていい? 2026年12月11日(金)」のうち、「奪取」「穴」は本文では使わず、一次ソースの言い方に置き換えました。「メール1通」については5本目の節で触れます。動画は日本時間の12月11日 5:32 に公開されました。

{{< youtube "DYBOzWJy0fM" >}}

## 1. Linux カーネルの BPF reuseport（CVE-2026-52910）

[CVE-2026-52910](https://nvd.nist.gov/vuln/detail/CVE-2026-52910) は、SO_REUSEPORT のソケットに取り付ける classic BPF（cBPF）のプログラムを、読み手が抜けるのを待たずに解放してしまう欠陥です。採番機関の kernel.org（CNA）の説明は、取り外した cBPF のプログラムが即座に解放されるため、解放済みのメモリを参照する use-after-free が起きうる、というものです。CVE の公開は2026年6月19日です。12月9日・12月10日の記事で扱った CVE-2026-143532（TCP の SO_REUSEPORT のバインドの問題）とは別の脆弱性です。

- 条件: CNA は、権限のない一般のローカルユーザーが、SO_REUSEPORT を設定した UDP ソケットに cBPF のフィルタを取り付ける経路で、CAP_NET_ADMIN は要らず、ユーザー名前空間も要らない、と採点の理由に書いています。攻撃元はローカルです。
- 影響する版: CVE レコードは Linux 4.5 以降です。入り口は2016年1月のコミットです。
- 修正: [修正コミット 18fc650ccd7f](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=18fc650ccd7fe3376eca89203668cfb8268f60df)は、Kuniyuki Iwashima 氏の作で、cBPF のときだけ解放を RCU の猶予期間のあとまで遅らせます。eBPF は従来どおりです。CVE レコードでは Linux 7.1 で修正され、安定版は 5.10.259、5.15.210、6.1.176、6.6.143、6.12.94、6.18.36、7.0.13 に修正が入っています。
- 攻撃の具体的な手順は、ここには書きません。

点数は採点者ごとに違います。

- kernel.org（CNA）: CVSS 3.1 で 7.8（High）です。ベクタは攻撃に必要な権限が低（PR:L）、攻撃の複雑さも低（AC:L）です。
- Red Hat: CVSS 3.1 で 6.4（Medium）です。ベクタは攻撃の複雑さが高（AC:H）、必要な権限が高（PR:H）です。Red Hat の API 上、この採点の状態は暫定（draft）です。Red Hat の CVE データは、RHEL では eBPF が root に限られるため Moderate と評価した、と書いています。
- NVD: 独自の採点はなく、上の2つを副次の採点として載せています。
- Ubuntu: [セキュリティページ](https://ubuntu.com/security/CVE-2026-52910)は、Ubuntu の優先度を High とし、CVSS 3 の点数として 6.4（Medium）を載せています。

6.4 と 7.8 の差は、攻撃に必要な権限と複雑さの見積もりの違いです。問題の経路は eBPF ではなく cBPF の取り付けで、CNA は CAP_NET_ADMIN が要らないと書いています。そのため、eBPF を制限する設定だけで安全と判断することはできないと、書き手は考えます。

悪用について、CISA はこの CVE を KEV に追加しました。KEV の記載では、追加は2026年12月9日、対応期限は12月12日（土）です（KEV に書かれた日付のままで、日本時間には換算していません）。KEV の説明は、ローカルの攻撃者が権限を昇格し、root 権限での実行に至るおそれがある（potentially obtain root-level execution）と書いています。CVE の説明と CNA の採点理由は、root とまでは書いていません。悪用を確認した主体は、KEV には書かれていません。

ディストリビューションの状態は、確認時点で次のとおりです。Ubuntu は系列ごとに修正版があります（26.04 は 7.0.0-31.31、24.04 は 6.8.0-146.146、22.04 は 5.15.0-198.208）。Red Hat は RHEL 8〜10 を「Fix deferred」としています。

動画の訂正です。

- 動画では、台本66〜67行目（パネルは67行目）で「脆弱性データベースのOSVには、別の評価として7.8も載っています」と話しました。7.8 は OSV の評価ではなく、kernel.org（CNA）が CVSS 3.1 で付けた評価です。OSV はそれを転載しています。

## 2. Neovim 0.13

Neovim 0.13 の GitHub でのリリースは、2026年12月9日 17:42 UTC（日本時間では12月10日 2:42）です。[公式の告知記事](https://neovim.io/news/release-0.13/)の題は「Neovim 0.13: Multicursor, Remote-SSH, vim.async」です。

- マルチカーソル: `Q` か Ctrl+クリックでカーソルを置き、ノーマル、ビジュアル、インサートのどのモードでも各カーソルに操作が及びます。`Q` は、そのカーソル位置のトグルです。`gQ` で直前のマルチカーソルを復元できます。カーソルの API は、`nvim.multicursor` 名前空間の extmark を足したり外したりする形です。
- CmdAtom: 告知は、すべての利用者の操作が CmdAtom イベントを発行し、入力処理の大幅な強化であり、マルチカーソルの土台になる、と説明しています。
- vim.async: 告知は、コルーチンをもとにした構造化された並行処理だと書いています。JavaScript の async/await と違い、関数に async の「味付け（flavored）」はなく、タスクの中ならどの関数からでも待てます。キャンセルも組み込みです。
- `:connect` と `:detach!`: `:connect` は、手元で動いている Nvim や SSH で届くホストを見つけて接続します。`:detach!` は、UI が突然閉じても Nvim が動き続けるようにします。告知はこれを「tmux mode」と呼んでいます。
- netrw: ファイル一覧は、dir.lua という小さな Lua のスクリプトに置き換わりました。旧 netrw は既定では読み込まれませんが、`:packadd netrw` で使えます。ZIP の閲覧も dir.lua の拡張で、読み取り専用です。
- そのほか: `autoread` がファイルの監視を使うようになり、`vim.ui.img` が kitty のグラフィックスプロトコルで画像を表示します。

更新する人が見ておく点があります。`news.txt` の BREAKING CHANGES によると、`Q` と `v_Q` は、直前に記録したレジスタの再生ではなく、マルチカーソルの追加になりました。従来の動作に戻す手順は `news.txt` にあります。

告知の署名者は Justin M. Keyes で、0.13 を「2014年に立てた計画に照らして、自分にとって初めて完成品だと感じられるリリース」と書いています。これは本人の主観の表明です。

動画の訂正はありません。

## 3. rustc と TPDE

技術ブログ [technop.org の記事](https://technop.org/blog/tpde/)（2026年12月8日付）は、rustc に TPDE というコード生成のバックエンドをつなぐ取り組みと、その計測結果を書いています。TPDE は、[リポジトリ](https://github.com/tpde2/tpde)の README によると、既存の SSA 形式の中間表現に合わせられる、高速なコンパイラバックエンドのフレームワークです。主な目的は、妥当な（-O0 相当の）コードの品質を保ちつつ、コンパイルの遅延を小さくすることです。[論文](https://arxiv.org/abs/2505.22610)の著者は Schwarz、Kamm、Engelke で、対象は ELF ベースの x86-64 と AArch64 です。ライセンスは Apache-2.0 WITH LLVM-exception です。ブログは、TPDE がかつては何かの略称だったかもしれないが、今は LLVM と同じく単なる名前だと注記しています。

- 速さの比較: ブログは、Clang でも rustc でも、同じ作業は TPDE のほうが LLVM より 10〜20倍速く、実行時の性能は同程度だと書いています。比べる相手は最適化なしの LLVM（-O0）で、README も LLVM の -O0 との比較で 10〜20倍とし、論文は SPECint 2017 で LLVM -O0 の 8〜24倍としています。
- 初回の計測: libwild のビルドで、コード生成の作業の割合は、LLVM の 24% から TPDE で 1.2% に下がりました。ところが、コード生成にかかった時間は LLVM で 13.3 秒、TPDE で 13.1 秒で、差は 1.5% でした。
- 原因: rustc のフロントエンドが、モジュールごとに LLVM の中間表現を1つずつ順に作っていたためです。ブログは、フロントエンドの並列化の PR が積み重ねられ、並列フロントエンドは最近 nightly で既定になったと書いています。
- その後の計測: 対象は ripgrep のクリーンなデバッグビルドです。基準は現在の main の rustc と LLVM で 6.999 秒、メモリは 495.3 MiB でした。フロントエンドの並列化などの改善を入れ、バックエンドは LLVM のままにすると 5.739 秒（基準比 -18.0%）で、メモリは 550.7 MiB（+11.2%）に増えました。同じ改善にバックエンドの TPDE を組み合わせると 5.226 秒（基準比 -25.3%）で、メモリは 445.9 MiB（-10.0%）です。TPDE の分だけの差は、5.739 秒と 5.226 秒の比較になります。測定は 24コアの 5.5GHz の Intel i9 で、フロントエンドを 8並列にした、ブログの著者による一条件の値です。

つまり、初回の計測（libwild）では TPDE に替えてもコード生成の時間がほとんど縮まず、並列化を入れた後の計測（ripgrep）で、ビルドの時間が基準より 18.0〜25.3% 縮みました。

現状の制約は、ブログによると、rustc をソースからビルドする必要があること、LTO を使うとエラーになること、高い最適化レベルでは警告が出ること、多くの PR がレビュー待ちであることです。rustup のコンポーネントとして配ることは、今後の作業項目です。Rust のビルドの遅さは、Rust 公式ブログの State of Rust Survey で、[2024年の結果](https://blog.rust-lang.org/2025/02/13/2024-State-Of-Rust-Survey-results/)では最上位に挙がり、[2025年の結果](https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results)でも上位に残っています。

動画の訂正はありません。

## 4. GPUI の独立リポジトリ化

Zed の公式ブログ「[GPUI Has Its Own Repository](https://zed.dev/blog/gpui-own-repository)」（Nathan Sobo 著、2026年12月9日付）は、GPUI が Zed のリポジトリから独立し、[zed-industries/gpui](https://github.com/zed-industries/gpui) に移ったと書いています。ライセンスは Apache-2.0 で、crates.io には新しい版 0.3.0 が公開されました（2026年12月9日 17:39 UTC、日本時間では12月10日 2:39）。README は GPUI を、Zed と Delta の作り手による、Rust 向けの GPU で描画する UI フレームワークと説明しています。

- 描画: README は、Metal、DirectX 11、wgpu、WebAssembly の描画を挙げ、設計の目標を 120fps としています。
- 版の状態: README は、1.0 より前で、API が壊れる変更が入りうると書いています。対応する最低限の Rust のバージョンの保証はなく、最新の stable に追従します。
- 依存のパッチ: Cargo は依存側の `[patch]` を無視するため、必要な場合は、使うアプリのルートの Cargo.toml に書きます。README が挙げる対象は、calloop、khronos-egl、windows-capture、wasm_thread の4つです。
- 同梱物: ブログによると、リポジトリには AGENTS.md と、コーディングエージェント向けのスキルが入っています。

独立の理由として、ブログは次の2点を挙げています。1点目は、Rust でアプリを作ることを選ぶチームが増えていることです。ブログは、エージェントが Rust を書く手間を変えたとして、時間はかかったものの、今は Rust をうまく書き、たいてい最初から正しく書けると書いています。これは Sobo の主張として読みます。2点目は、GPUI の利用者から、独立したリポジトリを求める声が繰り返し届いたことです。これとは別の事実として、Zed が2026年8月12日に発表した [Delta](https://zed.dev/blog/introducing-delta) のブラウザ版のために、GPUI は WebAssembly に移植されました。同じ Rust のコードが WebAssembly にコンパイルされ、ブラウザで描画されます。

動画の訂正です。

- 動画では、台本266行目（中の人）で「crates.ioにあったgpui 0.2.2は、本体から11か月ほど遅れた時点のコードでした」と話しました。「11か月」の出所は確認できませんでした。crates.io の記録では、0.2.2 の公開は2025年10月22日、0.3.0 の公開は2026年12月9日（UTC）で、間は約13か月です。

## 5. Cisco Secure Email Gateway（CVE-2026-131530）

Cisco は、2026年12月9日 16:00 GMT（日本時間では12月10日 1:00）に、[Security Advisory](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW)を公開しました。CVE-2026-131530 は、Anti-Spam エンジンの欠陥です。Cisco の説明は、メールのヘッダの解析処理の保護が不十分で、認証なしのリモートの攻撃者が、基盤の OS 上で root 権限でコマンドを実行できる、というものです。攻撃は、特定の SMTP ヘッダにコードを隠したメールを細工し、影響を受ける機器を通して送ることで成り立ちます。「メール1通」は題の言い方で、告知は枚数を数えていません。弱点の種類は CWE-95（eval injection）です。具体的なヘッダやメールの形は、ここには書きません。

- 対象: 設定に関係なく、Anti-Spam エンジンが 3.13.3-118 より前の、物理と仮想の Secure Email Gateway です。Secure Email and Web Manager と Secure Web Appliance は影響を受けません。
- 修正と回避策: Anti-Spam エンジン 3.13.3-118 以降で修正されています。回避策はありません。
- 更新: Anti-Spam エンジンの更新にソフトウェアのアップグレードや製品の再起動は要らず、自動更新が有効なら利用者の作業は不要です。自動更新を無効にしている場合は手動で更新します。手順は Cisco の告知にあります。
- クラウド版: Secure Email Cloud Gateway は、利用者の作業は不要です。侵害の兆候があった顧客には、Cisco が直接連絡しています。

点数と評価は2つあります。

- CVSS: 3.1 で 6.5（Medium）で、Cisco が採点した値です。機密性と完全性が低、可用性は影響なしです。NVD は独自の採点をせず、Cisco の値を載せています。
- SIR（Security Impact Rating）: Critical です。CVSS とは別の指標です。Cisco は、点数が示す Medium ではなく Critical とした理由を、個別には最大でも Medium と評価される弱点の連鎖で、組み合わさると攻撃者が root に権限を昇格できるため、と書いています。修正版は連鎖の全体を止めます。

悪用について、Cisco PSIRT は、2026年12月に悪用を認識したと書いています。日付は書かれていません。CISA もこの CVE を KEV に追加しました。KEV の記載では、追加は12月9日、期限は12月12日（土）です（1本目と同じく KEV の日付のまま）。KEV に載る Secure Email Gateway の脆弱性は、追加日で見ると9月14日の CVE-2026-76461（[9月16日の記事](https://blog.fuga.jp/posts/2026-09-16-linux-oss-trend/)）、10月14日の CVE-2026-76519（[10月16日の記事](https://blog.fuga.jp/posts/2026-10-16-linux-oss-trend/)）に続く3件目です。この3件は別の脆弱性です。

侵害が疑われる場合、Cisco の告知は次の点を挙げています。

- クラスター: 機器間の通信に使った SSH の秘密鍵に、侵害された機器からアクセスされるおそれがあり、他のメンバーにも及びかねません。侵害された機器を1台でも含むクラスターは、全メンバーを安全な構成に戻すよう強く勧めています。
- ログ: 攻撃者が痕跡を消したり隠したりする可能性があるため、機器の外のネットワークログとファイアウォールのログを突き合わせます。
- 保全: 侵害された機器をアップグレード、再起動、リロードすると、フォレンジックのデータやログが失われるおそれがあります。物理の機器で悪用が疑われるときは、Cisco TAC への連絡を勧めています。

動画の訂正はありません。

## まとめ

点数だけで順番を決める前に、誰が何の版で採点したか、別の指標がどうなっているかを確かめます。rustc と TPDE の例のように、速さの数字も、どの部分をどの条件で測った値かを見てから読む必要があると、書き手は考えます。確認する点を、各節の一次ソースの範囲で挙げます。

- カーネル（CVE-2026-52910）: 使っている系列が、修正版（5.10.259、5.15.210、6.1.176、6.6.143、6.12.94、6.18.36、7.0.13、または 7.1 以降）に入っているかを確かめます。eBPF を制限する設定だけでは判断できません。ディストリビューションのカーネルは、各社の案内で修正の有無を見ます（[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-52910)、[Ubuntu](https://ubuntu.com/security/CVE-2026-52910)、[Red Hat](https://access.redhat.com/security/cve/CVE-2026-52910)）。
- Cisco Secure Email Gateway: オンプレミスの機器は、Anti-Spam エンジンが 3.13.3-118 以降かを確かめ、自動更新が無効なら手動で更新します。侵害の兆候の確認と、疑わしい場合の対応は、Cisco の告知に従います（[Security Advisory](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW)）。
- Neovim: 更新する前に、`Q` が直前に記録したレジスタの再生ではなくマルチカーソルになる点を確かめます。旧 netrw が要るなら `:packadd netrw` を使います（[news.txt](https://github.com/neovim/neovim/blob/v0.13.0/runtime/doc/news.txt)、[plugins.txt](https://github.com/neovim/neovim/blob/v0.13.0/runtime/doc/plugins.txt)）。
- TPDE: rustc をソースからビルドする必要があり、LTO はエラーになります。試すなら、ブログの制約の項を確かめます（[技術ブログ](https://technop.org/blog/tpde/)）。
- GPUI: 1.0 より前で、API が壊れる変更がありえます。依存のクレートの不具合は、README の一覧から必要なパッチをアプリ側に足します（[README](https://github.com/zed-industries/gpui#optional-dependency-patches)）。

## 参考リンク

- [NVD: CVE-2026-52910](https://nvd.nist.gov/vuln/detail/CVE-2026-52910)
- [修正コミット 18fc650ccd7f（git.kernel.org）](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=18fc650ccd7fe3376eca89203668cfb8268f60df)
- [Red Hat: CVE-2026-52910](https://access.redhat.com/security/cve/CVE-2026-52910)
- [Ubuntu: CVE-2026-52910](https://ubuntu.com/security/CVE-2026-52910)
- [Neovim 0.13 の告知](https://neovim.io/news/release-0.13/)
- [Neovim v0.13.0 のリリース](https://github.com/neovim/neovim/releases/tag/v0.13.0)
- [technop.org: TPDE](https://technop.org/blog/tpde/)
- [TPDE のリポジトリ](https://github.com/tpde2/tpde)
- [TPDE の論文（arXiv:2505.22610）](https://arxiv.org/abs/2505.22610)
- [Zed: GPUI Has Its Own Repository](https://zed.dev/blog/gpui-own-repository)
- [zed-industries/gpui](https://github.com/zed-industries/gpui)
- [Cisco: cisco-sa-esa-code-inj-8zUTerfW](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW)
- [NVD: CVE-2026-131530](https://nvd.nist.gov/vuln/detail/CVE-2026-131530)

（2026/12/11 Linux・OSSトレンド）
