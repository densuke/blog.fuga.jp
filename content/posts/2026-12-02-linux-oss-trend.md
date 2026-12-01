---
title: "USB2Shell（CVE-2026-98232）の修正版は7.3まで公開済み、Linux 5.10 と 5.15 が最後のリリースに、Advent of CVE 2026 が12月1日に開始、Hetzner が Inference API の提供を開始、Rejetto HFS の CVE-2026-61500 が KEV に追加（2026/12/02 Linux・OSSトレンド）"
date: 2026-12-02T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "CISA KEV", "Linux カーネル", "USB", "LTS", "Android", "Ubuntu", "Hetzner", "LLM", "HFS"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

2026年12月2日（水）の回で取り上げたのは、USB の機器から突けるカーネルの脆弱性、upstream の保守を終えた 5.10 と 5.15、悪用されて KEV に載った HFS など5本です。動画の題は「USBを挿すだけでroot奪取! USB2Shell、5.10と5.15の終焉、HFS乗っ取り 後回しにした更新はどこで高くつく? 2026年12月02日(水)」で、更新を後回しにしたとき、どこで一番高くつくかを見極めることをテーマにしていました。

5本のうち、すぐ手を打つ側に入るのは1本目と5本目です。1本目は短時間の物理アクセスで成立し、5本目は悪用の報告を受けて CISA が KEV に追加しました。2本目は、計画を立てて移る側です。upstream の保守は終わりましたが、配布元の保守が残る場合があります。3本目の Advent of CVE と4本目の Hetzner の Inference API は、この軸では扱いません。急ぐか計画するかで分けるのは私の見立てで、一次ソースの主張ではありません。

確認は2026年12月2日（日本時間）に行いました。動画の公開は12月1日 20:42 UTC、日本時間では12月2日 05:42 です。動画と食い違った点は、各節の最後に「動画の訂正」として書いています。

{{< youtube "l2PsMxgMIIw" >}}

## 1. USB2Shell（CVE-2026-98232）: Linux カーネルの SCSI コアの脆弱性

