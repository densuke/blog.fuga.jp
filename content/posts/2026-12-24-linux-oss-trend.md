---
title: "LLM で書かれた脆弱性報告と、hyper のメンテナの負担（2026/12/24 Linux・OSSトレンド）"
date: 2026-12-24T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "CISA KEV", "ServiceNow", "Mistral", "hyper", "Rust", "Cloudflare", "Ivanti", "AI", "LLM"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

AI が仕事を速くしたあとで、出てきたものを読んで確かめ、必要なら作り直す手間は、誰が引き受けるのでしょうか。

2026年12月24日（木）の動画は、「1ドルのAIと86件の報告 Mistralとhyperの明暗 速さのツケは誰が払う? 2026年12月24日(木)」という題で、5本の話題を扱いました。テーマは「AIが速くした仕事の後始末を、誰が人の手で引き受けるのか」です。このテーマでくくれるのは、1本目（ServiceNow の修正の適用と確認）、2本目（Mistral の成績を確かめる側）、3本目（hyper に届く報告を読む側）、5本目（Ivanti に預けた連携の資格情報の作り直し）の4本です。4本目の Cloudflare は、ページの文言が変わった記録の話で、このテーマには入れません。4本をテーマで結ぶのは書き手の考察で、各節では一次ソースの記述に戻ります。

確認時点は2026年12月24日（日本時間）です。一次ソースと食い違った発言の訂正は、1本目と4本目の節の末尾にまとめています。2本目、3本目、5本目に訂正はありません。

{{< youtube "x-H_aJI8Ez0" >}}

## 1. ServiceNow AI Platform の CVE-2026-138442

