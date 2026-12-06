---
title: "Azure API Management と PingIDM が CISA KEV に、UEFI の EDK II に2008年からの欠陥、alpine:latest は Alpine Linux 3.25 に、Veeam と OpenEMR に悪用の報告、Netfilter の IPv6 の欠陥は Linux 2.6.15 から（2026/12/07 Linux・OSSトレンド）"
date: 2026-12-07T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "CISA KEV", "Azure", "UEFI", "Secure Boot", "Alpine Linux", "Veeam", "Linux カーネル", "netfilter"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

修正が出たことと、自分の環境が直ったことは別の話です。2026年12月7日（月）の動画は、5本とも脆弱性かリリースの話で、どれもその間に残る確認の作業を含んでいました。Azure API Management では、サービス側の修正のあとも、露出したインスタンスでは認証情報の入れ替えが残ります。UEFI の EDK II と Linux カーネルの Netfilter では、長く使われてきたコードに欠陥が見つかり、修正が手元のファームウェアやカーネルに届いたかを確かめる必要があります。Veeam の製品では、8月に修正が出ていた2件に、12月になって悪用の報告が出ました。Alpine Linux 3.25 では、`alpine:latest` が新しい版を指すようになりました。

5本をこうしてまとめたのは書き手で、各社の一次ソースが互いを関連づけているわけではありません。動画の題は「21年と18年、眠っていたバグが目を覚ます IPv6でファイアウォール素通り、Secure Bootも突破 あなたの環境は大丈夫? 2026年12月07日(月)」でした。題の言葉は引用としてだけ使い、本文は一次ソースが書いている範囲にとどめます。

一次ソースでの確認は、日本時間の2026年12月7日に行いました。動画で話した内容と一次ソースが食い違っていた点は、節の末尾に「動画の訂正」としてまとめています。

{{< youtube "duTlP1Y2JtY" >}}

## 1. CISA KEV に Azure API Management と PingIDM の3件

CISA は、米国の日付で12月4日（金）に、実際に悪用された証拠のある脆弱性3件を KEV カタログに加えました。3件とも修正の期限は12月7日（米国の日付）です。[CISA のアラート](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog)によると、この期限を定める BOD 26-04 の対象は連邦文民行政機関（FCEB）だけです。CISA は、すべての組織に、リスクに基づく脆弱性管理を取り入れ、KEV の脆弱性を優先して直すよう勧めています。

