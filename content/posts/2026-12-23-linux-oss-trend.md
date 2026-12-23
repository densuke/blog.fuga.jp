---
title: "Linux 7.4 で Binder は Rust 版だけに（2026/12/23 Linux・OSSトレンド）"
date: 2026-12-23T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "Linux カーネル", "Rust", "Android", "PHP", "Kbuild", "Git", "SHA-256", "AMD"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

Linux 7.4 で、Android で使われるプロセス間通信ドライバー Binder の C 実装が[削除されました](https://github.com/torvalds/linux/commit/fd2bc059ed466bdd95347a4f7891d150d94e7de2)。このコミットは20ファイルにわたって11,470行を削除しており、7.4 のツリーに残る Binder は Rust 版だけです。7.4 は、米国太平洋時間の2026年12月20日（日）12:38 にタグが打たれ、日本時間では12月21日（月）5:38 にあたります。

2026年12月23日（水）の動画は、「古いコードを片付けて 次の書き方へ BinderはRustだけに Git 3.0は秒読み 年末に何を準備する? 2026年12月23日(水)」という題で、5本の話題を扱いました。通して見たのは、古いコードに残っていた穴と、新しい書き方への移行です。このテーマに沿って言えば、1本目（kTLS の穴）と2本目（PHP の修正）が前者に、4本目（Git の SHA-256 と reftable）と5本目（Binder）が後者にあたります。3本目のカーネルのビルド高速化は、動画の締めくくりのとおり、移行を楽にする道具の位置づけで扱いました。この共通点は書き手の考察で、各節では一次ソースの記述に戻ります。

確認時点は2026年12月23日（日本時間）です。各節の末尾に動画の訂正の有無を書きました。5本とも訂正はありません。

{{< youtube "-w9m8t3IeII" >}}

## 1. Dirty Wrap（CVE-2026-145930）

Linux カーネルの権限昇格の脆弱性で、研究者が Dirty Wrap と名付けました。[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145930) の公開日は2026年12月16日です。修正のコミットメッセージは、非特権のユーザーが、書き込めないファイルのキャッシュされた内容を変えられる、と説明しています。攻撃にはローカルのユーザーとして入れることが前提で、遠隔から直接ではありません。

- 場所と仕組み: TLS の暗号化をカーネルに任せる kTLS です。データはリング状のスロットで管理されます。コミットメッセージによると、コピーの開始位置が使っていないスロットに残り、リングを一周して、ファイルのページキャッシュの側に書き込まれます。名前の由来は、研究者の説明では「カーソルが一周する（wrap）」ことです。書き換わるのはメモリ上のキャッシュで、ディスク上のファイルは変わらない、と[研究者の解説](https://agus.red/DirtyWrap)は書いています。
- 影響する版: [oss-security の告知](https://openwall.com/lists/oss-security/2026/12/16/3)によると、問題は v4.20（2018-12-23）で入りました。RHEL 8.10 は 4.18 のカーネルに、脆弱なコードをバックポートしています。
- 修正版: 安定版は 6.1.195、6.6.165、6.12.122、6.18.68、7.3.9 で、メインラインは v7.4-rc6（2026-12-06）です。安定版への反映は12月14日で、公開の12月16日より前でした。
- 深刻度: CVSS 3.1 で 7.8（High）です。[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145930) の値は NVD 自身の評価ではなく、カーネルの CNA が付けたもの（Secondary）で、[Ubuntu](https://ubuntu.com/security/CVE-2026-145930) も同じ 7.8 と載せています。
- 読み込みの条件: oss-security の告知によると、Ubuntu 22.04、24.04 と、AWS 上の SLES 16.1 は、起動時またはログイン時に tls モジュールを読み込みます。研究者は、非特権ユーザー名前空間の制限は、エクスプロイトが tls を読み込む手口は塞ぐが、システム自身が読み込む環境は塞げない、と書いています。コンテナは、ホストが tls を読み込んでいる場合に、ホストの root やコンテナ間の横移動につながりうる、と告知は書いています。
- 研究者が試した環境: 研究者の表で root を取れたとされる環境には、Ubuntu 24.04.5、Debian 13、RHEL 10.3、Amazon Linux 2023 が含まれます。
- 暫定策: 暫定策は、修正版のカーネルを入れるまで tls モジュールを読み込ませないことです。研究者は、blacklist だけでは足りず、bonding が tls を依存で読み込むと書いています。研究者の案内する設定は bonding の読み込みも止めるため、bonding を使うホストはカーネルを更新するように、とも書いています。設定の中身は、[Red Hat の告知](https://access.redhat.com/security/vulnerabilities/RHSB-2026-024)と[AWS の告知](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3658.html)（どちらも2026年12月18日）を見てください。

動画の訂正はありません。

## 2. PHP 8.6.1 ほか5ブランチのセキュリティリリース

詳細は12月18日の[記事](/posts/2026-12-18-linux-oss-trend/)にまとめています。ここでは、動画で新しく話した点に絞ります。

- リリース: [php.net の告知](https://www.php.net/archive/2026.php)によると、2026年12月17日に 8.2.37、8.3.38、8.4.29、8.5.14、8.6.1 が公開されました。php-src のアドバイザリで Critical なのは5件で、CVSS v4.0 の値は 9.2 か 9.3 です。点を付けたのは PHP 自身です。
- mod_php: 2件は mod_php（apache2handler）の問題で、[GHSA-6mvj-rw88-vq2q](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q) は、PHP-FPM と PHP-CGI は対象外と書いています。
- 悪用の報告: シンガポールのサイバーセキュリティ庁（CSA）の[警告](https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-185/)（2026年12月18日付）は、CVE-2026-151070（mysqlnd、gb18030）が "reportedly being actively exploited" と書いています。php.net の告知と GHSA に、同じ記述はありません。CISA の KEV には、12月22日の版の時点で5件とも載っていません。
- Windows の条件: シェルのエスケープの件（[GHSA-8w5p-3fr7-83xp](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)）は、PHP とシェルの両方が C か UTF-8 のロケールなら実証された発火条件に当たらない、と書いています。Windows では、ANSI コードページが2バイト系（932、936、949、950）の場合も条件に入ります。
- サポート期限: [supported-versions](https://www.php.net/supported-versions.php) によると、8.2 のセキュリティサポートは2026年12月31日までです。

動画の訂正はありません。

## 3. Linux 7.5 の merge window と Kbuild の高速化

Linus の告知は、7.4 のリリースで "the merge window opens tomorrow" と書いています（[Linux v7.4](https://lkml.iu.edu/2612.2/11916.html)、米国東部時間の12月20日）。Kbuild の変更は、Linus が2026年12月21日 08:45（米国太平洋時間。日本時間 12月22日 1:45）に、[Kbuild のマージ](https://github.com/torvalds/linux/commit/a3e4404bbb721136a8b0ba045562e1288db9ecf3)として取り込みました。

- 取り込まれたもの: Lorenzo Stoakes 氏による高速化の7本のシリーズのうち、4本です。モジュールごとの記述ファイルを C ではなく直接アセンブリで作ること、modpost が一度調べた判定をキャッシュすること、モジュールの最終処理をまとめて行うことが含まれます。Kbuild のメンテナーのプル要求は、x86-64 の allmodconfig で、変更がないときの再ビルドが10秒超から2秒未満になる、と書いています。
- 作者の試験値: 作者の[v8 のカバーレター](https://lkml.iu.edu/2612.1/17787.html)（2026年12月14日）は、2ソケットの EPYC 9754（256コア）で、allmodconfig を gcc でビルドしたとき、188.0秒が121.1秒になり、36%短縮と書いています。複数回の最良値です。この構成は、7.5 に入っていない変更（シリーズのうち取り込まれなかった3本、objtool の変更、別の2つのシリーズ）も含みます。7.5 の成果として読む値ではありません。8コアの M2 MacBook Pro で標準設定（defconfig）を gcc でビルドした場合の短縮は9%です。
- LLM の使用: カバーレターは、ボトルネックの特定と改善の方法を探すのに LLM を使い、"It generated a lot of code" と書いています。作者は、その多くを監査して書き直し、コミットメッセージとコメントも手で直した、と書いています。

動画の訂正はありません。

## 4. Git 2.98 と Git 3.0

Git 2.98 は、2026年12月21日に公開されました。直前の 2.56.1 から、2.57〜2.97 は飛ばされています。[GitHub Blog](https://github.blog/open-source/git/highlights-from-git-2-98/) は、2.56.1 から 2.98.0 への飛びを、Git 3.0 が近づいているという合図にするものだ、と書いています。[リリースノート](https://github.com/git/git/blob/v2.98.0/Documentation/RelNotes/2.98.0.adoc)は、これを 3.0 に向けた "antepenultimate"（最後から3番目）のリリースと位置づけています。

- 日程: GitHub Blog によると、次の 2.99.0 も通常のリリースで、その次が、3.0.0 と 2.99.1 の2種類のバグ修正リリースです。[GitLab の解説](https://about.gitlab.com/blog/whats-new-in-git-2-98-0/)は、2027年春に 2.99.1 と 3.0 を同時に出す計画と書いています。一方、Git の公式文書 [BreakingChanges](https://git-scm.com/docs/BreakingChanges) は、3.0 の公開日はまだ決まっていないと書き、GitHub Blog も時期は固まりつつあるが決まってはいない、と書きます。
- 2.98 の既定値: 通常のビルドは SHA-1 のまま、参照の形式も files のままです。SHA-256 と reftable が既定になるのは、`WITH_BREAKING_CHANGES` を付けてビルドしたときだけです（[hash.h](https://github.com/git/git/blob/v2.98.0/hash.h)）。
- 3.0 の予定: BreakingChanges は、新規リポジトリの既定を SHA-1 から SHA-256 へ、files から reftable へ変えると書いています。ほかに、既定のブランチ名を main にすること、ビルドに Rust を必須にすることが挙がります。Rust の必須化は、下流のディストリビューションへの影響が大きければ、後の版に延ばす可能性があるとも書かれています。ここに挙げたのは主なものです。SHA-1 の形式を廃止する計画は現時点では無い、とも BreakingChanges は書いています。
- 試す方法: GitHub は2026年12月3日に、SHA-256 のリポジトリを[パブリックプレビュー](https://github.blog/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/)にしました。reftable の指定は `--ref-storage-format=reftable` が正式な名前で、2.98 のマニュアルは `--ref-format` を、deprecated（廃止予定）の別名としています。
- 2.98 のほかの変更: 実験的な `git history squash` が加わりました。マージの衝突で止まったときの `git status` は、`git merge --continue` を案内します。受け取ったデータの接続性の確認には auto というモードが入り、GitHub は自社の環境で、確認の95パーセンタイルが 147ms から 58ms になったと書いています。

動画の訂正はありません。

## 5. Linux 7.4 の安定版と Rust Binder

Linus が告知した [Linux v7.4](https://lwn.net/Articles/1115195/) は、米国太平洋時間の2026年12月20日（日）に公開され、日本時間では12月21日（月）です。冒頭のとおり、Binder の C 実装が削除されました。

- 削除のコミット: [コミット](https://github.com/torvalds/linux/commit/fd2bc059ed466bdd95347a4f7891d150d94e7de2)の著者は Carlos Llamas 氏で、20ファイル、11,470行を削除し、9行を足しています。本文は、C のドライバーが "incredibly painful to maintain" だった、と書いています。Alice Ryhl 氏が過去数年かけて Rust 版を進め、機能が同等で、性能も同等かそれ以上のことが多く、Android の端末でしばらく動いてきたので、もう実験とは呼べない、とも書いています。
- 構成: 7.4 の [Kconfig](https://github.com/torvalds/linux/blob/v7.4/drivers/android/Kconfig) に残る Binder のシンボルは `ANDROID_BINDER_IPC_RUST` だけで、`depends on RUST`、`default n` です。[6.18 の Kconfig](https://github.com/torvalds/linux/blob/v6.18/drivers/android/Kconfig) には C 版と Rust 版が並んでいました。Binder を有効にしない構成には影響しません。
- AMD の HDMI 2.1: [KernelNewbies の 7.4](https://kernelnewbies.org/Linux_7.4) によると、AMDGPU で HDMI 2.1 の FRL が既定で有効になり、対応するハードウェアで 4K 120Hz などが使えます。VRR、FreeSync over HDMI 2.1、ALLM への対応も加わりました。FRL の初期対応は[7.2](https://kernelnewbies.org/Linux_7.2)で入り、7.2 と 7.3 は、`amdgpu_dc_feature_mask` の既定では無効でした。7.4 は既定で有効になり、`dcfeaturemask` で上書きできます。
- Steam Frame: Valve の VR ヘッドセットの [Device Tree が初期版として入りました](https://github.com/torvalds/linux/commit/f905cb6e600a299cdefc8763878f9739c78b77b3)。コミットは、ストレージ、USB gadget、Wi-Fi と Bluetooth などの記述を挙げています。
- EXT4: buffered_iomap は、マウントオプションを指定したときだけ使われ、既定では無効です（[KernelNewbies の 7.4](https://kernelnewbies.org/Linux_7.4)）。

動画の訂正はありません。

## まとめ

最後に、5本の一次ソースに沿って、手元で確かめておきたい点を挙げます。

- カーネル: 使っているカーネルが、修正版（6.1.195、6.6.165、6.12.122、6.18.68、7.3.9 以降）かを、配布元の告知で確かめます。暫定策は、配布元の案内に従います（[oss-security](https://openwall.com/lists/oss-security/2026/12/16/3)、[Red Hat](https://access.redhat.com/security/vulnerabilities/RHSB-2026-024)）。
- PHP: 動かしている版が 8.2.37、8.3.38、8.4.29、8.5.14、8.6.1 以降かと、mod_php を使っているかを確かめます（[php.net](https://www.php.net/archive/2026.php)）。
- Git: 2.98 の通常ビルドは SHA-1 のままです。SHA-256 と reftable は、試験用のリポジトリで試せます（[GitHub Blog](https://github.blog/open-source/git/highlights-from-git-2-98/)）。
- Linux 7.4 の Binder: 自分でビルドするなら、`drivers/android/Kconfig` の Binder のシンボルを見ます。7.4 では Rust 版だけで、`depends on RUST` です（[Kconfig](https://github.com/torvalds/linux/blob/v7.4/drivers/android/Kconfig)）。

## 参考リンク

- [oss-security: Dirty Wrap の告知](https://openwall.com/lists/oss-security/2026/12/16/3)
- [php.net: 2026年12月17日のリリース告知](https://www.php.net/archive/2026.php)
- [Linux v7.4 の告知（Linus Torvalds）](https://lkml.iu.edu/2612.2/11916.html)
- [Highlights from Git 2.98（GitHub Blog）](https://github.blog/open-source/git/highlights-from-git-2-98/)
- [Binder の C 実装を削除したコミット](https://github.com/torvalds/linux/commit/fd2bc059ed466bdd95347a4f7891d150d94e7de2)

（2026/12/23 Linux・OSSトレンド）
