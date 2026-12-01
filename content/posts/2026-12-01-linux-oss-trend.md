---
title: "WP Rocket の CVE-2026-125812 は Patchstack が悪用を観測、NixOS 26.11 は12月3日へ延期、ReFS の Linux ドライバー linux-refs 1.5.1、Proton 11.0-3 が公開、QuixiAI の NVDRIVER v0.1.0（2026/12/01 Linux・OSSトレンド）"
date: 2026-12-01T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "WordPress", "NixOS", "ReFS", "FUSE", "Proton", "Steam", "NVIDIA", "Rust", "AI"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

2026年12月1日（火）の動画の題は「AIが閉じた扉をこじ開ける! ReFSとNVIDIAをAIが解読、WP Rocketは悪用中 その速さ、信じて使えますか? 2026年12月01日(火)」です。テーマに掲げたのは、攻撃も、AI を使ったソフトウェア開発も速くなるなかで、予告して積み上げる側にどんな強さがあるか、という問いでした。

速さの側に置けるのは、WP Rocket と NVDRIVER です。WP Rocket の件では、Patchstack の観測によると、修正版の公開から6日で最初の攻撃の試みがあり、1日のうちに自動化されたキャンペーンに変わりました。NVDRIVER は、公開リポジトリの最初のコミット（11月23日 UTC）から v0.1.0 の公開（11月29日）まで6日です。積み上げる側には NixOS 26.11 を置けます。変更の中身は 26.05 で予告したとおりですが、ベータ期間が短いとして、リリースを数日延ばしました。ReFS と Proton の2本は、この対比の外にある話です。この組み分けは私の考察で、一次ソースに書かれているわけではありません。

訂正は、各節の終わりにまとめています。内容は2026年12月1日（日本時間）に確かめました。動画は11月30日 20:42 UTC（日本時間 12月1日 05:42）に公開されています。

{{< youtube "ylD7K6x6zZE" >}}

## 1. WP Rocket の CVE-2026-125812: Patchstack が悪用を観測

