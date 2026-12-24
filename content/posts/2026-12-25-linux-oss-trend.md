---
title: "「点が1つ無い」と Ops Manager のパスワード書き換え（2026/12/25 Linux・OSSトレンド）"
date: 2026-12-25T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "MongoDB", "Unicode", "Hugging Face", "AI", "サプライチェーン", "mold", "Rust", "Linux カーネル", "QUIC", "Debian"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

CVSS 3.1 で 9.8。MongoDB が、自社の管理ツール Ops Manager の CVE-2026-155101 に付けた深刻度です。

2026年12月25日（金）の動画は、「点が1つ無いだけで! MongoDB管理者乗っ取り 14年潜んだ穴も発覚 2026年12月25日(金)」という題で、5本の話題を扱いました。テーマは「見た目ではほぼ分からない小さな差が、安全の大きな差になる」です。このテーマでくくれるのは、1本目（Ops Manager）、2本目（Hugging Face 上のリポジトリ群）、5本目（カーネルの TUN ドライバー）と、動画の締めくくりで触れた3本目の ARM64 保護の話です。4本目のカーネル内 QUIC は、このテーマには入れません。これらをテーマで結ぶのは書き手の考察で、各節では一次ソースの記述に戻ります。

確認時点は2026年12月25日（日本時間）です。一次ソースと食い違った発言の訂正は、1本目、3本目、4本目、5本目の節の末尾にまとめています。2本目に訂正はありません。

{{< youtube "FM7LyYBmF0c" >}}

## 1. MongoDB Ops Manager の CVE-2026-155101