- Azure API Management（CVE-2026-139934）: [Microsoft の MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) は、認可の不備（Incorrect authorization）と書いています。対象は Classic の Developer、Basic、Standard、Premium で、v2 と Consumption は対象外です。認証されていない攻撃者が、細工したリクエストを送ることで、シークレットの管理を含む管理操作を行える可能性があります。CVSS 3.1 で 9.8（Microsoft が採点）です。
- 修正と鍵の入れ替え: Microsoft は11月19日（木）にサービス側で修正しました。利用者がインストールする更新はありません。ただし MSRC は、この修正はすでに露出した認証情報を無効にしない、と書いています。MSRC が鍵の入れ替えを求めるのは「露出したインスタンス（exposed instances）」で、APIM に保存した認証情報と、APIM が参照する Azure Key Vault のシークレットが対象です。Azure Service Health の通知のあとにすでに入れ替えたものは、再度の入れ替えは要らないとされています。
- 入れ替えの手順: Microsoft は11月21日（土）に、[認証情報の入れ替えの手順](https://techcommunity.microsoft.com/blog/integrationsonazureblog/rotating-credentials-in-azure-api-management/4575478)を公開しました。両方の認証情報を有効にしておける場合は、発行元で新しいシークレットを作り、APIM を更新し、API を試し、最後に古いシークレットを失効させる順です。APIM の値を更新しても、発行元の古い認証情報は失効しない、とも書かれています。
- ノルウェー国家安全保障局（NSM）: [NSM の公表](https://nsm.no/aktuelt/nsm-deler-tiltak-mot-sarbarhet-i-azure-api-management)は11月20日（金）で、11月23日（月）に更新されています。NSM は、Equinor と Skagerak Energi を影響を受けた組織の例として挙げ、被害は複数の業種に及ぶとしています。
- PingIDM: CVE-2026-80325 は、認証されたユーザーが IDM のサーバー上で任意のスクリプトを実行できるもので、CVE-2026-80326 は、権限の低いユーザーが項目単位のアクセス制御を回避できるものです。CVSS は、80325 が NVD の CVSS 3.1 で 9.9、80326 が NVD の CVSS 3.1 で 8.8 で、2件とも Ping Identity の CVSS 4.0 で 9.3 です。[CVE レコード](https://www.cve.org/CVERecord?id=CVE-2026-80325)によると、80325 の修正版は 8.1.2、8.0.3、7.5.4 です。これらの版を新しくインストールした場合は既定で影響を受けませんが、これらの版へ更新するときは設定の変更が必要です。80326 の修正版は CVE レコードに書かれていません。詳細は Ping Identity のアドバイザリ（ログインが必要な場合があります）で確かめてください。

動画の訂正です。

- 動画では、ノルウェーの当局が11月上旬に、国内のエネルギー企業が狙われたと公表したと話しました（パネルにも「エネルギー企業が標的」と出しました）。NSM の公表は11月20日（更新は11月23日）です。NSM は Equinor と Skagerak Energi を影響を受けた組織の例として挙げ、被害は複数の業種に及ぶとしていて、エネルギー企業が狙われたとは書いていません（[NSM](https://nsm.no/aktuelt/nsm-deler-tiltak-mot-sarbarhet-i-azure-api-management)）。

## 2. UEFI Secure Boot まわりの CVE-2026-97631

TianoCore の EDK II にある PXE Base Code ドライバー（NetworkPkg/UefiPxeBcDxe）の欠陥です。[TianoCore のアドバイザリ](https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m)（GHSA-99cj-7hg9-mp4m）は、IPv4 でも IPv6 でも PXE 起動の最中に、ICMP エラーメッセージを届けられる認証のないネットワーク上の攻撃者が、DXE フェーズのメモリを壊せると書いています。固定長の領域へのコピーの境界の計算に誤りがあり、IPv4 と IPv6 の両方の処理に同じ誤りがあります。CVSS 4.0 で 9.5（TianoCore の GHSA）で、Red Hat は別に CVSS 3.1 で 8.8 と採点しています。

- 経過: [Anthropic の公表](https://anthropic.com/research/server-firmware-vulnerability)によると、問題のコードは2008年4月に EDK II に入り、2026年10月の修正まで、すべての EDK II のリリースに含まれていました。2010年11月にネットワーク用のパッケージ（NetworkPkg）が作られた際、問題のコードは IPv4 側に残り、IPv6 側にも複製されました。2018年12月に2008年の複製元は削除されましたが、パッケージ側の IPv4 と IPv6 のコードは残りました。NetworkPkg には、2023年の半ばから担当のオーナーが置かれていません。
- 発見者: Google は2026年5月に、Gemini を使ったファームウェアの点検の仕組みで見つけ、端から端までの概念実証（PoC）も作ったと書いています（[Google の技術ブログ](https://security.googlecloudcommunity.com/community-blog-42/pxecute-cve-2026-97631-eighteen-years-in-plain-sight-and-the-new-reality-of-firmware-embargoes-8595)）。Anthropic は9月初めに、公開前の社内の研究用モデルで EDK II のネットワークのコードを解析して見つけたと書いています。両社とも、独立に、ほぼ同じ時期に見つけたとしています。アドバイザリの謝辞は Alex Matrosov（Anthropic）と Dan Holmes-Mitra（Google）の2名です。
- Secure Boot との関係: Google は、自社の PoC では Secure Boot が有効なまま、ファームウェアが署名のない OS イメージを警告なく起動した、と書いています。アドバイザリは、コードの実行まで進めるには対象のファームウェアのビルドを知っている攻撃者が必要だとしています。Anthropic は、起動を止めるだけなら、パケットを届けられる位置とタイミングがあれば足りると書いています。
- 修正と公開: 修正は [EDK II の PR #13302](https://github.com/tianocore/edk2/pull/13302) で10月15日（木）に取り込まれ、アドバイザリは10月22日（木）に公開されました。Google は、下流の開発者が非公開の手順ではなく通常の公開 PR（#13200、9月28日（月））を誤って開き、情報公開前の取り決めがその時点で終わったと書いています。
- 修正が届くまで: Anthropic は本文で、修正が利用者の機器に届くまで数か月かかると見ています。同社の図は、過去の UEFI の公開事例からの筆者の見積もりとして、6〜12か月以上としています。
- OVMF: Anthropic は、OVMF（仮想マシン用の EDK II ファームウェア）でネットワーク起動する仮想マシンも、仮想ネットワークに届く相手に対して露出すると書いています。
- ディストリビューション（確認時点は12月7日）: [Debian のトラッカー](https://security-tracker.debian.org/tracker/CVE-2026-97631)では、sid が修正済みで、bookworm と trixie は脆弱とされています。[Ubuntu](https://ubuntu.com/security/CVE-2026-97631) は、全リリースが評価中（Needs evaluation）です。
- 暫定策: Anthropic は、機器の設定に使うネットワークを分離するか、不要な場所ではネットワーク起動を止めるよう挙げています。Google は、PXE を使わない場所では無効にする、ブート順でローカルディスクを PXE より前にする、UEFI の HTTP(S) ブートに移すことを挙げています。攻撃の手順はここには書きません。

動画の訂正はありません。

## 3. Alpine Linux 3.25 と `alpine:latest`

Alpine Linux 3.25.0 は12月3日（木）に公開されました（[Alpine の releases.json](https://alpinelinux.org/releases.json)）。[Docker Hub の API](https://hub.docker.com/v2/repositories/library/alpine/tags/latest) では、`latest` のダイジェストは `3.25`、`3.25.0` と同じで、`latest` が更新されたのは12月4日（金）05:24 UTC（日本時間 14:24）です。`3.24` は別のダイジェストなので、版を固定していれば、取り直しても 3.24 のままです。

[3.25.0 のリリースノート](https://wiki.alpinelinux.org/wiki/Release_Notes_for_Alpine_3.25.0)に書かれた、使う側に関わる変更を挙げます。

- カーネル: linux-lts が 6.18 から 7.3 になり、旧系列は linux-lts6.18 として、3.26.0 まで 6.18 の longterm に追従する予定です。kernel.org の releases.json では、確認時点（12月7日）で 7.3 は stable で、longterm の一覧に 7.3 はありません。
- PostgreSQL: 既定が 19 になり、postgresql17 は main から community に移りました。postgresql16 は削除され、17、18、19 が使えます。
- Python: `_dbm` が python3-ndbm に分かれました。`dbm.ndbm` が要るときは python3-ndbm（または python3-extra）を入れます。
- ミラー: 生成されるイメージの既定のミラーが `https://cdn.alpinelinux.org/v3.25` になりました。従来の `https://dl-cdn.alpinelinux.org/alpine/` も使えます。URL の文字列で判定しているスクリプトがあれば確かめます。
- iptables: loongarch64、riscv64、s390x の linux-lts と linux-stable、および aarch64 と armv7 の linux-virt で、レガシー iptables のサポートが外れました。iptables は既定で nftables のバックエンドを使うので影響しません。iptables-legacy を使っているなら、再起動の前にルールを保存します。
- ランタイムと削除: Rust 1.100、Go 1.27、NodeJS 26（LTS）、.NET 11 が入り、.NET 8 と 9 は EOL のため削除されました。
- Docker: community の docker は 29.10.1 です。ローカルのレジストリの扱いの変更は、節の末尾の訂正で書きます。
- サポート期限: main は2028年11月1日まで、community は2027年5月1日までです。

動画の訂正です。

- 動画では、Docker 29.10 でループバックのレジストリが自動的には許可されなくなり、手元の HTTP のレジストリは push が通らなくなると話しました（パネルは「ループバックを自動では許可しない」）。変わるのは、`insecure-registries`（または `--insecure-registry`）を明示的に設定している場合だけです。未設定ならループバックは従来どおり insecure のままです。設定している場合は、使うローカルのレジストリを、その設定に加える必要があります（[Docker 29.10.0 のリリースノート](https://docs.docker.com/engine/release-notes/29/)）。
- 動画では、サポートは2028年11月1日までと話しました。これは main リポジトリの期限で、community は2027年5月1日までです（[releases.json](https://alpinelinux.org/releases.json)）。

## 4. Veeam Service Provider Console と OpenEMR の悪用

Veeam Service Provider Console（VSPC）の2件については、修正が8月に出ていました。[Veeam の KB4893](https://www.veeam.com/kb4893)（公開は8月4日（火））によると、CVE-2026-58073 は、認証されていない攻撃者が管理対象のエージェントになりすまし、その認証情報を取得できるもので、CVSS 4.0 で 9.5（Veeam の採点）です。CVE-2026-58072 は、管理サーバー上に任意のファイルを書き込め、リモートコード実行につながりうるもので、CVSS 4.0 で 9.0（Veeam の採点）です。影響を受けるのは 9.2.1.33875 とそれ以前の version 9 のビルドで、9.3.0.35057 から修正されています。

[カナダのサイバーセキュリティセンターの AV26-777](https://cyber.gc.ca/en/alerts-advisories/veeam-security-advisory-av26-777) は、12月2日（水）の更新で、オープンソースの報告にもとづき、2件が実際に悪用されているとしています。CCCS 自身の観測ではなく、報告の引用です。確認時点（12月7日）で、CISA の KEV には VSPC の項目は見当たりません。

OpenEMR（オープンソースの電子カルテ）については、VulnCheck が12月4日に[観測の記事](https://www.vulncheck.com/blog/openemr-under-siege)を公開しました。VulnCheck は、本物の脆弱な OpenEMR を動かしたおとり（カナリア）を置いています。

- 規模: 11月9日（月）から11月27日（金）に、12の IP から 1,053件の攻撃を記録し、対象は8件の CVE です（今回新しく割り当てられた6件と、2026年の早い時期に公開済みの2件）。
- 速さ: 11月8日（日）の CVE の割り当てから24時間以内に、5件の悪用を観測しました。最初の攻撃は11月9日です。
- 最多は SQL インジェクションの CVE-2026-124469（8.3.0 未満）で、594件です。観測された操作は、MySQL のバージョンとデータベース名の取得と、認証情報の格納テーブル users_secure の列挙です。VulnCheck は列挙したと書いていて、ハッシュを持ち出したとは書いていません。
- コマンドインジェクションの CVE-2026-32238（8.0.0.2 未満）は、バックアップ機能に関するもので、認証済みの攻撃者が悪用できます。CVSS 3.1 で 9.1（GitHub の採点。NVD に掲載）です。
- 対象の版は CVE ごとに違います。CVE-2026-126443 は 8.5.0 未満、CVE-2026-24849 は 7.0.4 未満です。8.3.0 未満を直せばよい、とはなりません。確認時点の最新のリリースは v8_5_0（10月27日）です。
- 一部の攻撃は、許可された実験を名乗る User-Agent を付けていました。VulnCheck は、許可された演習だと思い込まされた LLM ではないかと見ています（"We believe"）。
- KEV: VulnCheck は11月30日時点で OpenEMR の CVE が KEV に無いと書いています。確認時点の KEV の12月4日版にも OpenEMR の項目は見当たりません。
- VulnCheck の呼びかけは、OpenEMR を動かしているなら更新するか緩和策を取る、です。

動画の訂正です。

- 動画では、攻撃者が users_secure テーブルも盗み、パスワードのハッシュまで持っていったと話しました（パネルにも「users_secure(パスワードのハッシュ)」と出しました）。VulnCheck の記述は、users_secure を「列挙した（enumerating）」というもので、ハッシュを持ち出したとは書いていません（[VulnCheck](https://www.vulncheck.com/blog/openemr-under-siege)）。

## 5. Linux カーネル Netfilter の CVE-2026-139281

IPv6 の断片の再組み立てを行う `net/ipv6/netfilter/nf_conntrack_reasm.c` の欠陥です。[上流の修正コミット](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=48d522b65fb0ce2bd54f8f5838d77b48afcf1f3e)のメッセージによると、`find_prev_fhdr()` が Fragment ヘッダの前の Next Header フィールドの位置を `int` のポインタで返すのに、呼び出し側が `u8` の変数に入れていました。拡張ヘッダが連なると位置が 255 を超え、値が折り返します。その結果、conntrack が、実際にローカルへ配送されるものとは別のトランスポート層の組（ポート番号など）を解析することがある、とされています。例として、UDP の宛先ポート 53 と記録されたまま、実際は別のポートに配送される場合が書かれています。

- 影響: [Red Hat](https://access.redhat.com/security/cve/cve-2026-139281) は、認証のないリモートの攻撃者が、ステートフルなファイアウォールのルールを迂回できると書いています。アクセスを制限した内部のサービスに、意図したパケットフィルタを通らない通信が届くおそれもある、としています。条件は、conntrack を使う IPv6 のフィルタが動いていることです。
- CVSS: 3.1 で 9.1（Linux カーネルの CNA と Red Hat の採点）です。NVD は確認時点で未分析（Received）で、NVD 自身の採点はありません。CWE は CWE-681 です。
- 範囲: [CVE レコード](https://www.cve.org/CVERecord?id=CVE-2026-139281)では、2.6.15 以降が影響を受けます。コードが入ったのは2005年11月（nf_conntrack の追加のコミット）で、最初に含むリリースが2006年1月の Linux 2.6.15 です。つまりおよそ20年前のコードです。
- 修正: 修正は `u8` を `int` に変える1行です。上流では Linux 7.4-rc1 に入り、安定版の修正版は 5.10.275、5.15.226、6.1.193、6.6.163、6.12.119、6.18.65、7.3.6 です。
- 時系列: Red Hat の [Bugzilla 2587230](https://bugzilla.redhat.com/show_bug.cgi?id=2587230) は、UTC で11月30日 15:07 の登録です（日本時間では12月1日（火）0:07）。最初の RHSA-2026:107608（RHEL 8）は12月3日（木）で、最も遅いものは12月6日（日）03:51 UTC（日本時間 12:51）です。
- 緩和策: Red Hat が挙げる緩和策は IPv6 の無効化で、IPv6 が要らないシステムにだけ適用するよう注記されています。
- 悪用: 確認時点で CISA の KEV には載っていません。

動画の訂正です。

- 動画では、12月6日までに RHEL 6 の延長サポートから RHEL 10 まで14本のエラータが出そろっていると話しました（パネルは「12/6まで: RHEL 6から10へエラータ14本」）。エラータが14本あることは確認できましたが、確認時点の Red Hat のデータでは、RHEL 7 と 8 の kernel-rt、RHEL for NVIDIA 26、OpenShift Container Platform 4 と 5 の coreos が「影響あり（Affected）」のままです。「出そろっている」は言い過ぎでした（[Red Hat の CVE ページ](https://access.redhat.com/security/cve/cve-2026-139281)）。

## まとめ

5本を「修正のあとにも確かめる点が残る」でくくったのは書き手の考察です。確認する点を、各節の一次ソースの範囲で挙げます。

- Azure API Management: Classic を使っていて、MSRC の言う露出したインスタンスに当たるなら、APIM に保存した認証情報と、APIM が参照する Key Vault のシークレットを入れ替える。Azure Service Health の通知（Tracking ID: MZK9-GH0）のあとにすでに入れ替えたものは、再度の入れ替えは要らないとされている（[MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934)、[手順](https://techcommunity.microsoft.com/blog/integrationsonazureblog/rotating-credentials-in-azure-api-management/4575478)）。
- PingIDM: 自分の版が CVE レコードの影響範囲にあるか確かめ、修正版への更新には設定の変更が要る点に注意する（[CVE-2026-80325](https://www.cve.org/CVERecord?id=CVE-2026-80325)）。
- ファームウェア: 機器メーカーの告知で、EDK II の修正（[アドバイザリ](https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m)）が入ったファームウェアが出ているかを確かめる。それまでは、Anthropic と Google が挙げるように、PXE を使わない場所では無効にし、機器の設定に使うネットワークを分ける（[Anthropic](https://anthropic.com/research/server-firmware-vulnerability)、[Google](https://security.googlecloudcommunity.com/community-blog-42/pxecute-cve-2026-97631-eighteen-years-in-plain-sight-and-the-new-reality-of-firmware-embargoes-8595)）。
- Alpine: `alpine:latest` を使っているなら、取り直したときに 3.25 になる。`alpine:3.24` のように版を固定しているか、PostgreSQL 16 や dbm.ndbm を使っていないか、`insecure-registries` を設定しているかを確かめる（[リリースノート](https://wiki.alpinelinux.org/wiki/Release_Notes_for_Alpine_3.25.0)）。
- Veeam と OpenEMR: VSPC が 9.3.0.35057 以降かを確かめる。OpenEMR は対象の版が CVE ごとに違い、8件すべてが直っているのは 8.5.0 以降なので、版を確かめて更新するか緩和策を取る（[KB4893](https://www.veeam.com/kb4893)、[VulnCheck](https://www.vulncheck.com/blog/openemr-under-siege)）。
- Netfilter: conntrack を使う IPv6 のフィルタを動かしているなら、ディストリビューションの告知で修正版のカーネルに更新し、再起動して修正版で動いているか確かめる。Red Hat は、IPv6 が要らないシステムに限り無効化を緩和策に挙げている（[Red Hat](https://access.redhat.com/security/cve/cve-2026-139281)）。

## 参考リンク

- [CISA のアラート（KEV に3件を追加）](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog)
- [MSRC: CVE-2026-139934](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934)
- [Microsoft: Azure API Management の認証情報の入れ替え](https://techcommunity.microsoft.com/blog/integrationsonazureblog/rotating-credentials-in-azure-api-management/4575478)
- [NSM の公表](https://nsm.no/aktuelt/nsm-deler-tiltak-mot-sarbarhet-i-azure-api-management)
- [CVE-2026-80325](https://www.cve.org/CVERecord?id=CVE-2026-80325)
- [TianoCore のアドバイザリ GHSA-99cj-7hg9-mp4m](https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m)
- [Anthropic の公表](https://anthropic.com/research/server-firmware-vulnerability)
- [Google の技術ブログ](https://security.googlecloudcommunity.com/community-blog-42/pxecute-cve-2026-97631-eighteen-years-in-plain-sight-and-the-new-reality-of-firmware-embargoes-8595)
- [Alpine Linux 3.25.0 のリリースノート](https://wiki.alpinelinux.org/wiki/Release_Notes_for_Alpine_3.25.0)
- [Docker Engine 29 のリリースノート](https://docs.docker.com/engine/release-notes/29/)
- [Veeam KB4893](https://www.veeam.com/kb4893)
- [VulnCheck: OpenEMR Under Siege](https://www.vulncheck.com/blog/openemr-under-siege)
- [Red Hat: CVE-2026-139281](https://access.redhat.com/security/cve/cve-2026-139281)
- [上流の修正コミット](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=48d522b65fb0ce2bd54f8f5838d77b48afcf1f3e)

（2026/12/07 Linux・OSSトレンド）
