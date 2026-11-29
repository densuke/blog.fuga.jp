---
title: "NFS2ROOT（CVE-2026-99362）は Linux の nfsd のヒープオーバーフロー、systemd 263-rc1 に初の Rust 製部品、Linux Mint 27 Beta が公開、Rust 1.100.1 が回帰を修正、CISA KEV に GeoServer の2件（2026/11/30 Linux・OSSトレンド）"
date: 2026-11-30T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "CISA KEV", "Linux カーネル", "NFS", "systemd", "Rust", "Linux Mint", "Cinnamon", "Wayland", "GeoServer"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

目に入りにくい細部が、サーバーの安全やビルドの結果を左右する。2026年11月30日（月）の動画は、このテーマを掲げた回でした。題は「12年潜んだ穴と見えない1行! NFS2ROOTとGeoServer同日2件 あなたのサーバーは大丈夫? 2026年11月30日(月)」です。

この見方がよく当てはまるのは、1本目の NFS2ROOT と4本目の Rust 1.100.1 です。NFS2ROOT は、返事のバッファの長さを調整する2014年の変更から、約12年、問題が残っていました。Rust 1.100.1 は、メソッドに where 句を加えた変更が、一部のコードのビルドを壊した回帰の修正です。5本目の GeoServer では、1件目の緩和策に挙がるサービス単位の制限が、もう1件では接頭辞を付けたサービス名で迂回されます。systemd と Linux Mint の2本は、このテーマから外れます。細部という共通点でまとめるのは私の考察で、一次ソースがそう書いているわけではありません。

動画の訂正は、各節の末尾に置きました。確認は2026年11月30日（日本時間）です。動画の公開は11月29日 20:43 UTC（日本時間 11月30日 05:43）です。

{{< youtube "3mma0nTIOZ8" >}}

## 1. NFS2ROOT（CVE-2026-99362）: Linux カーネルの NFS サーバー nfsd

