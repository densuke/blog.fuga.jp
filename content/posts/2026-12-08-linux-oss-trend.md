---
title: "Exchange OWA の新しい脆弱性は緩和策のみで恒久的な修正は確認時点で未公開、Linux 7.4-rc6 に Micron と UMIS の NVMe クィーク、Weston 17.0 Alpha は DRM の非 atomic 経路を削除、VKD3D-Proton 3.2 は Descriptor heap が既定に、TeamCity の CVE-2026-136858 に修正版（2026/12/08 Linux・OSSトレンド）"
date: 2026-12-08T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "CISA KEV", "Exchange", "Linux カーネル", "NVMe", "Wayland", "Weston", "VKD3D", "Proton", "TeamCity", "CI/CD"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

2026年12月8日（火）の動画の題は「ゼロデイが悪用中! パッチ無しのExchange TeamCityは連番IDで突破 その直し、継ぎ当て? 2026年12月08日(火)」でした。テーマは、その場しのぎの直しと根本からの作り直しをどう見分けるか、です。題にある言葉は、題の引用としてだけ扱います。

このテーマに沿って並べると、5本は大きく二つに分かれます。手を入れて使い続ける側にあるのは、恒久的な修正が出るまで5月と同じ緩和策を再び有効にした Exchange と、特定の SSD 向けの例外処理（クィーク）を足した Linux カーネルです。古い部分を捨てて作り直す側にあるのは、古い経路を削除した Weston と、シェーダー変換の制御フローの部分を書き直した VKD3D-Proton です。TeamCity は、修正版がすでに公開されています。この分け方は書き手の考察で、各社の一次ソースが互いを関連づけているわけではありません。

各節の事実は、日本時間の12月8日に一次ソースで確かめました。Exchange の修正の有無は、同日の朝7時30分ごろの状態です。動画の発言が一次ソースと合わなかったところは、その節の最後に「動画の訂正」として挙げています。

{{< youtube "VFusFx2R3I0" >}}

## 1. Exchange Server の OWA の脆弱性 CVE-2026-145693

Microsoft は米国時間の12月6日（日本時間では12月7日（月）の午前1時）に、Exchange Server の Outlook Web Access（OWA）の脆弱性 CVE-2026-145693 を公表しました。[Exchange Team のブログ](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588)は、公表の時点で悪用が検知されている（Exploitation has been detected）と書いています。動画の題の「ゼロデイ」は、この修正前の悪用を指す言い方です。

- 種類: クロスサイトスクリプティング（CWE-79）で、MSRC の分類は「なりすまし（Spoofing）」です。[MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) の FAQ によると、認証されていない攻撃者が、細工したメールを対象のメールボックスに送ります。受け取った人が OWA でそのメールを開き、Microsoft が詳しく書いていない操作条件が重なると、その人のセッションでスクリプトが動き、その人としてメールの読み取りと送信ができます。
- CVSS: 3.1 で 9.3（Microsoft が採点）です。NVD は Microsoft の採点を副次として載せているだけで、NVD 自身の採点は確認時点でありません。
- 対象: Exchange Server Subscription Edition（SE。更新レベルを問わない）です。Exchange Online は影響を受けません。Exchange 2016 と 2019 はサポートが終わっていて、Microsoft は「恒久的に脆弱として扱うべき」と書いています。
- 修正: 確認時点（12月8日の朝、日本時間）で、恒久的な修正は公開されていません。Microsoft は SE 向けのセキュリティ更新を将来公開すると述べていて、時期は示していません。
- 緩和策: 緩和策 M2 は、5月に公表された CVE-2026-42897 のときと同じものです。ブログは「同じ緩和策を再び有効にしている」と書いています。2026年6月以降の更新を適用した SE で Exchange の緊急緩和サービスが動いていれば、自動で適用されます。ネットワークから切り離した環境では、手動のツール（EOMT）を使います。適用の状況は Exchange Health Checker で確かめられます。
- 緩和策の限界と副作用: この緩和策は CSP（Content Security Policy）に基づくため、CSP に対応しない Internet Explorer と、Edge の IE モードで OWA を使う場合は守られません。既知の副作用として、OWA の予定表の印刷ができなくなり、受信者側の閲覧ウィンドウでメール中の画像が正しく表示されないことがあります。
- CISA KEV: 12月7日（米国の日付）に追加されました。期限は12月10日（木）です。KEV の備考は、Microsoft が勧める緩和策をすぐに適用して確かめ、恒久的な更新が出たらすぐ適用するよう求めています。