ServiceNow は、自社の CNA としての [CVE の記録](https://www.cve.org/CVERecord?id=CVE-2026-138442)で、認証のない利用者がスクリプトのサンドボックスの制限を回避し、影響を受けるインスタンスで任意のコードを実行できる可能性がある、と書いています。分類は CWE-470（外部から制御できる入力でクラスやコードを選ばせる、いわゆる安全でないリフレクション）です。深刻度は CVSS v4.0 で 9.3（Critical）で、この値を付けたのは ServiceNow です。[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138442) では、NVD 自身の評価は CVSS v3.1 で 10.0 です。版が違う値なので、並べて比べないでください。ベクタは、ネットワーク越しで、権限も利用者の操作も要らない、という内容です。

- 悪用: CVE の記録は、ServiceNow が修正前に限定的な悪用を検知し、影響を受けた顧客には直接通知した、と書いています。攻撃の経路の詳細は公開されていません。Cloud Security Alliance（CSA、非営利団体）の[研究ノート](https://labs.cloudsecurityalliance.org/research/csa-research-note-servicenow-cve-2026-138442-sandbox-escape/)も、攻撃経路は不明で、公開されたエクスプロイトも見つからない、という趣旨で書いています。
- 修正の提供: CVE の記録によると、ホスト型のインスタンスには ServiceNow が更新を適用し、パートナーとセルフホストの顧客には更新を提供しました。ServiceNow のアドバイザリ [KB3241765](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765) は、セルフホストの顧客に、必要な更新を速やかに適用するか、修正済みのリリースへ上げるよう勧めています。KB3241765 は、ログインなしで読めます。
- 修正版のビルド: CVE の記録、KB3241765、NVD の CPE の一覧で、版ごとの書き方が食い違います。具体的なビルドは書きません。自分のインスタンスの版を、CVE の記録と KB3241765 の両方で確かめてください。
- KEV: CISA は[米国時間の2026年12月22日に KEV へ追加](https://www.cisa.gov/news-events/alerts/2026/12/22/cisa-adds-two-known-exploited-vulnerabilities-catalog)しました。連邦文民行政機関（FCEB）の対応期限は12月25日（金）です。CISA は、BOD 26-04 が適用されるのは FCEB だけだが、すべての組織にリスクに基づく脆弱性管理と、KEV の脆弱性の修正の優先を勧める、と書いています。
- 2026年で2件目: CSA は、サンドボックスの回避が実際の悪用と結びついた ServiceNow の件として、2026年では2件目と書いています。1件目は7月の CVE-2026-6875 で、このときの悪用の報告は ServiceNow ではなく第三者からでした。
- CSA の指摘: インスタンスには、連携用の資格情報が保存されていることがあり、インスタンス内でコードが動けば、連携先やデータに影響が及びうる、と CSA は書いています。ホスト型の顧客には、修正が各インスタンスで適用されているかを ServiceNow のサポートに確かめるよう勧め、インスタンスに保存した資格情報の作り直しも勧めています。

動画の訂正です。動画では、CVE の記録と ServiceNow のアドバイザリ（KB3241765）で悪用の書き方が食い違い、公式にはすり合わされていないと紹介しました（台本60〜66行目）。この食い違いは CSA が12月19日に指摘したものです。アドバイザリは12月21日に更新され、現在は CVE の記録と同じく、この CVE について限定的な悪用を検知したと書いています。放送した12月24日の時点では、古い説明でした。

## 2. Mistral Discovery と IMO 2026 の主張

Mistral は2026年12月22日に、科学研究に特化したチーム Mistral Discovery を[公式ブログ](https://mistral.ai/news/mistral-discovery/)で発表しました。研究を支えるのは、Mistral 5 Flash と Mistral 5 Nano の2つのモデルです。[Mistral のドキュメント](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview)によると、どちらも12月17日にパブリックプレビューとなり、オープンウェイトで公開されています。Flash は総パラメータ数が4220億で、活性パラメータは241億です。

- IMO 2026 の主張: ブログは、国際数学オリンピック（IMO）2026 で、Mistral 5 Flash と Claude Fable 5 がどちらも 42/42 を取り、費用は Flash が1ドル未満、Claude が51ドルだった、と書いています。42点と1ドル未満は Mistral の主張で、第三者による再現は、確認時点で見つかっていません。
- 採点: ブログによると、実行はウェブにもツールにも触れられない隔離環境で、採点は独立したフロンティアモデルが行いました。Mistral の[公開リポジトリ](https://github.com/mistral/mistral-5-discovery-release-20261222)の README は、点数と証明の確認は非公式で、IMO や MAA の公式の採点ではない、と書いています。
- 51ドルの出どころ: 51ドルは Mistral が測った値ではありません。ブログのリンク先の記事が紹介している、Deedy Das 氏の[公開リポジトリ](https://github.com/deedy/imo-2026)の値（51.05ドル、全ラウンドの合計）です。Das 氏の実行はエージェント用の枠組みを使っています。Mistral の実行はツールもネットも使わず、1問1回です。1ドル未満と51ドルは、同じ条件の比較ではありません。
- Putnam: ブログは、2026年12月5日の Putnam で、2つのモデルがどちらも12問中11問を解き、Nano は C2、Flash は D3 に軽微な誤りがあった、と書いています。README は、この点数も公式の採点ではないとしています。
- Erdős の問題: ブログは、Nano が "on a student laptop for under $3"（学生用のノートパソコンで3ドル未満）で、Erdős の問題4問の解答を出したと書いています。README によると、これらは自動の評価役による非公式の確認で、Lean での形式化はされていません。リポジトリは実行環境を「オフラインの Python のサンドボックス」と記録しており、モデル自体をノートパソコン上で動かしたかどうかは書いていません。
- 提携: ブログは、CERN とは、シミュレーションした LHC の衝突データで素粒子物理向けのモデルを作る意向書を交わし、CNRS や INRIA とは、オープンな数学のデータセットを作っている、と書いています。CERN の[告知](https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/)は、2026年10月15日付です。ASML とは、圧力と速度の場を予測するモデルを作り、[arXiv の論文](https://arxiv.org/abs/2610.14687)を出しています。

動画の訂正はありません。

## 3. hyper に届く LLM 生成の脆弱性報告

Rust 製の HTTP ライブラリ [hyper](https://github.com/hyperium/hyper) のメンテナ Sean McArthur 氏が、2026年12月22日に[ブログ](https://seanmonstar.com/blog/rising-cost-of-hyper-security/)を書きました。hyper の README によると、axum と warp は hyper の上に作られています。

- 件数: McArthur 氏は、例年は1年を通して10件未満だったセキュリティの報告が、今年は86件届いたと書いています。年の残りがまだ2週間あるときの数です。内訳は、アドバイザリになったものが1件、バグの修正につながったものが29件で、残りは誤りとして閉じました。29件は86件の約3分の1で、本人も、実際に直すべきバグを見つけた率は約33%と書いています。
- 報告の特徴: McArthur 氏は、ほとんどの報告が LLM で書かれていると書き、1、2段落で済むはずの内容が、本1冊分の長さで届くと書いています。同じ問題が別々の人から何件も届き、すでに公開で閉じた件を持ち出すものもあります。追加の質問への返事も、たいてい LLM の出力です。報告者のプロフィールには、公開された CVE の件数が実績として並ぶことがある、とも書いています。
- 深刻度: 本人の言葉で、"of course they all initially report that they are high severity"（もちろん、どれも最初は深刻度が高いと報告してくる）です。
- Linux カーネルの方針: [カーネルの文書](https://docs.kernel.org/process/security-bugs.html)は、AI の助けでバグを見つけた場合は、公開として扱うこと、公開するのは修正とその説明だけ、と書いています。McArthur 氏は脚注でこの方針に触れ、うなずきつつ、深刻度を LLM のボットと公開の場で議論したくないとも書いて、結論は出していません。
- 本人の主張: McArthur 氏は、"upgrading with the help of an LLM is so cheap" と書き、"Always be upgrading"（常に最新へ上げ続けよう）と結んでいます。直されるバグが多く、LLM を使えばアップグレードが安いから、という理由です。
- 支え手: スポンサーやリテーナーは、これまで仕事が回るように払ってきたが、作業量が大きく増えても、スポンサーやリテーナーは増えていない、と書いています。

動画の訂正はありません。

## 4. Cloudflare の責任 AI ページから消えた文言

Cloudflare の責任 AI のページ（[現行ページ](https://www.cloudflare.com/trust-hub/responsible-ai/)）で、LLM の学習についての文言が変わりました。[2026年12月8日（UTC）のスナップショット](https://web.archive.org/web/20261208220914/https://www.cloudflare.com/trust-hub/responsible-ai/)の導入文には、次の文がありました。

> What sets us apart is we do not train large language models (LLMs) ourselves, so customers never need to worry that their data is used to train LLMs.

（自社では LLM を学習させていないので、顧客のデータが LLM の学習に使われる心配は要らない、という趣旨）

[12月15日（UTC）のスナップショット](https://web.archive.org/web/20261215162727/https://www.cloudflare.com/trust-hub/responsible-ai/)には、この文がありません。日本時間では、12月9日 7:09 の記録にはあり、12月16日 1:27 の記録にはありません。この2つの間にスナップショットはなく、削除の時期は、この約6日18時間のどこか、としか言えません。

- 消えた範囲: 消えたのは導入文の1文だけではありません。FAQ にあった、顧客のコンテンツを LLM の学習に使わない、Cloudflare は自社の LLM を学習させず GPU も提供しない、という趣旨の3か所の文も、12月15日のスナップショットには見当たりません。ページ全体が書き直されています。
- 新しい記述: 書き直されたページは、「Network Data」の一部である脅威情報のデータを、不正や脅威の検知のためのモデルの学習に使うと書いています。また、Clef と Clairic を、第三者の Qwen モデルを微調整して作ったと書いています。Cloudflare 自身は、これらを[決定モデル](https://blog.cloudflare.com/clef-decision-models/)や抽出モデルと呼んでいます。
- 12月23日の追加: 12月23日（UTC）の 20:01 のスナップショットには、顧客のデータを、公開されている LLM や生成 AI のシステムの学習、改善、開発に使わない、という趣旨の文が入っています。12月24日の確認時点の現行ページにも同じ文があります。範囲は、削除された旧版の "any LLMs" より狭い書き方です。追加された時期は、同日の 09:19 と 20:01 のスナップショットの間です。
- 説明: 削除の理由や時期についての Cloudflare 自身の説明は、確認できませんでした。理由は書きません。

動画の訂正です。動画では、消えたのは「たった一文」だと話しました（台本222〜223行目）。導入文の1文のほかに、FAQ の3か所の同趣旨の文も、12月15日（UTC）のスナップショットには見当たりません。ページ全体が書き直されていました。

## 5. Ivanti のクラウド ITSM と Storm-3429

Microsoft は[セキュリティブログ](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/)（2026年12月22日）で、この活動を Storm-3429 として追跡していると書き、攻撃者が自動化に "agentic offensive framework (AOF)"（エージェント型の攻撃フレームワーク）を使ったと見ている（"we assess"）と書いています。これは Microsoft の見立てで、ブログは AOF の仕組みを定義していません。

Ivanti の告知の原文は、取得できていません。以下の Ivanti の記述は、[Help Net Security の記事](https://www.helpnetsecurity.com/2026/12/23/ivanti-cloud-itsm-ai-attack-stolen-credentials/)（12月23日）が伝える範囲です。

- 何が起きたか: Microsoft によると、顧客が Ivanti ITSM に預けた連携用の資格情報を保存したデータベースにアクセスがありました。攻撃者は、Ivanti Entra ID Connector などの連携用アプリのサービスプリンシパルとして、顧客の Entra ID にサインインしています。このサインインには、利用者の操作も多要素認証の確認も伴いません。サインインのあと、多くの場合は数分のうちにユーザー、グループ、アプリの一覧を調べています。
- 広がり: Microsoft は、複数のテナントで、他のアプリへのクライアントシークレットの追加や証明書の更新が成功したと書いています。ただし、要求の多くは失敗しています。一部のテナントでは、資格情報に関わる語でメールが検索されました。IP アドレスなどの痕跡は、ここには転記しません。
- Ivanti の対応: Help Net Security によると、Ivanti は12月21日に ITSM のクラウド環境を停止し、12月22日に、商用の全 ITSM 顧客へ、預けた資格情報は侵害されたものとして扱うよう伝えました。Ivanti は "At this time, we do not believe that there is a Zero-day vulnerability being used in these attacks"（現時点で、この攻撃にゼロデイの脆弱性が使われているとは考えていない）と述べ、AI ツールによる自動化された攻撃で、少なくとも ARTEX を含むと説明しています。ARTEX は[11月17日の記事](/posts/2026-11-17-linux-oss-trend/)で扱いました。Microsoft のブログは、Storm-3429 と ARTEX を結びつけていません。
- 停止中の環境: Help Net Security は、Ivanti のステータスページが12月23日時点で、13の環境を Major Outage としていたと書いています。
- 日付: Microsoft によると、Ivanti の告知は活動が見られ始めた日を12月17日としています。Microsoft が観測した最も早い成功のサインインは、12月18日 8:13（UTC。日本時間 17:13）です。
- 別件: 12月10日の[記事](/posts/2026-12-10-linux-oss-trend/)で扱った、オンプレミス版 ITSM の CVE とは別件です。今回、Ivanti は脆弱性の悪用ではなく、保存された資格情報の悪用と説明しています。

動画の訂正はありません。

## まとめ

実務で確かめておきたい点を挙げます。いずれも一次ソースが書いている範囲です。

- ServiceNow: 自分のインスタンスの版を、[CVE の記録](https://www.cve.org/CVERecord?id=CVE-2026-138442)と [KB3241765](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765)の両方で確かめます。ホスト型は、修正が各インスタンスで適用されているかを、ServiceNow のサポートに確かめるよう CSA が勧めています（[CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-servicenow-cve-2026-138442-sandbox-escape/)）。連邦文民行政機関の期限は12月25日（金）です。
- Ivanti のクラウド ITSM: 利用している場合、Ivanti は預けた資格情報を侵害されたものとして扱うよう伝えています。Microsoft は、影響を受けたサービスプリンシパルのサインインを止めること、12月17日以降のサービスプリンシパルのサインインを調べること、許可していない追加を消すことを案内しています（[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/)）。
- 預けている連携の資格情報: 外部のサービスに預けた資格情報を、一覧で出せるようにしておきます。ServiceNow のインスタンスにも、Ivanti ITSM にも、連携用の資格情報が保存されていました。作り直しの優先は、Microsoft が書く Ivanti の案内では、メールとコラボレーション、ID とアクセス管理の連携からです。
- LLM 生成の報告と成績: 報告を受ける側の作業量が大きく増えていることを、McArthur 氏の[ブログ](https://seanmonstar.com/blog/rising-cost-of-hyper-security/)が件数で示しています。hyper のようなプロジェクトに報告を出すときは、送る前に内容を自分で確かめます。Mistral の数値は、点数が非公式で、第三者の再現が確認できていない Mistral 自身の主張として読みます。

## 参考リンク

- [CVE-2026-138442（CVE の記録）](https://www.cve.org/CVERecord?id=CVE-2026-138442)
- [CISA: KEV への追加（2026年12月22日）](https://www.cisa.gov/news-events/alerts/2026/12/22/cisa-adds-two-known-exploited-vulnerabilities-catalog)
- [Mistral Discovery（Mistral 公式ブログ）](https://mistral.ai/news/mistral-discovery/)
- [The Rising Cost of Securing hyper（Sean McArthur 氏）](https://seanmonstar.com/blog/rising-cost-of-hyper-security/)
- [Cloudflare の責任 AI のページ（2026年12月8日のスナップショット）](https://web.archive.org/web/20261208220914/https://www.cloudflare.com/trust-hub/responsible-ai/)
- [Microsoft: Storm-3429 の AOF と Ivanti の連携資格情報](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/)

（2026/12/24 Linux・OSSトレンド）