MongoDB は、自社が CNA として出した [CVE の記録](https://www.cve.org/CVERecord?id=CVE-2026-155101)で、Ops Manager のパスワードリセット機能にある Unicode の大文字小文字の扱いの食い違いにより、自己登録が有効な環境（初期設定で有効）では、認証のない第三者が、Global Owner を含む他のローカルユーザーのパスワードを書き換えられる、と書いています。分類は CWE-178（大文字小文字の扱いの不備）です。動画の題の「点が1つ無い」は、点のない i（U+0131）を指します。記録が書く原因は、Unicode の大文字小文字の扱いの食い違いまでです。

- 深刻度: CVSS 3.1 で 9.8（Critical）、CVSS 4.0 で 9.3 です。この値を付けたのは MongoDB（CNA）で、[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155101) は確認時点で "Awaiting Analysis"、NVD 自身の分析はまだありません。
- 影響版と修正版: CVE の記録は、8.0.0 から 8.0.28 まで、9.0.0 から 9.0.2 までを影響版とし、8.0.29 と 9.0.3 で直ると書いています。MongoDB の[リリースノート](https://www.mongodb.com/docs/ops-manager/current/release-notes/application/)では、この2つの版は2026-12-03 のリリースで、パスワードリセット機能の Unicode の大文字小文字の扱いの食い違いを直した、と書かれています。
- 日付: CVE の記録の公開は、UTC で2026年12月22日 17:50（日本時間 12月23日 2:50）です。修正版のリリースは、その19日前でした。
- 記録の更新: 12月24日 0:00（UTC。日本時間 9:00）の更新で、影響版の書き方が `lessThanOrEqual` から `lessThan` に変わりました。更新前の記録は 8.0.29 と 9.0.3 まで影響版に含める書き方で、更新後は、この2つが修正版であることが記録からも読み取れます。
- 対象: 記録が対象とする製品は Ops Manager です。Atlas やデータベース本体（mongod）について、記録は何も書いていません。
- 回避策: 設定項目 `mms.user.invitationOnly` は、[設定リファレンス](https://www.mongodb.com/docs/ops-manager/current/reference/configuration/)で「true なら、新しいユーザーは招待でのみ登録できる」と説明されています。この設定で本件を防げるとは、MongoDB の一次ソースには書かれていません。修正版への更新が根本的な対処です。
- 確認方法: MongoDB の[監査イベントの一覧](https://www.mongodb.com/docs/ops-manager/current/reference/audit-events/)には、ユーザーの作成、メールアドレスの変更、パスワードリセットのメール送信とリセットの成功を表すイベントがあります。
- 悪用: CISA の KEV（既知の悪用された脆弱性）のカタログ（2026.12.23 版）に、この CVE は載っていません。CISA の SSVC の記載も、2026年12月22日 18:17（UTC）の時点で Exploitation は "none" です。悪用の報告は、確認時点で見つけられていません。
- 兄弟の CVE: 同じ Ops Manager には、[CVE-2026-159120](https://www.cve.org/CVERecord?id=CVE-2026-159120)（CVSS 3.1 で 9.4）と CVE-2026-159121（同 7.2）もあります。CVE の記録は、影響版を 7.0.0 から 7.0.23 未満、8.0.0 から 8.0.25 未満とし、9.x は含めていません。MongoDB は、8.0.27（2026-09-30）のリリースノートに、この2件に当たる修正を書いています。

動画の訂正です。動画では、兄弟にあたる2件の CVE が同時に公開されたと話しました（台本81行目）。CVE の記録の公開は、CVE-2026-155101 の約1日後（日本時間の12月24日）でした。

## 2. JFrog が見つけた Hugging Face 上のリポジトリ群

セキュリティ企業 JFrog の研究者 Ofri Ouzan 氏が、2026年12月23日に[調査記事](https://research.jfrog.com/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/)を公開しました。題は "an Attacker's AI Infrastructure Testing Lab" で、Hugging Face 上で、規則的な名前を付けた40超のリポジトリを見つけた、という内容です。

- アカウント: 関わっていたのは2つのアカウントです。1つは2026年12月20日に登録され、同じ日に40のモデルのリポジトリを公開しました。もう1つは2023年7月30日に登録された古いアカウントです。JFrog は、2つの活動の結びつきは強いとしながら、誰が操作しているかは特定できない、と書いています。同じ運用者の場合と、古いアカウントの公開権限が不正に使われた場合の、どちらも考えられるとしています。
- 内容: JFrog によると、操作者は1つの手口に頼らず、安全でない逆シリアル化、SSRF、不正な形式の SafeTensors の読み込み、ファイルの差し替えなど、異なる弱点を調べるためのリポジトリを並べていました。pickle 形式のペイロードは主に4種類に分かれ、クラウドの資格情報を含む環境変数の収集や、内部サービスとクラウドのメタデータの偵察を行い、集めた情報を外部へ送ろうとする設計だった、と JFrog は書いています。具体的な識別子やペイロードの中身は、ここでは書きません。
- コミット履歴: あるリポジトリでは、SafeTensors の拡張子のファイルが、正常なテンソルと悪意ある pickle の間で何度も入れ替わっていました。最後の2回のコミットの間隔は17秒です。JFrog は、この流れを TOCTOU（検査してから使うまでの間に中身を差し替える手法）の検証に似ていると見ています。ただし JFrog は "do not, by themselves, prove that the targeted service has such a validation-to-loading race"（これだけでは、標的のサービスにそのような競合があることは証明されない）と書いています。SafeTensors が迂回できると示されたわけではありません。
- 標的: JFrog は、Hugging Face 上の LoRA モデルを取得して処理するバックエンドを狙った設計に見え、fal.ai を標的と見ることを示す複数の兆候がある、と書いています。標的が実際に侵害されたかどうかは、JFrog も確認できていません。
- 動機: JFrog は、操作者の素性も最終的な動機も確かめられないとしています。独立した研究と、許可のないテストは、似た技法を使いうるためです。また、リポジトリには、許可を受けた調査であることを示す情報が無い、とも書いています。

動画の訂正はありません。

## 3. mold 3.1

高速リンカー mold の 3.1 が、[リリースノート](https://github.com/rui314/mold/releases/tag/v3.1.0)によると、UTC の2026年12月24日 5:13（日本時間 14:13）に公開されました。その前の 3.0 は日本時間の10月5日 19:23 に公開された版で、mold を C++ から Rust に書き直した後の初回のリリースです。

- macOS と Windows: 3.1 のリンカーは、Linux などの ELF 系に加えて、macOS（ARM64 と x86-64）と Windows（x86-64）向けのプログラムもリンクできます。リリースノートは、Chromium や Clang のような大きな実プログラムをすでにビルドできるが、このリンカーの初回のリリースなのでベータとみなす、と書いています。ELF 版のリンカーには影響しません。
- 速度: リリースノートの記述では、macOS で Chromium をリンクするとき、Apple の `ld` の1.7倍の速さです。Windows では、Chromium で LLVM の `lld-link` の4〜5倍、Godot で Microsoft の `link.exe` の4.5倍とあります。リリースノートに測定の機材や設定は書かれていないので、条件は分かりません。
- ARM64 の保護: BTI、PAC、GCS という、ARM64 の制御フローの保護機能に対応しました。リリースノートは、これまでは、すべてを `-mbranch-protection` 付きでコンパイルしても、mold でリンクしたプログラムではこれらの機能が有効にならなかった、と書いています。
- デバッグ情報: 新しいオプション `--compact-debug` は、リンク時間が延びる代わりに、デバッグ情報を小さくします。圧縮していないデバッグ情報の大きさが、Godot で33%、Clang で31%、Firefox で18%減った、とリリースノートにあります。
- 入手: リリースノートによると、crates.io から `cargo install mold` で入れられます。確認時点の README は、ビルドに Rust 1.99 以上が必要だと書いています。インストール後に作るシンボリックリンクの名前は、macOS では `ld64.mold` にします。
- 作者: README は、mold の作者を LLVM の lld の「元の開発者（original developer）」と書いています。

動画の訂正です。動画では、mold の作者を lld の「主要な開発者でもあった」と紹介しました（台本186行目）。README の記述は「元の開発者」です。また、3.0 の公開から3.1までを「書き直して2か月で」と話しました（台本189行目）。3.0（日本時間 10月5日）から3.1（日本時間 12月24日）までは約2か月半です。

## 4. Linux 7.5 に入ったカーネル内 QUIC の初期インフラ

Linus Torvalds 氏が、UTC の2026年12月22日 16:20（日本時間 12月23日 1:20）に、net-next-7.5 の pull を取り込みました。[マージのコミット](https://github.com/torvalds/linux/commit/d24a68d5c00e)に載った Jakub Kicinski 氏の pull 文は、QUIC について、"Add the first part of the QUIC protocol implementation, primarily for in-kernel network storage and filesystems. Only infrastructure and core components for now, the sockets are not functional yet."（QUIC の実装の第1部を追加する。主にカーネル内のネットワークストレージとファイルシステム向け。今は基盤と中核部分だけで、ソケットはまだ動作しない）と書いています。

- 経緯: [net-next へのマージ](https://github.com/torvalds/linux/commit/02e8a63b4685)は、UTC の2026年11月30日 11:22（日本時間 20:22）です。カバーレターの題は `[PATCH net-next v19 00/15]` で、15本のパッチのシリーズの第19版です。開発者は Xin Long 氏です。
- 版の数え方: 2024年3月に Xin Long 氏が出したのは、別の題の RFC です。現在の題のシリーズは2025年7月に投稿が始まり、第19版が2026年11月22日（UTC）に出ました。
- 設計: カバーレターによると、QUIC は UDP の上で動く暗号化された多重化トランスポートです。TLS のハンドシェイクのメッセージの処理と作成だけをユーザー空間に任せ、それ以外の QUIC の処理はカーネルの中で行います。ソケットは `IPPROTO_QUIC`（`IPPROTO_MPTCP` と同様の形）で開きます。この値を定義した[パッチ](https://github.com/torvalds/linux/commit/9c70f91796fe)は、QUIC には IANA が割り当てた番号が無く、`IPPROTO_QUIC` は QUIC のソケットを開くときに使う値にすぎない、と書いています。カバーレターによると、QUIC のモジュールは現時点で "EXPERIMENTAL" と表示されます。
- 性能: カバーレターは、QUIC が kTLS（カーネルの TLS）より遅い理由として、QUIC 向けの GSO（大きなデータを一度に渡す仕組み）が無いこと、送信側での余分なコピー、ヘッダー保護のための追加の暗号化、ストリームデータのヘッダーが長いこと、の4つを挙げています（"may be attributed to"）。開発者が載せた表は、100G の NIC で iperf を使って測った値で、メッセージ 64KB・MTU 9000 の行は、QUIC が 8.04Gbit/s、kTLS が 11.4Gbit/s です。
- 使い道: カバーレターは、Samba に統合されたこと（Stefan Metzmacher 氏）、tlshd が SMB や NFS の QUIC を可能にすること、curl への統合が進められていることを挙げています。

動画の訂正です。動画では、「2024年3月の最初の案から第19版まで」と話しました（台本256〜258行目）。2024年3月の案は別の題の RFC で、第19版は2025年7月に始まった現在の題のシリーズの版数です。また、「内部ではUDPの仕組みを使う設計なので、新しいIPプロトコル番号を割り当てる必要もありません」と話しました（台本268〜269行目）。カーネルのパッチの記述は、QUIC に IANA が割り当てた番号はなく、`IPPROTO_QUIC` は `IPPROTO_MPTCP` と同様にソケットを開くための値にすぎない、というものです。さらに、Linux 7.5 の安定版を「2027年2月末ごろ」と話しました（台本294〜295行目）が、一次ソースに時期の記述はなく、予測でした。

## 5. カーネルの CVE 548件の公開と TUN の CVE-2026-146388

カーネルの CVE の告知を流す [linux-cve-announce](https://lists.openwall.net/linux-cve-announce/2026/12/22/) の2026年12月22日の一覧は、548通で、CVE の番号は548件すべて異なります。ただし、この日が最も多かった日ではありません。同じ一覧で、11月30日は1,261通、12月3日は624通です。11月24日から12月7日までの2,310通は、[12月10日の記事](/posts/2026-12-10-linux-oss-trend/)の数字と同じです。

カーネルの[公式文書](https://docs.kernel.org/process/cve.html)は、ほとんどのバグは悪用されうるが、修正の時点では悪用の可能性が分からないことが多いので、CVE の割り当て側は慎重に、バグ修正のすべてに番号を付ける、と説明しています。件数が多く見えるのは、この方針によります。

TUN ドライバーの use-after-free が、[CVE-2026-146388](https://lists.openwall.net/linux-cve-announce/2026/12/22/142)です。

- 原因: 告知によると、以前は `__tun_detach()` がポインターを消していましたが、2012年の変更で消す処理が外れ、閉じたあとにパケットが残ると、ソケットが解放済みのファイルを指したままになります。netfilter などの機能が、そのポインターを読みます。
- 影響: 告知は、権限のないユーザーが、ユーザー名前空間とネットワーク名前空間の中から、任意のカーネルメモリを8バイト読める、と書いています。特権昇格とは書いていません。
- 導入: 告知は、導入を Linux 3.6 とし、コミット 66d1b9263a37（2012年8月9日）の名前を挙げています。同じコミットは、安定版の 3.4.9 と 3.5.2 にも入っています。2012年8月から2026年12月22日までは、約14年4か月です。
- 修正: 修正は[コミット 14eed1b19c66](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=14eed1b19c6680dd9c8f6d8db5092a5fdeacb123)で、閉じる処理の中でポインターを消す1行の追加です。作者の投稿は11月28日、コミットは12月7日でした。修正版は 6.1.196、6.6.166、6.12.123、6.18.69、7.3.10、7.4 です。
- 深刻度: CVSS 5.5 は、セキュリティ企業 Aviatrix の記事にある値です。CVE の記録にも、[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146388) にも、確認時点で採点はありません。
- Debian: 確認時点（2026年12月25日）の [Debian Security Tracker](https://security-tracker.debian.org/tracker/CVE-2026-146388) は、Debian 12（bookworm）と Debian 13（trixie）の security 版を vulnerable としています。sid は 7.3.10-1 以降で修正済みです。
- ksmbd: 同じ日の [CVE-2026-146274](https://lists.openwall.net/linux-cve-announce/2026/12/22/24) は、カーネル内のファイル共有サーバー ksmbd が、細工されたリクエストで範囲外を読む問題です。影響は 7.2.6 以降の 7.2 系と 7.3 系で、修正は 7.3.10 と 7.4 です。

動画の訂正です。動画では、導入コミットを「当時のコードを整理したコミット」、「余分な処理を省いたつもり」と話しました（台本327行目、329行目）。2012年8月のコミットは、ポインターを消すと NULL 参照でカーネルが停止する別の不具合を直す修正で、後始末を解放時の処理に任せるために、その1行を外したものでした。

## まとめ

実務で確かめておきたい点を挙げます。いずれも一次ソースが書いている範囲です。

- Ops Manager: 使っている版が 8.0.28 以前、または 9.0.2 以前なら、[リリースノート](https://www.mongodb.com/docs/ops-manager/current/release-notes/application/)の 8.0.29 か 9.0.3 以降へ更新します。自己登録の設定は、[設定リファレンス](https://www.mongodb.com/docs/ops-manager/current/reference/configuration/)で確かめます。
- モデルの取り込み: Hugging Face の[文書](https://huggingface.co/docs/hub/security-pickle)は、pickle ファイルの読み込みで任意のコードが実行されうるとし、信頼できるユーザーや組織のモデルを読み込むよう勧めています。モデルを自動で取り込む仕組みがあれば、この点を見直します。
- カーネル: 使っているカーネルの系列が、[告知](https://lists.openwall.net/linux-cve-announce/2026/12/22/142)の修正版に当たるかを確かめます。Debian は、[Debian Security Tracker](https://security-tracker.debian.org/tracker/CVE-2026-146388) で、自分の版の状態を見ます。
- 548件の CVE: カーネルの[公式文書](https://docs.kernel.org/process/cve.html)は、割り当てられた大量の CVE の多くは、自分のシステムに関係しない、と書いています。使っている機能から確かめます。

## 参考リンク

- [CVE-2026-155101（CVE の記録）](https://www.cve.org/CVERecord?id=CVE-2026-155101)
- [JFrog: Hugging Face のコミット履歴が示した攻撃者の AI 基盤のテスト環境](https://research.jfrog.com/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/)
- [mold v3.1.0 のリリースノート](https://github.com/rui314/mold/releases/tag/v3.1.0)
- [Linux 7.5 への net-next の pull（torvalds/linux）](https://github.com/torvalds/linux/commit/d24a68d5c00e)
- [CVE-2026-146388 の告知（linux-cve-announce）](https://lists.openwall.net/linux-cve-announce/2026/12/22/142)