イタリアの企業 Drivesec は、2026年11月30日に、Linux カーネルの脆弱性「USB2Shell」の技術解説と実証デモ動画を公表しました（[Drivesec の公式ページ](https://usb2shell.com/)）。CVE は CVE-2026-98232 で、Linux の CNA が10月6日に公開しています（[CVE レコード](https://www.cve.org/CVERecord?id=CVE-2026-98232)）。修正の mainline への取り込み（9月9日）も CVE の公開も、この公表より前です。攻撃の具体は、ここでは書きません。

- 概要: 箇所は SCSI コアの `scsi_cdl_enable()` です。USB のストレージ機器が返す長さの値を検証せず、64バイトのスタックのバッファの外に触れます。Drivesec は「スタックの境界外アクセス」と書いています。
- 影響する版: Command Duration Limits の対応が入った 6.5 以降で、修正のない版です。USB の mass storage（usb-storage または uas）が組み込みか自動で読み込まれる状態で、USB ポートに機器を挿せる人がいる環境が対象です。
- 条件: Drivesec は、ログインも、マウントも、クリックも不要で、自動スキャンの最中に起きると書いています。短時間の物理アクセスが必要です。実証は Debian のカーネルで行ったと報告しています。
- 修正版: 6.6.158、6.12.112、6.18.54、7.2.8、7.3 です（[mainline の修正コミット](https://git.kernel.org/stable/c/3d676e458fe0c566f5a62753dc696b6a862fc412)）。公開日は、6.18.54 と 7.2.8 が9月25日、6.6.158 と 6.12.112 が10月3日、7.3 が10月19日です。
- 採点: Red Hat の採点で CVSS v3.1 は 8.4（深刻度 Important）です。確認時点で NVD は未採点（Received）で、CISA の KEV には載っていません（[Red Hat](https://access.redhat.com/security/cve/CVE-2026-98232)）。

配布元の修正について、Drivesec は、配布元や機器ベンダーは版番号を変えずに修正を取り込むことが多いと書き、配布元の告知を見るよう案内しています。実例として、RHEL 9 は 5.14 系のカーネルで、RHSA-2026:100662（11月20日）で修正が出ています。版の番号だけでは、修正済みかどうかを判断できません。

対処について、Drivesec は、mass storage が要らない環境では usb-storage と uas をビルドしない、または自動で読み込ませないこと、USB の許可リスト（USBGuard、`authorized_default=0`）で未許可の機器のスキャンを止めることを挙げています。Android については、Drivesec が確かめたビルド（Android GKI と Samsung Galaxy A16 の出荷カーネル）では、コンパイラの境界チェックで書き込みは止まり、情報の漏えいだけが残る、と書いています。

動画の訂正です。

- 動画では、修正が「次の7.3」に入ると伝えました。7.3 は10月19日に公開済みです。修正の入った版の並び（6.6.158、6.12.112、6.18.54、7.2.8、7.3）は動画のとおりです。
- 動画では「6.6以降のAndroidでは書き込みは止まるが情報漏えいは残る」と、6.6 以降の Android 全般の話として伝えました。Drivesec が書いているのは、自分たちが確かめたビルド（Android GKI と Samsung Galaxy A16）についてです。

## 2. Linux 5.10 と 5.15 が最後のリリースに

5.10.276 と 5.15.227 は、12月1日（UTC）に公開されました。Greg Kroah-Hartman 氏の告知は、5.10 について "this is the LAST 5.10.y kernel release" と書き、5.15 についても同じく最後のリリースで、このブランチは end-of-life だと書いています（[5.10.276 の告知](https://marc.info/?l=linux-kernel&m=179611188399743&w=2)、[5.15.227 の告知](https://marc.info/?l=linux-kernel&m=179611195899875&w=2)）。kernel.org は同日に、両方へ "(EOL)" の印を付けました。これまで "Projected EOL" は "Dec, 2026" の表記で、現在の [releases の表](https://www.kernel.org/releases.html)の Longterm は 6.18、6.12、6.6、6.1 の4行です。

公開は、5.10 が2020年12月13日、5.15 が2021年10月31日で、保守は5年11か月と5年1か月でした。5.10.276 は約260件、5.15.227 は約310件の変更を取り込んでいます。5.10.276 の変更には、USB シリアルの機器を抜いたときの use-after-free の修正、TCP の NULL ポインタ参照の修正、Bluetooth の修正が含まれます（[ChangeLog-5.10.276](https://www.kernel.org/pub/linux/kernel/v5.x/ChangeLog-5.10.276)）。

Greg 氏は、EOL のコミットに数字を書き残しています。5.10.276 に未修正の CVE が2366件、5.15.227 に2264件で、"that number will only just increase now over time." と続きます。メッセージは "people should now move on to a "modern" release" と呼びかけています（[EOL のコミット](https://github.com/kernelorg-mirror/docs_kernel_website/commit/88ab2aae5c0a747cc7cc5277466a24a99368e3d1)）。

ここで終わったのは、kernel.org（upstream）の保守です。kernel.org は、配布元が独自に保守するカーネルは、カーネル開発者の保守とは別だと書いています。配布元側の保守は、次のとおり続きます。

- Ubuntu 22.04 LTS: GA のカーネルは 5.15 です。標準の保守は2027年5月まで、ESM（Ubuntu Pro 経由）は2032年5月までです。HWE のカーネルは 6.8 です（[Ubuntu のリリースサイクル](https://ubuntu.com/about/release-cycle)）。デスクトップは既定で HWE を追い、サーバーは既定が GA のカーネルです。
- Android: Google が別に保守します。android12 と android13 の 5.10 は2027年7月1日、android13 と android14 の 5.15 は2028年7月1日までです（[Android common kernels](https://source.android.com/docs/core/architecture/kernel/android-common)）。
- CIP（Civil Infrastructure Platform）: 鉄道・電力網・工場制御などの基盤向けで、linux-5.10.y を2031年まで保守すると案内しています（[CIP のブログ](https://cip-project.org/blog/2026/08/06/a-decade-of-stability-10-years-of-the-cip-kernel-wg)）。

移行先の候補の予定も確認しました。2026年2月25日の Greg 氏のコミットで、予定の EOL は、6.6 が2026年12月から2027年12月へ、6.12 が2026年12月から2028年12月へ、6.18 が2027年12月から2028年12月へ延びました。5.10 と 5.15 は延長の対象になりませんでした（[延長のコミット](https://github.com/kernelorg-mirror/docs_kernel_website/commit/d04587da86)）。

動画の訂正です。

- 動画では、Greg 氏が「Android 以外の利用者はすぐに移行するよう呼びかけている」と伝えました。告知と EOL のコミットに、Android の例外はありません。Greg 氏は利用者全体に、新しいカーネルへの移行を求めています。Android が別の保守を受けるのは Google の運用で、Greg 氏の発言ではありません。

## 3. Advent of CVE 2026: 24日間のセキュリティパズル

[adventofcve.com](https://adventofcve.com/) は、12月1日から24日まで毎日1問が開く、セキュリティのパズルカレンダーです。作者は Eduardo Mínguez 氏で、GitHub のプロフィールでは SUSE の Tech Advisor, AI と書いています。リポジトリの説明は、公開済みの修正がある実際の CVE を題材にした、openSUSE と SUSE のコミュニティ向けの Advent of Code 風のカレンダーで、"100% static"、"zero backend" だと書いています（[リポジトリ](https://github.com/e-minguez/advent-of-cve)）。README の末尾は、openSUSE Hack Week 2026 のために作ったと書いています。作者の計画（PLAN.md）では、Hack Week 26 は11月30日から12月4日です。パズルの答えと解き方は、ここでは書きません。

- 分野: 4つで、Linux & openSUSE、Cloud-Native、AI Stack、Signal vs. Noise（スキャナの警告の見極め）です。
- 出題の形式: README の表は、signal-or-noise、spot-the-line、pick-the-fix、forensics を挙げています。
- 採点: 各扉に Part 1 と Part 2 があり、各100点です。誤答は1種類ごとに25点、ヒントの表示は15点の減点です。
- 仕組み: ログインもバックエンドも不要で、進捗はブラウザの localStorage に残ります。答えは salted SHA-256 の検証値になり、Part 2 は Part 1 の答えから導いた鍵で AES-256-GCM で暗号化されます。README は、総当たりを防げないので採点は自己申告（honor system）の設計だと書いています。
- 公開の時刻: README は "shortly after midnight UTC" と書き、デプロイの設定は毎日 00:07 UTC（日本時間 09:07）です。実際の公開時刻は GitHub Actions の実行に依存します。
- AI の利用: README は、Claude Opus 5.5 が一次ソースから扉を書き、Day 02 から 24 は Gemini 4 Neon がまとめてレビューした、AI が書いた内容に誤りがありうるので、見つけたら issue を立ててほしい、と書いています。

常時公開で採点のないウォームアップ（Day 00）もあります。

動画の訂正です。

- 動画では、ウォームアップの題が Shellshock だと伝えました。Day 00 の題は "Warm-Up: The Exposed Model Proxy"（AI Stack の分野）です。Shellshock は、12月1日に開いた Day 01 "Echoes of Shellshock"（Linux の分野）の題です。

## 4. Hetzner が Inference API の提供を開始

Hetzner は、2026年12月1日のプレスリリースで、独自の Inference API を発表しました。"The Hetzner Inference API is available now." と書き、トークンは Hetzner Console から作れるとしています（[プレスリリース](https://www.hetzner.com/pressroom/taking-control-of-ai-hetzner-introduces-its-own-inference-api/)）。「正式」や GA の語は使っていません。課金は使った分だけで、基本料金も最低利用額もないと書いています。

- 提供モデル: GLM 5.3（複雑なコーディングとエージェント向け）、GLM 5.3 Flash（素早い応答向け）、Kolibri 1（Aleph Alpha 開発、ドイツ語と英語向け）、BGE M3（埋め込み、BAAI）の4つです（[製品ページ](https://www.hetzner.com/ai/inference-api/)）。
- 料金（100万トークンあたり、税抜、製品ページの "As of 11-2026"）: GLM 5.3 Flash は入力 0.10 ユーロ、キャッシュされた入力 0.025 ユーロ、出力 0.40 ユーロです。GLM 5.3 は 0.63 ユーロ、0.158 ユーロ、2.52 ユーロです。キャッシュは当たるとは限らない、と docs は書いています。
- 利用額の上限: 既定は10ユーロ（税抜）で、トークンごと、暦月ごとに適用され、1ユーロから20,000ユーロまで設定できます。上限に達すると HTTP 429 で拒否されます。進行中のリクエストは完了するため、上限を少し超えることがあります（[docs の上限](https://docs.hetzner.com/ai/inference-api/api-usage/limits)）。
- 互換性: `/v1/chat/completions`、`/v1/responses`、`/v1/embeddings` と、Anthropic の `/v1/messages` に対応します。`/v1/completions` と `/v1/batches` は使えません。ベース URL は `https://inference.hetzner.com/v1` です。
- データの扱い: 製品ページは、プロンプトと応答は保存せず、モデルの学習にも使わないと書いています。プロンプトキャッシュのために、プロンプトの一部を RAM に短時間保持し、自動で破棄します。docs は、リクエストと応答はディスクにもログにも永続的には保存されない、と書いています（[docs の概要](https://docs.hetzner.com/ai/inference-api/overview)）。
- 運用の場所: Hetzner 自社のヨーロッパのデータセンターで、プレスリリースは GDPR に準拠した処理だと書いています。製品ページには "100% renewable grid electricity" の表示もあります。

この API は、夏から続いた実験の後継です。実験の窓口（Hetzner Experiments）は、2026年12月8日に終了する予定です（[実験の docs](https://docs.hetzner.com/general/company-and-policy/experiments/inference/)）。

動画の訂正です。

- 動画では、データが米国の CLOUD Act の適用外だと Hetzner が説明している、と伝えました。製品ページ、プレスリリース、docs に CLOUD Act の記述は見当たりませんでした（確認時点）。公式が書いているのは、ヨーロッパのデータセンターでの運用、GDPR への準拠、データを保存しない方針です。

## 5. Rejetto HFS の CVE-2026-61500 が KEV に追加

Rejetto HFS（HTTP File Server）の 3.0.0 から 3.2.0 には、CVE-2026-61500 があります。修正版は 3.2.1 で、2026年7月13日（UTC）にリリースされました（[3.2.1 のリリース](https://github.com/rejetto/hfs/releases/tag/v3.2.1)）。GHSA は GHSA-xxrm-3f86-v97j です。[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) の説明は、セッションの Cookie の署名鍵が暗号用ではない乱数生成器（Math.random()）に由来することを原因とし、未認証の攻撃者が管理者のセッションを偽造して、管理アクセスとコード実行に至りうる、と書いています。攻撃の手順は、ここでは書きません。

- 採点: CVSS v4.0 は 9.3、v3.1 は 9.8 で、いずれも CVE の採番元である VulnCheck の採点です。NVD 自身の採点ではありません。
- KEV: CISA は2026年11月30日に KEV へ追加しました。対応期限は12月3日、ランサムウェア攻撃での悪用は Unknown です。要求する対応は BOD 26-04 に沿ったもので、ベンダーの指示に従って緩和し、できなければ製品の使用を停止する、というものです。同じ日に TYPO3 の CVE-2026-125160 も追加されています（期限は12月14日）。
- 悪用の報告: GreyNoise は11月23日に、Check Point の Security Management Servers を標的にした侵入キャンペーンを報告しました。少なくとも22の組織に影響したと書いています。その中で、更新されていない HFS のサーバーへの侵入を10月2日（UTC）に確認し、攻撃者が侵入したサーバーを中継点として、下流の被害側とのやり取りに使ったと書いています（[GreyNoise](https://www.greynoise.io/blog/check-point-security-management-servers-intrusion-campaign)）。
- 期間: 修正版の公開（7月13日）から、この侵入の確認（10月2日）まで、約2か月半です。KEV への追加（11月30日）までは約4か月半です。

修正の 3.2.1 には、ほかの脆弱性（CVE-2026-61501 から 61505）の修正も含まれます。リリースノートは、以前のすべての版に複数の脆弱性があったと書いています。対処は 3.2.1 以降へ更新することです。KEV の記載では、連邦機関には、期限内の対応に加えて、侵害されていないかを確かめるフォレンジックの初動調査も求められています（BOD 26-04）。

動画の訂正はありません。

## まとめ

1本目と5本目を急ぐ側、2本目を計画して移る側に置いたのは、冒頭に書いたとおり私の見立てです。確認の項目は、各節の一次ソースの記述の範囲で拾いました。

- カーネルの版: `uname -r` で版を確かめる。USB2Shell は 6.5 以降が対象で、修正版は 6.6.158、6.12.112、6.18.54、7.2.8、7.3。配布元のカーネルは、版の番号だけでは判断せず、配布元の CVE-2026-98232 の告知を見る。
- USB: Drivesec の挙げる範囲では、mass storage が要らない環境で usb-storage と uas を使わない、USB の許可リストで未許可の機器を止める。物理アクセスが前提の脆弱性である。
- 5.10 と 5.15: 使っているなら、移行先と時期を決める。配布元の保守（Ubuntu 22.04 は2027年5月と2032年5月、Android は2027年7月と2028年7月、CIP は2031年）がいつまで続くかを確かめる。移行先の候補の予定の EOL は、6.6 が2027年12月、6.12 と 6.18 が2028年12月。
- Advent of CVE: 参加は任意。README は、AI が書いた内容に誤りがありうると書いている。
- Hetzner: 試すなら、利用額の上限（既定10ユーロ、試験用には1ユーロの案内）の範囲で。保存の方針は、永続的には保存しない（キャッシュのために RAM に短時間保持）。
- HFS: 使っている版が 3.0.0 から 3.2.0 でないかを確かめ、3.2.1 以降へ更新する。更新後も、すでに侵害されていないかを確かめる（CISA は連邦機関にフォレンジックの初動調査を求めている）。インターネットへの公開の見直しは、一次ではなく私が足した確認項目。

## 参考リンク

- [Drivesec: USB2Shell](https://usb2shell.com/)
- [CVE レコード: CVE-2026-98232](https://www.cve.org/CVERecord?id=CVE-2026-98232)
- [Red Hat: CVE-2026-98232](https://access.redhat.com/security/cve/CVE-2026-98232)
- [kernel.org の releases](https://www.kernel.org/releases.html)
- [EOL のコミット（5.10 と 5.15）](https://github.com/kernelorg-mirror/docs_kernel_website/commit/88ab2aae5c0a747cc7cc5277466a24a99368e3d1)
- [Ubuntu のリリースサイクル](https://ubuntu.com/about/release-cycle)
- [Android common kernels](https://source.android.com/docs/core/architecture/kernel/android-common)
- [Advent of CVE 2026](https://adventofcve.com/)
- [Advent of CVE のリポジトリ](https://github.com/e-minguez/advent-of-cve)
- [Hetzner Inference API の製品ページ](https://www.hetzner.com/ai/inference-api/)
- [Hetzner のプレスリリース](https://www.hetzner.com/pressroom/taking-control-of-ai-hetzner-introduces-its-own-inference-api/)
- [NVD: CVE-2026-61500](https://nvd.nist.gov/vuln/detail/CVE-2026-61500)
- [HFS 3.2.1 のリリース](https://github.com/rejetto/hfs/releases/tag/v3.2.1)
- [GreyNoise: Check Point Security Management Servers の侵入キャンペーン](https://www.greynoise.io/blog/check-point-security-management-servers-intrusion-campaign)
- [CISA BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk)

（2026/12/02 Linux・OSSトレンド）
