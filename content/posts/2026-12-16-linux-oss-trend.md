---
title: "P-521 署名の7ビットのずれ、更新後も鍵を入れ替えるのはいつか（2026/12/16 Linux・OSSトレンド）"
date: 2026-12-16T00:00:00+09:00
draft: false
tags: ["セキュリティ", "Rust", "暗号", "DeepSeek", "LLM", "VirtualBox", "仮想化", "Terraform", "HashiCorp", "macOS", "サイドチャネル"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

あなたの鍵は、いま誰が触れられる場所にありますか。2026年12月16日（水）の動画は、この問いを「許可なしで鍵が漏れる! 揺れるMacBookと7ビット あなたの鍵はどこにある? 2026年12月16日(水)」という題に込めて、5本を取り上げました。テーマは「許可を求められない場所や、わずかなズレの中に、守るべき鍵の行方が潜んでいる」です。

この「鍵」に当てはまるのは、署名の秘密鍵（2本目）、HCP Terraform に預けた認証情報（4本目）、MacBook で打つキー入力（5本目）の3本です。1本目の DeepSeek の新モデルと3本目の VirtualBox の報道は、鍵の話ではありません。3本を鍵という言葉で結ぶのは書き手の考察で、各節は一次ソースの記述に沿って書きます。

動画の発言が一次ソースと合わなかった箇所は、その節の末尾で訂正しています（1〜3本目と5本目。4本目は訂正なし）。確認時点は2026年12月16日（日本時間）です。動画は日本時間12月16日 5:32（12月15日 20:32 UTC）に公開されました。

{{< youtube "Yg2hVfjUv70" >}}

## 1. DeepSeek V4.1 Flash-1214 が重みを MIT ライセンスで公開

DeepSeek は2026年12月14日に V4.1 Flash の更新版 Flash-1214 を出しました。前回の更新は10月17日の1017です。[公式のアナウンス](https://api-docs.deepseek.com/news/news261214/)は Hugging Face と ModelScope での公開を告げ、[Hugging Face のモデルカード](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)は、リポジトリと重みを MIT ライセンスとしています。学習データや学習コードの公開は一次に書かれていないので、ここでは「オープンウェイト」と呼びます。

- 規模: Hugging Face の表示で総パラメータは 763B、コンテキストは 1M トークンです。論文（[arXiv:2609.19969](https://arxiv.org/abs/2609.19969)）は V4.1-Flash を、552B のバックボーンと 196B の Engram を持ち、1トークンあたりの活性パラメータが prefill で 8B、decode で 16B のモデルと説明します。763B と内訳の合計が合わない理由は、一次に書かれていません。重みのファイルの合計は、Hugging Face のファイル一覧で約 510GB です。必要な GPU の枚数は公式に書かれていないので、ここでは書きません。
- 狙い: 公式は、長い手順を要する画面操作（computer use）の改善と、並列ツール呼び出しによる往復と待ち時間の削減を挙げます。画面操作は、適切なエージェントの枠組み、権限、明確な指示がそろったときに、画面を読んでバックグラウンドで操作できるとしています。
- ベンチマーク: 次の値はすべて DeepSeek が公表した値で、他社の値は DeepSeek の表からの転記です。Terminal-Bench 4.1 は 1017 の 39.2 から 61.1、Terminal-Bench Science 0.1 は 11.3 から 46.5 です。後者の表には GPT 6.2 Sol の 67.1 と Claude Opus 5.5 の 63.3 も並び、公式は先行する非公開モデルとの差が残ると書いています。Terminal-Bench 4.1 でも、表には 1214 より高い値の他社モデルが並びます。コーディングの評価で DeepSeek 1214 のスコアを測った環境は Claude Code のハーネスで、他社の値は各社の報告から引いたものです。条件は同じではありません。
- API: Anthropic 形式と OpenAI 形式、Responses API に対応しています（[Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing)）。Change Log は、呼び出し方と価格は変わらず、`deepseek-flash` を使えば最新のモデルにつながると書きます。
- 量子化版: Hugging Face で 1214 を基にした量子化の登録は、2026年12月16日 6:50（日本時間）ごろに169件でした。改変版を含みます（[一覧](https://huggingface.co/models?other=base_model:quantized:deepseek-ai/DeepSeek-V4.1-Flash-1214)）。

この数字は DeepSeek 自身の表と記述に基づく値で、第三者の再現ではありません。使う側は、自分の用途に近いベンチマークの条件を、モデルカードの注記で確かめてください。

動画の訂正です。

- 動画では、台本51〜53行目（パネル52行目を含む）で、Engram メモリが KV キャッシュを強く圧縮すると話しました。論文では、Engram は記憶と計算を切り離す条件付きメモリです。KV キャッシュの縮小は、層をまたぐ KV の再利用と FP4 の KV キャッシュによるものです。
- 動画では、台本79行目で、API 利用者はモデル名を新しいものに書き換えるだけで切り替えられると話しました。API のモデル名は `deepseek-flash` のままで 1214 に切り替わっており、呼び出し方も価格も変わりません（DeepSeek の Change Log と Models & Pricing）。

## 2. RustCrypto の ecdsa / p521 で、署名に使うビットの取り方が逆だった

P-521 の ECDSA 署名で、ハッシュ値から使うビットを規格とは逆の側から取っていた問題です。有効なアドバイザリは [RUSTSEC-2026-0662](https://rustsec.org/advisories/RUSTSEC-2026-0662.html)（p521。2026年12月9日公開）です。ecdsa クレート側には [RUSTSEC-2026-0675](https://rustsec.org/advisories/RUSTSEC-2026-0675.html) が12月14日に付きましたが、12月15日 18:22 UTC（日本時間 12月16日 3:22）に取り下げられました。取り下げは脆弱性が無かったという意味ではありません。メンテナーは、問題は ecdsa の汎用の実装にあるが影響を受けたのは p521 だけで、他の曲線の利用者を不安にさせないよう p521 側に登録していた、と取り下げのコミットに書いています。

- バグの性質: FIPS 186-5 などの `bits2int` は、ハッシュ値の最も左の 521 ビットを残します。ecdsa 0.17.0 は、66 バイト（528 ビット）に切った値の下位 521 ビットを使っていました。使うビットの範囲が 528 − 521 = 7ビットずれており、動画の題の「7ビット」はこの差です。
- 影響する版: ecdsa 0.17.0-rc.23 から 0.17.0 と、p521 0.14.0-rc.15 から 0.14.0 です。ecdsa 0.17.0-rc.23・0.17.0 と p521 0.14.0 は crates.io で yank されています。修正版は ecdsa 0.17.1（2026年12月9日 20:37 UTC。日本時間 12月10日 5:37）と p521 0.14.1（12月10日 0:52 UTC。日本時間 同日 9:52）です。
- 条件: P-521 の鍵で、66バイト以上のプレハッシュを決定論的に署名した場合です。経路は `PrehashSigner` に限らず、出力の長いハッシュを使う `DigestSigner` にも及びます。ランダム化した署名は影響を受けません。通常の `Signer::sign` と SHA-512 の組み合わせ（出力は64バイト）も影響しません。ただし、64バイトのダイジェストの先頭をゼロで埋めて66バイトにすると、影響する経路に入る、とアドバイザリは書きます。
- 修正の落とし穴: アドバイザリは、アップグレードをまたいで同じ長いプレハッシュを同じ鍵で署名し直すと、ノンスが同じで署名する値だけが違う2本の署名ができ、鍵が漏れうると説明します。計算の中身はここには書きません。
- 鍵の入れ替え: RUSTSEC-2026-0662 は、ecdsa 0.17.0-rc.23 か 0.17.0 で66バイト以上のプレハッシュを決定論的に署名した場合、またはその使い方を否定できない場合は、署名を再開する前に P-521 の鍵を入れ替えるよう書いています。確認の対象は、その鍵を共有したすべての署名主体の、現在と過去の Cargo.lock です。
- 経緯: 報告は[公開の Issue #1450](https://github.com/RustCrypto/signatures/issues/1450)（2026年9月29日 UTC に起票）にあり、[修正 PR #1451](https://github.com/RustCrypto/signatures/pull/1451)は12月9日（UTC）にマージされました。

深刻度の点数は書きません。GitHub のアドバイザリは取得できず、点数は取り下げ済みの 0675 のページにしか載っていないためです。

動画の訂正です。

- 動画では、台本132行目で、hazmat の API に66バイト以上の値を渡したときだけと話しました。一次の条件は、P-521 で66バイト以上のプレハッシュを決定論的に署名した場合で、`DigestSigner` にも及びます。ランダム化署名は影響を受けません。

## 3. VirtualBox の開発の先細りを伝える報道と、7.2.24 の公開

発端は、Phoronix の Michael Larabel 氏の[記事](https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End)（米国東部時間12月14日。日本時間 12月15日（火）10:37）です。Phoronix は、Git の活動が9月末から急に減り、その間の変更は主に1人による同梱ライブラリの更新などの保守だと書きます。同時に、Oracle による廃止や終了の正式な発表は見ていない、とも書いています。確認時点で、[virtualbox.org](https://www.virtualbox.org/) のニュースにも終了の告知は見当たりません。

- 最新の版: 7.2.24 が2026年12月15日に出ました。[Changelog](https://www.virtualbox.org/wiki/Changelog-7.2)には保守リリースと書かれ、内容は「Security-related fixes.」です。7.2.22（2026年10月20日）も同じ書き方でした。
- コミット数: 月別の数字は Phoronix の記事ではなく、Hardware Busters が Sulat News の集計として載せています。9月104件、10月18件、11月4件で、書き手が GitHub の VirtualBox/virtualbox の main の履歴を数えた結果とも一致しました。1〜8月の月平均は約265件で、月ごとには118件から385件までばらつきます。
- 離職の報道: Phoronix は、VirtualBox のオーナー兼アーキテクトで、2002年の InnoTek の時代から関わってきた Knut St. Osmundsen 氏が、10月から Oracle に在籍していないと書きます。根拠は職歴の公開情報の記載とされ、Oracle はこれを確認していません。
- ライセンス: 本体は GPL v3、Extension Pack は個人利用と教育利用の無償ライセンス（PUEL）で、再配布には Oracle の個別のライセンスが要ります（[Licensing FAQ](https://www.virtualbox.org/wiki/Licensing_FAQ)）。
- 代替: Linux ホストでは [virt-manager](https://virt-manager.org/)（libvirt 経由で主に KVM を管理）や [GNOME Boxes](https://apps.gnome.org/Boxes/) があります。ディスクイメージは、[qemu-img](https://www.qemu.org/docs/master/tools/qemu-img.html) が VDI を読み込める形式として挙げています。

Oracle は終了を発表しておらず、セキュリティ修正の版は出ました。そのうえで、少人数の保守がどこまで続くかは、一次からは分かりません。企業1社が抱える OSS の先行きを気にして、移行の逃げ道を1本持っておく、というのは書き手の考察です。

動画の訂正です。

- 動画では、台本175〜176行目（パネル176行目を含む）で、夏までは月に300件前後のコミットがあったと話しました。2026年1〜8月の月平均は約265件で、月ごとに118〜385件とばらつきます（Hardware Busters が引く Sulat News の集計。GitHub の履歴での集計とも一致）。
- 動画では、台本182行目で、Osmundsen 氏をチーフアーキテクトと話しました。Phoronix の原文は "owner and architect" で、チーフアーキテクトの肩書きはありません。
- 動画では、台本190〜191行目（パネル191行目を含む）で、公式リポジトリを更新できる人がもういないと書き込まれたと話しました。伝えられた書き込みの趣旨は、名前を挙げた人たちは更新できない、というもので、更新できる人がもういない、は範囲を広げた言い換えです。

## 4. HashiCorp の HCP Terraform への不正アクセスと、サービスの停止

HashiCorp のセキュリティ速報 [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844) によると、HashiCorp は12月5日（土）に、CI システムをめぐる悪意のある可能性がある活動を特定しました。12月9日（水）16:13 UTC（日本時間 12月10日（木）1:13）には、HCP Terraform 内の不正アクセスを特定し、サービスを停止しました。復旧は12月15日（火）5:33 UTC（日本時間 14:33）に発表され、[ステータスページ](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W)でも解決済みです。確認時点で、速報とステータスページに、それ以降の更新はありません。

- 影響: 12月11日の更新は、一部の顧客に影響があり、その顧客には直接連絡したと書いています。影響を受けた顧客の数やアクセスされたデータの範囲、CI の件と HCP Terraform の件の関係は、速報に書かれていません。顧客の秘密が盗まれたとも書かれていません。
- 署名鍵: 12月15日の更新は、署名鍵の調査が完了し、鍵が侵害または持ち出された証拠は見つからなかったと書きます。公開済みのリリースが侵害された証拠も見つかっていません。この検証は HashiCorp が公開した製品とプロバイダーが対象で、第三者やコミュニティのプロバイダーは対象外とされています。
- 復旧後: HashiCorp は、全ワークスペースの自動適用（auto-apply）をオフにしました。再び有効にするかは利用者の判断です。
- 監査ログ: Standard または Premium の顧客向けに、保持を11月26日までさかのぼるよう延長しました。この延長は12月28日（月）に終わり、通常の14日の保持に戻ります。
- 二次の分析: Aikido Security は、12月5日に HashiCorp の GitHub のボットアカウント2つが12のリポジトリにワークフローを仕込んだと[分析](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)しています。エンコードした写しは GitHub の自動マスクの対象外で、公開ログから読めた、とも書きます。これは HashiCorp 自身の説明ではありません。

使う側の確認です。ステートとプランのファイルには、初期のデータベースのパスワードや API トークンのような機密の値が含まれうる、と [HashiCorp のドキュメント](https://developer.hashicorp.com/terraform/language/state/sensitive-data)は書きます。ステートが平文のファイルに保存されるのはローカルで使う場合の説明で、HCP Terraform は保存時にステートを暗号化する、ともドキュメントは書いています。HCP Terraform が VCS 連携のトークンなどを保管している点は[データの保護の文書](https://developer.hashicorp.com/terraform/cloud-docs/architectural-details/data-security)にありますが、今回の件で読まれたかどうかは、一次に書かれていません。HashiCorp の速報には、顧客にクラウドの認証情報の入れ替えを求める記述は、確認した範囲では見つかりませんでした。クラウドの鍵の洗い出しと、監査ログでの身に覚えのない操作の確認は、Aikido が[利用者向けに挙げた準備](https://www.aikido.dev/blog/hcp-terraform-unauthorized-access)で、HashiCorp の指示ではありません。

動画の訂正はありません。

## 5. keytremor が示した、MacBook の内蔵モーションセンサーからのキー入力の推定

[keytremor](https://github.com/ds-kimi/keytremor) は、Kimi Kuc 氏が MIT ライセンスで公開した研究プロジェクトです。MacBook の内蔵の加速度計とジャイロスコープから、打ったキーを推定する概念実証で、リポジトリは12月14日 UTC に作られました。

- 87.9%: 作者が MacBook Air M5（macOS 26.6.2）、タイピスト1人、加速度計とジャイロの併用、言語モデルの後処理ありで測った、文字の正解率です。加速度計だけでは 55.4% でした。キーを押した時刻はキーボードから取っています。42行・約2,400文字の散文での値で、規模は小さいと作者が書きます。
- 許可の確認: 作者によると、macOS 26 と 27 では、普通のアプリがセンサーを毎秒約800回読め、許可の確認も表示もありません。キーを押した時刻も、入力監視やアクセシビリティの権限を使わずに取れるとあります。作者は macOS 27.3 でも12月15日に確認したと書きます。ただし、権限なしの時刻と組み合わせた通しの精度は、作者が未測定と書いています。パスワードの推定やキーロガーとして使えるとは、作者は書いていません。
- 学習: 現状は、狙う相手と同じ端末・同じ人のラベル付きのタイピングが要ります。12月16日 1:32（日本時間）の README の追記で、作者は、多数のタイピストで学習した汎用モデルなら被害者ごとの学習は不要になりうる、と見通しを書きました。対象は MacBook Air M5 の1台で、M1〜M4 は未試験です。
- 先行研究: BRUTUS（[arXiv:2609.21569](https://arxiv.org/abs/2609.21569)。2026年9月18日提出）が、同じ種類の攻撃を先に発表しています。要旨は文字単位で 89.1% から 97.5% の精度と書き、keytremor は別の著者による独立した実装です。評価の分け方が違うので数字は直接比べられない、というのは作者の説明です。
- Apple: 作者は、BRUTUS が先に公表したので Apple は把握しているはず、と推論しています。Apple の対応は、確認時点では見つかりませんでした。作者は[開示の文書](https://github.com/ds-kimi/keytremor/blob/main/docs/disclosure.md)で、関連する問題の報告先に Apple Security Research を挙げています。
- 防御: 作者は、センサーを開いているプロセスの一覧を出す whoreads と、トラックパッドの触覚モーターでセンサーを乱す shield を提供します。shield は、ジャミングをかけたまま再学習する攻撃者に対して測っていないので、守りとして当てにしないでほしいと作者が書いています。

動画の題の「許可なしで鍵が漏れる!」は、センサーの読み取りと時刻の取得に許可の確認が出ない、という範囲の話です。通しで権限なしにキー入力が読まれる実演は、作者の文書にはありません。

動画の訂正です。

- 動画では、台本375〜377行目（パネル376行目を含む）で、whoreads で怪しいアプリが裏でセンサーを読んでいないか確かめられると話しました。作者の[調査メモ](https://github.com/ds-kimi/keytremor/blob/main/docs/whoreads-notes.md)は、HID イベント経由の読み取りは特定できない、短い読み取りは見逃す、プロセス名は偽装できる、という限界を書いています。確かめる手段の一つで、読んでいないことの証明にはなりません。

## まとめ

実務で確かめる点を、一次ソースの範囲で挙げます。

- ecdsa / p521: 署名に使っている版が、第2節の影響する版かを確かめます。66バイト以上のプレハッシュを決定論的に署名した可能性を否定できない P-521 の鍵は、署名を再開する前に入れ替えます（[RUSTSEC-2026-0662](https://rustsec.org/advisories/RUSTSEC-2026-0662.html)）。
- HCP Terraform: HashiCorp は復旧時に自動適用をオフにしました。再び有効にするかは利用者が判断します。延長された監査ログの保持は12月28日に終わるので、確かめたい期間のログはそれまでに取得します（[HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844)）。
- VirtualBox: 7.2.24 への更新を確かめます。代替の検討は、[virt-manager](https://virt-manager.org/) などの公式ページから始められます。
- DeepSeek: 使うなら、ベンチマークの注記と [Change Log](https://api-docs.deepseek.com/updates)で、モデル名と価格の扱いを確かめます。
- keytremor: 作者の README と調査メモで、評価の条件と限界を確かめます。

## 参考リンク

- [DeepSeek: DeepSeek-V4.1-Flash-1214 のアナウンス](https://api-docs.deepseek.com/news/news261214/)
- [RustSec: RUSTSEC-2026-0662](https://rustsec.org/advisories/RUSTSEC-2026-0662.html)
- [Phoronix: The Apparent End Of The Road For Oracle VirtualBox](https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End)
- [VirtualBox: Changelog 7.2](https://www.virtualbox.org/wiki/Changelog-7.2)
- [HashiCorp: HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844)
- [keytremor のリポジトリ](https://github.com/ds-kimi/keytremor)

（2026/12/16 Linux・OSSトレンド）