OpenSec は、Linux カーネルに入っている NFS サーバー（nfsd）の脆弱性を、[NFS2ROOT と題した記事](https://opensec.in/blog/nfs2root-cve-2026-99362)で解説しています。公開は11月25日（UTC）です。CVE は CVE-2026-99362 で、種類はヒープオーバーフローです。影響を受けるのは、nfsd が動き、NFSv4.1 または 4.2 を、到達できる tcp/2049 で提供しているホストです。NFS サーバーとして動かしていないマシンは、影響を受けません（[Red Hat](https://access.redhat.com/security/cve/CVE-2026-99362)）。クライアントとしてマウントしているだけの場合も同じです。攻撃の具体は、ここでは書きません。

- 起点は2014年のコミット[47ee52986472](https://github.com/torvalds/linux/commit/47ee52986472dba068e8223cbaf1b65d74238781)で、Linux 3.16 に入っています。返事のバッファを、セッションの上限に合わせて縮める変更です。修正コミットの `Fixes:` 行が、このコミットを指しています。
- 修正は、[nfsd のツリーのコミット](https://github.com/torvalds/linux/commit/5d5a72e965c8b6ec870f114b9fe4961b8697732e)に入り、メインラインでは 7.4-rc1（11月1日のタグ）で修正済みです。コミット本文によれば、SEQUENCE の結果が、縮めたあとの上限に収まるかを先に確かめます。収まらなければ、エラーを返し、スロットとその返事のキャッシュには触れません。
- CVE の公開は11月19日（UTC）です。修正入りの stable は、6.18.61 と 7.3.2 が11月6日、6.12.117 が11月10日、5.10.275・5.15.226・6.1.193・6.6.163 が11月23日です。
- 発見について、OpenSec は自社の解析ツールで見つけ、9月22日に報告したと書いています。OpenSec は同じ記事で、ANSSI（フランスの情報システムセキュリティ庁）の Jérémy Jean 氏も独立に見つけ、upstream の修正を書いた、とも書いています。修正パッチの投稿は8月17日付で、OpenSec の報告より前です。

CVSS は、採点者によって値が違います。[NVD のページ](https://nvd.nist.gov/vuln/detail/CVE-2026-99362)には、CNA（kernel.org）の採点として 9.8 が載っていて、NVD 自身の採点は確認時点で未了（Received）です。Red Hat と Amazon は 9.4 です。

root シェルに至るという影響は、OpenSec の報告です。OpenSec は、ほかの手順と連鎖させて root シェルを得たと書き、エクスプロイトは非公開としています。Red Hat と Amazon は、メモリ破壊、システムクラッシュ（DoS）、任意コード実行の可能性までを書いています。

各ディストリビューションの状況は、2026年11月30日に確認した時点のものです。

- [Debian](https://security-tracker.debian.org/tracker/CVE-2026-99362): bookworm のセキュリティ更新で、6.1 系は 6.1.192-3、linux-6.12 は 6.12.117-1~deb12u1 が修正済み。trixie は 6.12.117-1 で修正済み。
- [Amazon Linux](https://explore.alas.aws.amazon.com/CVE-2026-99362.html): Amazon Linux 2 と 2023 のカーネルが、11月27日に Fixed。
- [Ubuntu](https://ubuntu.com/security/CVE-2026-99362): 24.04 と 22.04 は Vulnerable。26.04 は作業中。
- Red Hat: RHEL 8 が11月26日（RHSA-2026:103817）、RHEL 10.0 EUS・10.2 EUS・8.6 AUS が11月27日に修正版を出した。RHEL 6・7・9 は Affected。

一次が挙げる回避策は次のとおりです。OpenSec は、tcp/2049 を信頼するネットワークだけに絞ること、または `/etc/nfs.conf` の `[nfsd]` で `vers4.1 =n` と `vers4.2 =n` にして nfs-server を再起動することを挙げています。後者は pNFS と 4.2 の一部機能が無効になります。Red Hat は、NFS サーバーが不要ならサービスを停止・無効化し、使うなら 2049 番を信頼するネットワークに絞るよう書いています。OpenSec は、まず修正入りのカーネルに上げ、それまでは tcp/2049 を絞る、とまとめています。

動画の訂正です。

- 動画では、安定版での修正と公表は11月19日だと伝えました。正しくは、11月19日は CVE の公開日です。修正入りの stable は、11月6日（6.18.61・7.3.2）、11月10日（6.12.117）、11月23日（5.10.275・5.15.226・6.1.193・6.6.163）に出ています。
- 動画では、見つけたのは ANSSI の研究者とされる、と伝えました。OpenSec も同じバグを独立に発見したと報告しています。ANSSI の Jérémy Jean 氏は、upstream の修正を書いた人です。

## 2. systemd 263-rc1: 初の Rust 製部品

systemd の v263-rc1 は、[タグが11月27日 10:01 UTC（日本時間 19:01）](https://github.com/systemd/systemd/releases/tag/v263-rc1)で、GitHub 上は prerelease です。正式版ではなく、NEWS の見出しも「CHANGES WITH 263 in spe」です。

[NEWS](https://github.com/systemd/systemd/blob/v263-rc1/NEWS)は、"systemd-keyring-setup is the first systemd component written in Rust" と書いています。この部品は、新しいビルドオプション `-Drust=` で Rust 対応を有効にしたときだけビルドされます。起動の初期に、X.509 証明書をカーネルの `.dm-verity`・`.fs-verity`・`.bpf` の3つの鍵束に登録し、そのあとで鍵束に封をします。NEWS は、この部品を当面は実験的なものとして扱う、と書いています。

Rust の使い方については、[CODING_STYLE.md](https://github.com/systemd/systemd/blob/v263-rc1/docs/CODING_STYLE.md)が次のように書いています。

- "Rust is only used for new leaf components"。ほかの部品が依存しないプログラムだけが対象。
- 既存の C のコードは当面 Rust に移植せず、`libsystemd-shared` や `libsystemd` などは C のまま。
- Rust のコードは meson だけでビルドし、cargo は使わない。理由は、この文書には書かれていません。

もう1つ、NEWS は実験的なサービス systemd-ptybrokerd を挙げています。擬似端末を、要求したクライアントとは独立に開いたままにします。コンテナのコンソールから切断し、コンテナを止めずに後で再接続できる、という例が書かれています。端末の一覧と接続には、新しい `ptyctl` を使います。systemd-nspawn・systemd-vmspawn・systemd-pty-forward は、`--console=` で同じモードを受けます。

systemd-networkd と networkctl は、1つの multi-call バイナリにまとめられました。NEWS は、ふつうは利用者に見えないが、パッケージングや MAC ポリシーの調整が必要になるかもしれず、特に SELinux のポリシーの更新が必要になる見込みだ、と書いています。

動画の訂正です。

- 動画では、Cargo を使わない理由を、ビルドの仕組みの統一とパッケージ作りへの配慮だと伝えました。一次（CODING_STYLE.md と [PR #44324](https://github.com/systemd/systemd/pull/44324)）は、Cargo を使わないという規則だけを書いていて、理由は書いていません。
- 動画では、rc2 が12月3日、rc3 が12月10日、安定版が12月17日ごろだと伝えました。この日付は、出典を確認できませんでした。

## 3. Linux Mint 27 "Adrien" Beta

Linux Mint は、27 "Adrien" の Beta を公開しました。告知は Linux Mint のブログの[Linux Mint 27 "Adrien" – BETA Release](https://blog.linuxmint.com/?p=5120)で、日付の表記は11月27日です。[リリースノート](https://www.linuxmint.com/rel_adrien.php)によると、LTS で、サポートは2031年4月までです。[What's New](https://www.linuxmint.com/rel_adrien_whatsnew.php)は、Linux カーネル 7.0 と "Ubuntu Resolute package base" と書いています。Resolute は、Ubuntu 26.04 LTS のコードネームです。デスクトップは Cinnamon 6.8 です。

Wayland について、What's New の Cinnamon 6.8 の節は、"Wayland is now fully supported" と書き、3D アクセラレーション、HiDPI、分数スケーリング、キーボード配列、入力メソッド（IBus と Fcitx5）、タッチパッドとタッチスクリーンのジェスチャーなどを挙げています。同じブログの7月8日付の Monthly News（題は「Monthly News – June 2026」）は、Wayland を実験的とは見なさなくなる、と予告していました。

そのほかの変更は次のとおりです。

- 新しいターミナル Velocitty、システムモニターの Superlight、アーカイブマネージャーの Unfold、EPUB リーダーの Xepub、カレンダーの Clockenstein。
- Ubuntu が外したハイバネーションを戻し、System Administration に Sleep Modes のページを追加。11月6日の記事で触れた Sleep Modes が、What's New に載りました。
- インストーラーは、LMDE で使われている Live Installer が Ubiquity に代わる。

Beta について、告知は、重大なバグがあるかもしれないので、テスト用途にとどめるよう書いています。Mint のリリースノートの Known issues 欄は空です。GitHub の [mint27-beta のトラッカー](https://github.com/linuxmint/mint27-beta/issues/49)には、利用者の報告として、Wayland でのマルチモニター関連のクラッシュ（#29・#80）と、画面共有・録画のプロトコルが未実装だという指摘（#49）があります。

安定版の時期について、Mint は、7月8日付の Monthly News で、次のバージョンは今年のクリスマスの予定、と書いています。これは7月時点の予定で、Beta の告知には安定版の日付がありません。告知は、22.3 からのアップグレードも可能になる、と書いています。手順は、安定版の公開後に案内されます。

動画の訂正です。

- 動画では、Wayland で画面録画の不具合が報告されていると伝え、画面では「既知」の問題として示しました。Mint の Known issues 欄は空で、根拠は GitHub の利用者の報告です。#49 は、画面共有・録画のプロトコルが未実装だという指摘で、「画面録画の不具合」とは書かれていません。

## 4. Rust 1.100.1: 回帰の修正

Rust 1.100.1 の[公式の告知](https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/)は、11月27日付です。GitHub のタグは 19:31 UTC（日本時間では11月28日 04:31）です。1.100.0 は11月12日なので、15日後の点リリースです。

告知によれば、一部の型が Iterator の実装を持つと推論されなくなる回帰を直すもので、1.100.0 で入れた、不安定な const 版の Iterator の変更を取り消しました。安定版のコードからは使えない変更ですが、有効な Iterator の実装を持つ型が、Iterator と見なされなくなっていました。

[報告の issue #166229](https://github.com/rust-lang/rust/issues/166229)によれば、次の経緯です。

- 原因は、Range に const の Iterator を実装する [PR #156216](https://github.com/rust-lang/rust/pull/156216)（2026年9月16日マージ）です。`Iterator::nth` と `DoubleEndedIterator::nth_back` に `Self::Item: [const] Destruct` という where 句が加わりました（不安定な `advance_by`・`advance_back_by` にも同じ句）。
- 壊れるのは、`<Self as Deref>::Target: Iterator` を条件にした Iterator の実装が、`nth` と `nth_back` を上書きしているコードです。`next` は通ります。
- 実際に報告されたのは、Apple ターゲットで objc2 0.4.1 に依存する winit 0.29 と glutin 0.31 を使うプロジェクト（例は eframe 0.27）の macOS ビルドです。報告者は、1.97.0 から 1.99.0 では通ると確認しています。objc2 0.5 以降は、この部分のコードが無くなっています。
- 修正は、取り消しの [PR #166340](https://github.com/rust-lang/rust/pull/166340)（11月24日マージ）です。

開発者の lcnr 氏は、根本的な修正にあたる `ParamEnv` の正規化の変更は、かなり先になりそうで、時期は未定だと述べています。

更新は `rustup update stable` です。[1.100.0 の RELEASES.md](https://github.com/rust-lang/rust/blob/1.100.1/RELEASES.md)は、Cargo の中間成果物のディレクトリ構成が変わり、安定したインターフェースではない、と書いています。最終成果物の場所は、Cargo の JSON メッセージで取得できます。

動画の訂正はありません。

## 5. CISA KEV に GeoServer の2件

CISA は、米国時間11月27日（金）に、KEV カタログへ3件を追加しました（[CISA の告知](https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog)）。KEV の JSON の公開は 18:03 UTC（日本時間11月28日 03:03）です。内訳は GeoServer 2件と Drupal Core 1件（CVE-2026-136716）です。連邦文民行政機関向けの対応期限は、BOD 26-04 に基づき11月30日（月）です。

GeoServer の2件は、GeoServer の [GitHub Advisory](https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47)と[公式ブログ](https://geoserver.org/vulnerability/2026/11/23/cve-update.html)で、11月23日（月）に公開されています。

- CVE-2026-120705: WFS の GetFeatureById の XML インジェクションです。認証なしで、GeoServer のプロセスが読めるテキストファイルの読み取りと、攻撃者が選んだ URL への HTTP リクエスト（SSRF）が可能です。GeoServer の Advisory で CVSS 3.1 の 8.6 です。
- CVE-2026-129243: サービスのセキュリティ規則の迂回です。[GHSA-rv5g-g2r9-58rj](https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj)によると、接頭辞の付いたサービス名では、振り分けは WFS と解決しますが、権限の確認は解決前の名前で照合します。規則に当たらないため、サービス単位の規則だけで制限した操作が、権限の確認なしで実行されます。レイヤーとデータの規則は適用されます。GeoServer の Advisory で CVSS 4.0 の 8.8 です。

2件の CVSS は、版が違うため、同じ物差しでは比べられません。NVD の値は取得できませんでした。

KEV の説明は、この2件が CVE-2026-129244、129245、129242 などと連鎖すると、影響を受ける GeoServer で認証なしのリモートコード実行が可能になる、と書いています。この3件は、今回の KEV の追加には含まれていません。GeoServer のブログは、5件が1つの連鎖の各段として、CNA の指示で別々の番号になったと書いています。実際の悪用について、カナダのサイバーセキュリティセンターは、11月25日付の[注意喚起](https://www.cyber.gc.ca/en/alerts-advisories/geoserver-security-advisory-av26-1207)で、公開情報に基づく悪用の報告があると書いています。

影響を受ける版は、2.27.6 以下、2.28.0 から 2.28.5、3.0.0 から 3.0.1 です。修正版は 3.0.2、2.28.6、2.27.7 で、GeoServer の Advisory は、GeoTools の 33.7、34.6、35.2 も挙げています。回避策は、129243 については、GeoServer の手前のプロキシで、service パラメータに `/` を含むリクエストを遮断することです。120705 については、service security で匿名の WFS を制限するか、不要なら WFS を無効化することです。ただし、前者の制限は、129243 で迂回される対象です。

KEV の GeoServer の登録は、過去にも CVE-2024-36401（2024年7月15日追加）と CVE-2025-58360（2025年12月11日追加）があります。出典は[KEV の JSON](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)です。

動画の訂正はありません。

## まとめ

目に入りにくい細部、という見方は書き手の考察です。確認しておきたいことを挙げます。

- NFS2ROOT: NFS サーバーとして、NFSv4.1 以上を tcp/2049 で公開していないかを確かめる（OpenSec は `lsmod | grep -w nfsd`、`cat /proc/fs/nfsd/versions`、`ss -ltn 'sport = :2049'` を挙げている）。使っているカーネルが、修正入りの stable かを、ディストリビューションのトラッカーで確かめる。更新できない間は、tcp/2049 を信頼するネットワークだけに絞る。
- GeoServer: 3.0.2、2.28.6、2.27.7 以降へ更新する。WFS が外から見える構成かを確かめる。
- systemd 263-rc1: rc は正式版ではない。keyring-setup と ptybrokerd は、NEWS が実験的と書いている。
- Linux Mint 27: Beta はテスト用途にとどめる、と告知が書いている。安定版の時期は7月時点の予定。
- Rust: 1.100.0 を使っている場合は、1.100.1 へ更新する。macOS 向けのビルドで、objc2 0.4.1 を引く winit 0.29・glutin 0.31 が依存に残っていないかを確かめる。

## 参考リンク

- [OpenSec: NFS2ROOT（CVE-2026-99362）](https://opensec.in/blog/nfs2root-cve-2026-99362)
- [NVD: CVE-2026-99362](https://nvd.nist.gov/vuln/detail/CVE-2026-99362)
- [Red Hat: CVE-2026-99362](https://access.redhat.com/security/cve/CVE-2026-99362)
- [systemd v263-rc1 の NEWS](https://github.com/systemd/systemd/blob/v263-rc1/NEWS)
- [Linux Mint 27 "Adrien" – BETA Release（Linux Mint のブログ）](https://blog.linuxmint.com/?p=5120)
- [Linux Mint 27 のリリースノート](https://www.linuxmint.com/rel_adrien.php)
- [What's New in Linux Mint 27](https://www.linuxmint.com/rel_adrien_whatsnew.php)
- [Rust 1.100.1 の告知](https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/)
- [Rust の issue #166229](https://github.com/rust-lang/rust/issues/166229)
- [CISA の告知（KEV に3件を追加）](https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog)
- [GeoServer の公式ブログ](https://geoserver.org/vulnerability/2026/11/23/cve-update.html)

（2026/11/30 Linux・OSSトレンド）