WP Rocket は、WordPress 向けの有料のキャッシュ・高速化プラグインです。WordPress.org のプラグインディレクトリには載っていません。CVE-2026-125812 について、[Patchstack のブログ](https://patchstack.com/articles/critical-wp-rocket-rce-cve-2026-125812-under-active-attack/)は、未認証のコード実行と分類しています。[NVD のページ](https://nvd.nist.gov/vuln/detail/CVE-2026-125812)の説明は、パストラバーサル（CWE-22）までです。NVD の状態は、確認時点で Deferred です。CVSS v3.1 の 9.8 は、CNA である Patchstack の採点で、NVD 自身の採点はありません。攻撃の具体は、ここでは書きません。

- 影響するのは 3.24.2 より前の版で、修正は 3.24.2（11月19日）です。[公式の changelog](https://wp-rocket.me/changelog/)は、"Improve validation of cached CSS, font and preconnect files" の1行です。3.24.3 が11月26日に出ていて、セキュリティの項目はありません。
- 報告は、研究者の Vorelito 氏から11月4日に Patchstack のバグバウンティ経由で行われました。Patchstack のアドバイザリの公開は11月23日、NVD への掲載は11月25日です（[Patchstack の脆弱性データベース](https://patchstack.com/database/wordpress/plugin/wp-rocket/vulnerability/wordpress-wp-rocket-plugin-3-24-2-remote-code-execution-rce-vulnerability)）。
- 悪用は、Patchstack の観測です。最初の攻撃の試みは、11月25日 15:27 UTC（日本時間 11月26日 00:27）です。Patchstack は、1日のうちに自動化されたキャンペーンになり、11月26日だけで数万件の試みをブロックした、と書いています。複数の運営者が活動している、とも書いています。独立した第三者の観測は、確認できませんでした。CISA の KEV には、2026年11月30日時点で載っていません。
- 修正版の公開から最初の観測まで、6日です。

前提となる設定について、Patchstack は、CSS の背景画像の遅延読み込み（LazyLoad for CSS background images）か、Google フォントのローカルホスト（Patchstack の表記は "Host Fonts Locally"）のどちらかがオンのサイトが対象で、どちらも既定ではオフ、性能を詰めたサイトでは一般的、と書いています。公式ドキュメントでは、後者は "Self-host Google Fonts" で、[LazyLoad for CSS background images](https://wp-rocket.me/docs/lazyload-for-css-background-images/)と同じ Media タブにあります。一方、[ZeroPath のブログ](https://zeropath.com/blog/cve-2026-125812-wp-rocket-path-traversal-rce)は、公開情報では必要な設定は示されていない、設定がオフであることを古い版が安全な根拠にはしない、版の境界が確かな基準だ、と書いています。

確認と対処は、Patchstack の記述の範囲では次のとおりです。3.24.2 以降へ更新する。すぐ更新できなければ、上の2つの機能をどちらもオフにする。更新は新しい攻撃を止めますが、すでに置かれたファイルは消しません。`wp-content` の下（`wp-rocket-config`、`uploads`、`wp-content` 直下）に見覚えのない PHP ファイルがないかを確かめます。

利用規模について、WP Rocket の[公式サイト](https://wp-rocket.me/)は、"5.6M+ websites worldwide" と案内しています。ベンダー自身の数字で、ZeroPath は、独立した計測ではないと整理しています。

動画の訂正です。

- 動画では、「有効インストール数は550万を超えている」と伝えました。WP Rocket は WordPress.org に載っていないため、「有効インストール数」にあたる指標はありません。数字は、WP Rocket 公式の「5.6M 以上のウェブサイト」という案内です。

## 2. NixOS 26.11 "Zokor": リリースは12月3日へ延期

NixOS 26.11 は、確認した時点で未リリースです。リリース管理者の Scrumplex 氏は、11月29日 23:04 UTC（日本時間 11月30日 08:04）に、[nixpkgs の issue #567567](https://github.com/NixOS/nixpkgs/issues/567567)で、リリースを数日延ばし、12月3日（木）の予定にする、と告知しました。理由は、ベータ期間がとても短いことです。ブランチの切り出しは11月24日（火）、チャンネルが使えるようになったのは11月27日（金）で、リリースまでの時間が足りない、と書いています。issue の表では、リリースの日付が11月23日、11月30日、12月3日と動いています。確認時点のタグは `26.11-beta`（11月24日）までで、`26.11` のタグも、nixos.org のブログの告知もありません。

変更の中身は、26.05 のリリースの告知で予告されたものです。[26.05 のリリースブログ](https://nixos.org/blog/announcements/2026/nixos-2605/)の記述は、次のとおりです。

- x86_64-darwin: 26.05 が最後に対応するリリースで、26.11 では、パッケージをビルドせず、ソースからのビルドもサポートしない。理由は、Apple によるプラットフォームの廃止と、ビルド環境や開発者の時間の限りです。26.05 は、2026年12月31日までバグ修正とセキュリティ更新を受けます。26.11 では、対象のプラットフォームで評価すると "Nixpkgs 26.11 has dropped support for x86_64-darwin." というエラーになります。
- scripted stage 1: 26.05 で、stage 1（initrd）は systemd ベースが既定になり、従来のスクリプト実装は deprecated（廃止予定）で、26.11 で削除予定とされました。26.11 のリリースノートは "Scripted stage 1 has been removed." と書き、削除の[PR #573038](https://github.com/NixOS/nixpkgs/pull/573038)は10月19日にマージされています。`boot.initrd.systemd.enable` は削除済みのオプションで、設定に残っていると評価でエラーになります。`boot.iscsi-initiator` と `services.multipath` は、stage 1 の実装を持たなくなりました。

影響の例として、disko の[issue #1303](https://github.com/nix-community/disko/issues/1303)は、LUKS の `enrollFido2 = true` を設定すると、26.11 で削除されたオプションを disko が定義するため、評価が失敗する、と報告しています。

26.11 のブランチ（release-26.11）の内容は、次のとおりです。

- 既定のカーネルは 6.18 系で、最新系として 7.3 も選べます（[linux-kernels.nix](https://github.com/NixOS/nixpkgs/blob/release-26.11/pkgs/top-level/linux-kernels.nix)）。
- [リリースノート](https://github.com/NixOS/nixpkgs/blob/release-26.11/nixos/doc/manual/release-notes/rl-2611.section.md)は、GNOME 51 への更新、Python 2 のトップレベルのパッケージ一覧からの削除を書いています。OpenSSH については、ハイブリッドのポスト量子 ML-DSA 44/Ed25519 のホスト鍵を、既定で `/etc/ssh/ssh_host_mldsa44_ed25519_key` に生成する、と書いています。

リリースの日程は動きましたが、変更の中身は半年前の予告どおりです。延期の理由は、ベータ期間の短さでした。予告した変更を急いで出すより、試す期間を取ったと読むのは、私の考察です。

動画の訂正です。

- 動画では、NixOS 26.11 が11月末にリリースされたと報じられている、予告どおりに進んだリリースだと伝えました。リリース管理者は、12月3日（木）への延期を告知しています。収録時点は、ベータ版（`26.11-beta` のタグは11月24日）でした。変更の中身は、26.05 の予告どおりです。
- 動画では、x86_64-darwin の廃止に対応しているプロジェクトの例として、disko を挙げました。disko の issue #1303 は、x86_64-darwin ではなく、削除された起動方式のオプションを定義してしまうという別の件です。

## 3. ReFS の Linux ドライバー linux-refs

nvaert1986 氏が GitHub で公開している[linux-refs](https://github.com/nvaert1986/linux-refs)は、ReFS のボリュームを Linux で読み取るためのツールとドライバーです。確認時点の版は v1.5.1（2026年11月28日）、ライセンスは GPL バージョン2のみです。README は、このドライバーは書き込みをせず、すべてのマウントが読み取り専用だ、と書いています（[README](https://github.com/nvaert1986/linux-refs/blob/main/README.md)）。

構成は3つです。

- ディスクやディスクイメージを直接読む、マウント不要・root 不要のツール群（refs-info、refs-ls、refs-cat、refs-extract、refs-recover、refs-log、refs-usn の7本）
- 一般ユーザーでマウントできる FUSE ドライバー（refs-fuse）
- `mount -t refs` で使うカーネルドライバー。[INSTALL.md](https://github.com/nvaert1986/linux-refs/blob/main/INSTALL.md)によると、Linux 6.18 以降が必要で、ソースからビルドします。

対応する ReFS は、1.1 と 1.2（Windows Server 2012・2012 R2）、3.1 から 3.14（Windows Server 2016 から 2025、Windows 10、Windows 11 の Dev Drive）です。VHD、VHDX、qcow2 のイメージは、ツール群と FUSE ドライバーが直接読みます。BitLocker のボリュームは読めず、先に dislocker などで解除する必要があります。書き込みは、ロードマップの 2.x で、利用者が明示的に選ぶ形で計画されています。

作り方について、README は "linux-refs was written with the assistance of Claude AI (Anthropic)." と書いています。ReFS のオンディスクフォーマットを Microsoft は公開していない、と README は書き、クリーンルームの手順で解析したと説明しています。1つのチームがフォーマットの事実を書き、別のチームがその事実だけからコードを書いた、という説明です。[CLEAN-ROOM.md](https://github.com/nvaert1986/linux-refs/blob/main/docs/CLEAN-ROOM.md)は、作業を2つのトラックに分け、実装側は仕様書などだけを見て書いた、としています。仕様書そのものは非公開です。検証は、[TESTING.md](https://github.com/nvaert1986/linux-refs/blob/main/docs/TESTING.md)に手順があります。README は、テスト用ボリュームの全ファイルを Windows の記録とバイト単位で比べたこと、カーネルドライバーを Linux 6.18・7.0・7.3 の KASAN と UBSAN で試したこと、パーサーをファズテストしたことを書いています。いずれも開発者の説明です。

ReFS は、Windows Server 2012 で登場した Microsoft のファイルシステムで、登場から約14年です。既存の選択肢として、Paragon の[ReFS for Linux](https://www.paragon-software.com/business/refs-linux/)と、オープンソースの[OpenReFS](https://github.com/unsound/openrefs)があります。NTFS の側では、2021年に Linux 5.15 へ ntfs3 が入りました（[Linux 5.15](https://kernelnewbies.org/Linux_5.15)）。

動画の訂正です。

- 動画では、ReFS を AI が読み解いた（動画の題では「解読」）と伝えました。README が書いているのは「Claude AI の支援を受けて書いた」までで、AI がフォーマットを解析したとは書いていません。

## 4. Proton 11.0-3

Valve の[Proton 11.0-3](https://github.com/ValveSoftware/Proton/releases/tag/proton-11.0-3)は、GitHub 上で11月24日（火）06:22 UTC に公開されました。GamingOnLinux によると、Steam のダウンロードに Proton 11 の更新として表示されます（[GamingOnLinux](https://www.gamingonlinux.com/2026/11/proton-11-0-3-is-out-now-bringing-lots-of-fixes-for-windows-games-on-steamos-linux/)）。

- 遊べるタイトルの追加: "Now playable" の下に15本です。Hero Plus、City Car Driving、Blair Witch VR、8Bit Fiesta - The Drinking Game などが入っています。
- Proton 11 のリグレッションの修正: "Fixed Proton 11 regressions" の下に19項目です（1項目に複数のタイトルを含むものもあります）。Deus Ex: Mankind Divided は、AMD の GPU で "should be playable again"（遊べるはず）と書かれています。Lords of The Fallen は "is playable again" です。
- Crysis と Crysis Wars: CPUID faulting に対応する一部の新しい AMD CPU で遊べない問題が直りました。リグレッションの項目とは別の修正です。
- そのほかの修正: Far Cry 5 の AMD の GPU での古いドライバーの警告、OLED の Steam Deck での HDR、Killer7 の日本語テキストの描画、fsync 使用時の VRChat のクラッシュ、RaceRoom Racing のランク戦参加時のクラッシュ。
- 32ビットの OpenXR の早期対応で、x86 では `PROTON_USE_WOW64=1` が必要です。
- 部品の更新: FEX 2610、Wine Mono 11.3.0。

土台は、Wine 11.0 です。Proton 11.0-1 が7月に出て、11.0-1b、11.0-2、11.0-2e を経て、今回の 11.0-3 です。[Wine 11.0 の告知](https://github.com/wine-mirror/wine/blob/wine-11.0/ANNOUNCE.md)は、主な点として NTSYNC への対応と新しい WoW64 アーキテクチャの完成を挙げています。NTSync のカーネルモジュールは、あれば同期処理の性能を高めるために使われ、Linux 6.14 から付属します。

動画の訂正はありません。

## 5. NVDRIVER v0.1: AI エージェントを使って作られた NVIDIA 向けドライバー

QuixiAI の[nvdriver](https://github.com/QuixiAI/nvdriver)は、NVIDIA の GPU 向けの `#![no_std]` Rust 製 Linux カーネルドライバーで、README は clean-room と説明しています。[v0.1.0 のリリース](https://github.com/QuixiAI/nvdriver/releases/tag/v0.1.0)の公開は、11月29日（日）です。

公開リポジトリの最初のコミットは、11月23日 23:48 UTC（日本時間 11月24日 08:48）です。最初のコミットから v0.1.0 の公開（11月29日）まで6日です。ただ、最初のコミットは約260万行を追加する大きな取り込みで、HANDOFF.md は、11月20日までの履歴を別のファイルに保存しています。6日で作ったという意味ではありません。

AI の使い方は、リポジトリの文書から読み取れます。[AGENTS.md](https://github.com/QuixiAI/nvdriver/blob/master/AGENTS.md)は、NVIDIA の 580.178.04 と挙動が一致する clean-room の Rust ドライバーを作る、と書き、手順として、元の関数の逆アセンブル、Unicorn との比較、QEMU のゲストでのテスト、実機での確認を挙げています。[HANDOFF.md](https://github.com/QuixiAI/nvdriver/blob/master/HANDOFF.md)は、約108KB の作業記録で、1つのコーディネーターとバックグラウンドのサブエージェントで進めた、と書いています。

次の内容は、プロジェクト自身の主張です。

- 対応: Maxwell から Rubin までの GPU です。実機で確かめたのは、README によると 8枚の Tesla V100-SXM2-32GB です。ほかの GPU は、"awaiting physical silicon test"（実機のテスト待ち）と書かれています。
- 互換性: 改変していない NVIDIA のユーザー空間（CUDA、PyTorch、llama.cpp など）がそのまま動く、としています。
- 性能: リリース本文によると、HBM2 のクロックを 1107 MHz（V100S の仕様。+26.2%）に上げ、STREAM Triad で1枚あたり 1,041.7 GB/s、8枚の合計で 8.33 TB/s です。

NVLink の数値は、公開後に直されました。リリース本文は NV2 の双方向を 79.40 GB/s と書いていましたが、[コミット ca94124](https://github.com/QuixiAI/nvdriver/commit/ca94124c0ffd89b8a67ae90a6e7c1e80c4532305)のメッセージは 96.98 GB/s です。このコミットは11月29日 20:38 UTC で、v0.1.0 のタグのコミット（02:50 UTC）の約18時間後です。

README は clean-room と書いています。[NOTICE.txt](https://github.com/QuixiAI/nvdriver/blob/master/NOTICE.txt)は、"This reconstruction includes data derived from the supplied NVIDIA580.178.04 package and interface definitions from its matching open-kernel source tag." と書いています。2つの記述を並べるだけにして、評価はしません。

動画の訂正はありません。

## まとめ

速さの側と積み上げる側という組み分けは、私の考察にとどまります。以下は、各節の一次の記述から拾った確認の項目です。

- WP Rocket: 使っている版が 3.24.2 より前でないかを確かめ、3.24.2 以降へ更新する。Patchstack の記述では、更新できない間は2つの機能をオフにする。ZeroPath は、設定がオフでも古い版が安全とは言えないと書いている。更新後も、`wp-content` の下に見覚えのない PHP ファイルがないかを確かめる。
- NixOS: 26.11 は、確認時点で未リリース。上げる前に、x86_64-darwin を使っていないか、`boot.initrd.systemd.enable` が設定に残っていないか、stage 1 で iSCSI や multipath を使っていないかを確かめる。26.05 は2026年12月31日までサポートされる。
- linux-refs: 読み取り専用で、書き込みは未対応。カーネルドライバーは Linux 6.18 以降が必要で、BitLocker のボリュームは先に解除する。
- Proton 11.0-3: Steam のダウンロードに表示される更新。個別のタイトルの修正は、リリースノートで確かめる。
- NVDRIVER: V100 以外はプロジェクト自身が実機未確認と書いている。試すなら、壊れても困らない実験用の環境で。

## 参考リンク

- [Patchstack: WP Rocket CVE-2026-125812](https://patchstack.com/articles/critical-wp-rocket-rce-cve-2026-125812-under-active-attack/)
- [NVD: CVE-2026-125812](https://nvd.nist.gov/vuln/detail/CVE-2026-125812)
- [ZeroPath: CVE-2026-125812](https://zeropath.com/blog/cve-2026-125812-wp-rocket-path-traversal-rce)
- [WP Rocket の changelog](https://wp-rocket.me/changelog/)
- [nixpkgs の issue #567567（NixOS 26.11 のリリース予定）](https://github.com/NixOS/nixpkgs/issues/567567)
- [NixOS 26.05 のリリースブログ](https://nixos.org/blog/announcements/2026/nixos-2605/)
- [NixOS 26.11 のリリースノート（nixpkgs）](https://github.com/NixOS/nixpkgs/blob/release-26.11/nixos/doc/manual/release-notes/rl-2611.section.md)
- [linux-refs の README](https://github.com/nvaert1986/linux-refs/blob/main/README.md)
- [linux-refs の CLEAN-ROOM.md](https://github.com/nvaert1986/linux-refs/blob/main/docs/CLEAN-ROOM.md)
- [Proton 11.0-3 のリリース](https://github.com/ValveSoftware/Proton/releases/tag/proton-11.0-3)
- [Wine 11.0 の告知](https://github.com/wine-mirror/wine/blob/wine-11.0/ANNOUNCE.md)
- [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver)
- [nvdriver v0.1.0 のリリース](https://github.com/QuixiAI/nvdriver/releases/tag/v0.1.0)

（2026/12/01 Linux・OSSトレンド）