5月の CVE-2026-42897 は、6月のセキュリティ更新で修正されました。7月14日の MSRC の更新は、7月の更新を入れたあとは緩和策を外してよいとしています。この件では、Proofpoint が TA488（Proofpoint はロシア寄りの攻撃者と呼んでいます）による悪用を報告しています。[Proofpoint の記事](https://www.proofpoint.com/us/blog/threat-insight/cleaning-out-inboxes-ta488-comes-outlook-another-half-click-exploit)によると、この攻撃者は7月22日ごろに悪用を始め、サーバー側に残る持続的なアクセスを作るため、資格情報の入れ替えでは締め出せないとしています。攻撃の手口の細部はここには書きません。

動画の訂正です。

- 動画では、前の脆弱性を悪用したのは「ロシアの国家関与が疑われる攻撃グループ」だと話しました（台本94行目）。Proofpoint の言葉は「ロシア寄り（Russia-aligned）」で、国家の関与までは書いていません。

## 2. Linux 7.4-rc6 と NVMe の修正

Torvalds は、米国太平洋時間の12月6日（日）15:18（日本時間 12月7日（月）08:18）に、[7.4-rc6 を告知](https://lwn.net/ml/all/gmail-patch-mxcgq4lc.y6dfpf5e8nx5@linux-foundation.org/)しました。告知は、rc6 は小さくないが rc5 よりは小さいと書き、何もなければ「7.4 はクリスマスの直前に出る」としています。さらに、7.5 の pull request はクリスマスの前にそろえて送ってほしいと呼びかけています。12月20日という日付は、告知には書かれていません。

今回の NVMe まわりの目玉は、2機種向けのクィーク（機種ごとの例外処理）です。

- Micron 2100AI/AT: [コミット](https://github.com/torvalds/linux/commit/0a2aa9e35308577f38dda20e123592a6354b0eb8)によると、このデバイスは、APST（Autonomous Power State Transition。電力状態の遷移を自動で行う機能）のテーブルを、512バイト単位で読みます。テーブルがページの末尾にあると読みが次のページに及び、IOMMU が有効だとフォルトとして報告されうるものの、コマンド自体は完了します。対処は、このデバイスにだけ512バイトのゼロ初期化したバッファを確保して渡すことです。投稿者は Micron の Bean Huo で、署名は micron.com のアドレスです。
- UMIS AM6B0: [コミット](https://github.com/torvalds/linux/commit/ddd65481541673361b23ea7efd7981f2f2242cd0)の投稿者は Luke Macken で、本文に自分の ThinkPad T14s Gen 7（arm-smmu-v3）が固まったと書いています。256バイトの小さいメモリ領域のブロックを PRP リストが埋めると、デバイスがブロックの末尾を越えて読みます。そのブロックがページの最後にあると、読みが次のページに及びます。そのページがマップされていないと、IOMMU のフォルトは記録されないまま固まります。対処は、このコントローラの小さいメモリ領域のブロックを512バイトにそろえることです。このコミットには `Assisted-by: LLM` の行があります。
- 回避策: カーネルのソースのコメントは、ps_max_latency_us を0にすると APST を止められると書いています（[core.c](https://github.com/torvalds/linux/blob/v7.4-rc6/drivers/nvme/host/core.c)）。Micron の修正の公式の案内ではなく、省電力の効果もなくなります。

block 層の pull request は42コミットで、[Axboe の本文](https://github.com/torvalds/linux/commit/b95a6d4916b4ac6812a0d7b848b04d3bff185d83)は、NVMe の変更の一部は7.5まで待てたが、十分にテストされていて Keith が束ねたので入れた、と書いています。含まれる NVMe の修正には、nvme-fc の解放済みメモリの使用、nvme-multipath のタイマーの競合、パススルーの要求でのドアベルの書き込み漏れなどがあります。

マージウィンドウの規模は、GitHub の比較（マージを含む件数）で、7.4が19,780件、7.3が16,267件、7.2が14,395件です（[7.4 の比較](https://github.com/torvalds/linux/compare/v7.3...v7.4-rc1)）。

動画の訂正です。

- 動画では、正式版の7.4は「12月20日前後」の見込みだと話しました（台本116-117行目、パネルにも表示）。Torvalds の告知が書いているのは「クリスマスの直前」までで、12月20日という日付は一次ソースにありません。
- 動画では、Axboe が「今回の修正の多くに AI の活用が関わっている」と語ったと報じられている、と話しました（台本161-164行目、パネルにも表示）。Axboe の pull request の本文に AI の語はなく、書かれているのは、7.5まで待てたものもあるが十分にテストされている、というところまでです。一次ソースで AI への言及を確認できたのは、UMIS AM6B0 の修正のコミットの `Assisted-by` の1件だけです。

## 3. Weston 17.0 Alpha

Weston 17.0 の Alpha は、12月2日（水）に wayland-devel で[告知](https://lore.freedesktop.org/wayland-devel/axAI-qi78W3cyCZZ@xpredator/)されました（日本時間でも12月2日）。告知の本文は 17.0.0 の Alpha としていて、配布物とタグの版は 16.0.91 です。前の 16.0 は7月14日（火）に[公開](https://lore.freedesktop.org/wayland-devel/alXq76OX4dVWoP3M@xpredator/)されています。

- 削除: 告知は、DRM の仮想 API と、atomic ではない旧来の API を削除したと書いています。これらを使っていた PipeWire と remoting のプラグインも、あわせて削除されました。
- 予告されていたこと: 非 atomic のモード設定の非推奨は、16 の Alpha の変更履歴に入っていました。Weston のメンテナーによる[Collabora の解説](https://collabora.com/news-and-blog/news-and-events/weston-16-hdr-ready-improved-debugging-and-drm-backend-features.html)は、次のリリースで削除する計画だと書いています。今回はそれを実行した形です。
- 非推奨: X11 バックエンドの非推奨が始まり、次のリリース以降で段階的に外す計画だと告知が書いています。
- Vulkan レンダラー: YCbCr のバッファを、DMA-BUF と共有メモリの両方で扱えるようになりました。GPU タイムラインへの対応も変更履歴に入っています。
- OpenGL レンダラー: テクスチャ圧縮の設定が加わりました。
- カラーマネジメント: 告知は、さらに改善が進んだと書いています。
- 文書: `LLM-USAGE.md`（LLM の利用の手引き）と `AGENTS.md` が追加されました。変更履歴で確認できたのはここまでで、中身は書きません。

動画の訂正です。

- 動画では、前の 16.0 で「HDR のカラーマネジメントが実用段階に入った」と話しました（台本208行目）。16.0 を解説した Collabora の記事は、トーンマッピングがないため HDR の対応は実験的なままだと書いています。
- 動画では、クリスマス前の安定版を目指すと話し、パネルに「12月22日 安定版 (暫定)」と出しました（台本247-248行目）。17.0 Alpha の告知にリリースの予定は書かれておらず、12月22日という日付は一次ソースでも二次ソースでも確認できませんでした。

## 4. VKD3D-Proton 3.2

VKD3D-Proton 3.2 は、2026年12月4日15:07（UTC。日本時間では12月5日（土）0:07）に[リリース](https://github.com/HansKristian-Work/vkd3d-proton/releases/tag/v3.2)されました。[README](https://github.com/HansKristian-Work/vkd3d-proton)によると、VKD3D-Proton は、Direct3D 12 を Vulkan の上に実装する VKD3D の fork で、Proton の Direct3D 12 対応の開発にあたります。リリースの本文は、バックエンドの大きな変更が中心で、機能と性能の変更は少ないと書いています。

- Descriptor heap: 全面的に既定になりました。従来の descriptor buffer の経路も、当面は `VKD3D_CONFIG=no_descriptor_heap` で使えます。Descriptor heap の堅牢性の機能も既定で有効になり、ゲームのコードの不具合でランダムに起きる GPU のハングの調査を減らす意図だと書かれています。
- dxil-spirv の書き直し: 新しいゲームの不具合の主な原因の1つだった制御フローの構造化の部分を、完全に書き直しました。Mesa の実装をゆるく参考にし、ファジングを重ねたとされ、旧い実装は削除されています。本文は、新しいゲームがリリース時に「そのまま動く」可能性がずっと高くなると書いています。
- 修正と回避策: 精密な FMA の扱いを変えました（DXIL の文書が誤っていたと書かれています）。サンプル単位のシェーディングの有効化の方法を直し、Turnip で一部の場面の性能が大きく上がったとされています。アプリごとの回避策とエンジンの検出は、C 言語の表を使う方式から、よりデータで駆動する方式に書き直しました。
- ドライバ側: [Mesa 26.2.0 のリリースノート](https://docs.mesa3d.org/relnotes/26.2.0.html)は、VK_EXT_descriptor_heap が anv と RADV で既定で有効になったと書いています。SteamOS に入っている Mesa の版は、確認できていません。

動画の訂正はありません。

## 5. JetBrains TeamCity の CVE-2026-136858

JetBrains は、TeamCity On-Premises の重大な脆弱性 CVE-2026-136858 を、欧州の日付で12月2日（水。日本時間では12月3日（木））に公表しました。[JetBrains のブログ](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/)によると、報告を受けたのは11月24日（火）です。エージェント登録の際の認証の回避で、認証されていない攻撃者が、HTTP(S) で TeamCity のサーバーに届けば、既存の認可されたビルドエージェントになりすませます。

- 影響: ビルドを横取りして秘密情報にアクセスしたり、ビルド結果を偽装して改ざんした成果物を公開したりできます。その成果物を使う下流のビルドで、攻撃者の用意したコードが実行されるおそれもあります。TeamCity のユーザーアカウントは要りません。
- CVSS: 3.1 で 9.1（JetBrains が採点）です。NVD は確認時点で未分析（Awaiting Analysis）で、NVD 自身の採点はありません。
- 修正版: On-Premises のすべての版が対象で、2026.1.7、2026.2.3、2026.3 で修正されました。更新できない場合は、2021.2 以降向けのセキュリティパッチのプラグインがあり、サーバーの再起動なしで入れられます。
- 追加の緩和策: `/app/agents` とそのサブパスへのアクセスを、正規のエージェントの IP アドレスだけに絞ります。クラウドのエージェントが使う送信元のアドレスと、経由する NAT ゲートウェイも含めます。
- ログの確認: 既存のエージェントなのに別の認可トークンだった、という趣旨の記録を探します。トークンが空でない記録は、既存のビルドエージェントの制御を奪おうとした試みの可能性がある、と JetBrains は書いています。空のトークンは通常の記録で、この確認では無視してかまいません。
- TeamCity Cloud: サービス側で対処済みで、利用者の対応は要らないと JetBrains は書いています。
- 悪用: JetBrains は公表の時点で、悪用を把握していないと書いていました。その後、[watchTowr の FAQ](https://watchtowr.com/intelligence/jetbrains-teamcity-cve-2026-136858-faq/)は、12月3日に同社のハニーポットのネットワークで悪用の試みを観測したと書いています。カナダのサイバーセキュリティセンターも、12月4日の更新で、公開情報では実環境で悪用されているとしています（[AV26-1224](https://www.cyber.gc.ca/en/alerts-advisories/jetbrains-security-advisory-av26-1224)）。センター自身が悪用を確認したわけではありません。
- CISA KEV: 確認時点（KEV の JSON は12月7日の公開）で、この CVE は載っていません。TeamCity の過去の認証回避である CVE-2024-27198 は、2024年3月7日に KEV に追加され、ランサムウェアの活動での利用が確認されています。7月の記事の TeamCity は別の CVE です。

動画の訂正です。

- 動画では、本来サーバーは ID と認可トークンの組み合わせを確かめるべきなのに、その照合の前に登録を受け付けていたと話し、ID は1から始まる連番で、1、2、3と順番に試すだけでなりすませると話しました（台本335-342行目、パネルにも表示。冒頭のトピック紹介の20行目と、402行目の「連番のIDが鍵の代わり」も同じです）。JetBrains の説明は「エージェント登録の際の認証の回避」までで、内部の処理の順序は公表していません。watchTowr の FAQ が書いているのは、有効なエージェント ID を推測する必要がある（例として "1"）ところまでで、「連番」や「順番に試す」という記述は一次ソースにありません。動画の題の「連番ID」も同じです。

## まとめ

5本を「手を入れて使い続けるか、作り直すか」でくくったのは書き手の考察です。確認する点を、各節の一次ソースの範囲で挙げます。

- Exchange: SE を使っているなら、緩和策 M2 が適用されているかを Exchange Health Checker で確かめ、IE と Edge の IE モードで OWA を使う利用者がいないかを見る。恒久的な更新は将来公開される予定なので、Exchange Team のブログと MSRC を見て、出たら適用する（[Exchange Team のブログ](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588)、[MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693)）。
- TeamCity: On-Premises を使っているなら、2026.1.7、2026.2.3、2026.3 のいずれかに更新する。更新できないときは、セキュリティパッチのプラグインと、エージェント登録のパスの IP 制限を使い、ログでトークンの不一致を確かめる（[JetBrains のブログ](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/)）。
- Linux 7.4 の rc を試す人: Micron 2100AI/AT と UMIS AM6B0 の SSD を使っているなら、該当のクィーク（[Micron](https://github.com/torvalds/linux/commit/0a2aa9e35308577f38dda20e123592a6354b0eb8)、[UMIS](https://github.com/torvalds/linux/commit/ddd65481541673361b23ea7efd7981f2f2242cd0)）が入ったカーネルかを確かめる。7.4 の正式版は、Torvalds によれば何もなければクリスマスの直前に出る。
- VKD3D-Proton: 3.2 で Descriptor heap が既定になった。3.2 が Proton に取り込まれたかは確認できていない。問題が出たときは `VKD3D_CONFIG=no_descriptor_heap` で従来の経路に戻せる（[リリース](https://github.com/HansKristian-Work/vkd3d-proton/releases/tag/v3.2)）。
- Weston: X11 バックエンドや PipeWire、remoting のプラグインを使っているなら、17.0 の Alpha の告知で削除と非推奨の範囲を確かめる（[告知](https://lore.freedesktop.org/wayland-devel/axAI-qi78W3cyCZZ@xpredator/)）。

## 参考リンク

- [Exchange Team: CVE-2026-145693](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588)
- [MSRC: CVE-2026-145693](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693)
- [CISA のアラート（KEV に追加）](https://www.cisa.gov/news-events/alerts/2026/12/07/cisa-adds-one-known-exploited-vulnerability-catalog)
- [Proofpoint: TA488 と CVE-2026-42897](https://www.proofpoint.com/us/blog/threat-insight/cleaning-out-inboxes-ta488-comes-outlook-another-half-click-exploit)
- [Linux 7.4-rc6 の告知](https://lwn.net/ml/all/gmail-patch-mxcgq4lc.y6dfpf5e8nx5@linux-foundation.org/)
- [Micron 2100AI/AT の修正](https://github.com/torvalds/linux/commit/0a2aa9e35308577f38dda20e123592a6354b0eb8)
- [UMIS AM6B0 の修正](https://github.com/torvalds/linux/commit/ddd65481541673361b23ea7efd7981f2f2242cd0)
- [Weston 17.0 Alpha の告知](https://lore.freedesktop.org/wayland-devel/axAI-qi78W3cyCZZ@xpredator/)
- [Collabora: Weston 16](https://collabora.com/news-and-blog/news-and-events/weston-16-hdr-ready-improved-debugging-and-drm-backend-features.html)
- [VKD3D-Proton 3.2 のリリース](https://github.com/HansKristian-Work/vkd3d-proton/releases/tag/v3.2)
- [Mesa 26.2.0 のリリースノート](https://docs.mesa3d.org/relnotes/26.2.0.html)
- [JetBrains: CVE-2026-136858](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/)
- [watchTowr: CVE-2026-136858 の FAQ](https://watchtowr.com/intelligence/jetbrains-teamcity-cve-2026-136858-faq/)
- [カナダのサイバーセキュリティセンター AV26-1224](https://www.cyber.gc.ca/en/alerts-advisories/jetbrains-security-advisory-av26-1224)

（2026/12/08 Linux・OSSトレンド）
