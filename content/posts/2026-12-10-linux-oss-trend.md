---
title: "IIS 上で動く ASP.NET の欠陥 NemesIIS（CVE-2026-142748）は12月8日の月例更新で修正、Linux カーネルの CVE 通知は2週間で 2,310 通、OpenEuroLLM の Prelude 9B は訓練ログまで公開、Ivanti ITSM の CVE-2026-126124 は CVSS 3.1 で 10.0、SAP の12月のパッチデーは CVSS 3.1 で 10.0 が2件（2026/12/10 Linux・OSSトレンド）"
date: 2026-12-10T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "Windows", "IIS", "Linux カーネル", "オープンソース", "LLM", "AI", "Ivanti", "SAP", "Kubernetes"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

2026年12月10日（木）の動画は、CVSS の 10.0、2週間で 2,300 通を超えた通知、9B のモデルと、大きな数字を掲げた5本を取り上げました。動画のテーマは、数字の大きさではなく、その裏で実際に効いている条件を読むことです。この記事もそれにならい、点数は誰がどの版で付けたのか、影響はどんな条件で出るのかを一次ソースの言葉で確かめました。5本を同じ見方で並べたのは書き手の考察で、それぞれの一次ソースが互いの関係を述べているわけではありません。

題は「AIと掘り当てたIISの欠陥! 9年潜んだLinuxの穴と SAPの2件 点数だけで決めていませんか? 2026年12月10日(木)」でした。「掘り当てた」「穴」は題を引くときにだけ使い、本文は一次ソースの言い方で書きます。

動画の公開は日本時間の12月10日 5:15 で、台本は各社の公表時点の情報をもとにしています。その後に分かったことは1本目の節で補いました。動画の発言のうち一次ソースと食い違ったものは、各節の最後の「動画の訂正」にまとめています。確認時点は2026年12月10日（日本時間）です。

{{< youtube "1agSZ4WpkvA" >}}

## 1. NemesIIS（CVE-2026-142748）

Microsoft は、2026年12月8日（火、米国時間）の月例更新で [CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) の修正を出しました。公開は米国太平洋時間の8:00で、日本時間では12月9日（水）1:00 です。表題は「.NET Framework Remote Code Execution Vulnerability」で、欠陥の所在は IIS ではなく、IIS の上で動く ASP.NET（.NET Framework）です。NemesIIS は、発見者の Searchlight Cyber がつけた通称です。

- 条件: Microsoft の FAQ は、認証なしの攻撃者が、.NET Framework 上で実行時コンパイルを許す ASP.NET アプリに細工したリクエストを送ると、影響を受けた Web アプリの権限でコードを実行できる、と説明しています。ユーザー操作は要りません。.NET 5 以降と .NET Core は対象外です。発見者は、IIS と ASP.NET Framework を入れただけの素の Windows で成立したと書いています。
- CVSS: 3.1 で 9.8 です。採点は Microsoft で、NVD は Microsoft の値を副次として載せているだけで、NVD 自身の採点はありません。
- 対象: サポート中の Windows の .NET Framework 3.5 と 4.6.2〜4.8.1 です。発見者は Windows Server 2012 まで影響すると書いていますが、[CERT-EU の勧告](https://cert.europa.eu/publications/security-advisories/2026-024/)によると、2012 と 2012 R2 には修正が載っていません。
- 更新: 修正の KB は OS と .NET Framework の系統ごとに複数あります。Microsoft は、更新のあとに再起動するよう書いています。
- 設定: 発見者は、targetFramework が 4.6.2 未満か指定なしの場合に、攻撃の連鎖の最初の部品が成り立つと書いています。Akamai と Huntress は、互換性が保てる場合に 4.6.2 以上を指定する対応を挙げています。ただし Microsoft は回避策を載せておらず、まず必要なのは更新です。
- 攻撃の仕組み: 3つの小さな欠陥をつなげた連鎖で、パス処理、URL の書き換え、ASPX のコンパイル時のコード生成にまたがっています。具体的な手順はここには書きません。

発見の経緯について、[Searchlight Cyber の公表](https://www.slcyber.io/research/nemesiis)は、Adam Kues が OpenAI の Daybreak 系のモデルを使ったと書いています。Kues は、発見と連鎖の組み立てに AI の支援が大きかった（heavily AI-assisted）としつつ、どこを見るか、どうつなげるかについて、自分が多くの手ほどきと方向づけをしたとも書いています。AI が自力で見つけた、という書き方ではありません。OpenAI は別に Codex で Exchange と SharePoint を調べ、[公式ブログ](https://openai.com/index/vulnerability-response-with-ai/)によると、Searchlight Cyber と共同で Microsoft に報告しました。報告日は、Searchlight の公表では12月2日（水）です。Microsoft の謝辞は、Adam Kues with AssetNote です。

悪用について、Microsoft の公表時点では「悪用なし」でした。その後の観測は、観測した本人の言葉で並べます。

- GreyNoise: 自社の追跡の紹介文で、この脆弱性への悪用の試みを12月9日 07:08 UTC に最初に観測したと書いています。追跡ページ本体は開けず、紹介文で確かめました。
- Huntress: [自社のブログ](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet)で、12月9日に、サーバー上でコマンドを実行するリクエストを含む悪用を観測したと書いています。台数は更新が続いているため、ここには書きません。
- CISA: KEV（カタログの版 2026.12.09）に追加しました。期限は12月12日（土）です。

対処として Microsoft は、一覧の .NET Framework の更新を影響を受けるすべての Windows に入れ、再起動するよう書いています。更新を入れられない間の緩和として、Microsoft の [Azure WAF の案内](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-142748-upgrade-guidance-and-azure-waf-mitigations/4580359)、Akamai のルール、Cloudflare の12月9日付のルールがあります。Microsoft は WAF を補助の保護であり、更新の代わりではないと書いています。CERT-EU は、ASP.NET を使わないなら IIS から外せば露出はなくなると書いています。

動画の訂正です。

- 動画では、題と台本30行目で「IIS で見つかった」「IIS の欠陥」と話し、36行目と38行目（パネル）で「認証なしの1回の HTTP リクエストで好きなコードを動かせる」と話しました。欠陥の所在は IIS 上で動く ASP.NET（.NET Framework）です。Microsoft は条件を「実行時コンパイルを許す ASP.NET アプリ」とし、コードは「影響を受けた Web アプリの権限」で動くと説明しています。

## 2. Linux カーネルの CVE 通知と CVE-2026-143532

linux-cve-announce の公開アーカイブ（[openwall の12月分](https://lists.openwall.net/linux-cve-announce/2026/12/)と[11月分](https://lists.openwall.net/linux-cve-announce/2026/11/)）を日別に数えると、11月24日から12月7日までの2週間で 2,310 通の通知が出ていました（11月24日は0通）。前の2週間は 521 通です。これはアーカイブを数えた値です。通知には取り消しが4通含まれ、同じ ID が2回出たものもあるため、新しい CVE の数は通知の数より少なくなります。

件数の多さについて、[kernel.org の文書](https://docs.kernel.org/process/cve.html)によると、セキュリティ上の問題になりうる変更（potentially security issues）は、CVE の割り当てを担当する開発者が見つけ、自動で番号が割り当てられます。同じ文書は、件数が多く見える理由として、担当チームが用心しすぎの側に立ち、見つけたバグ修正のどれにも（any bugfix that they identify）番号を振ることを挙げています。この2週間に件数が集まった理由は、文書には書かれていません。報道の GazeWire（The Hacker News の要約）は、新しい脆弱性の急増や悪用の増加ではなく、自動で番号を割り当てる方針を反映した件数だと書いています。これは報道の見方として読みます。

その中の1件が、12月9日の記事で扱った [CVE-2026-143532](https://nvd.nist.gov/vuln/detail/CVE-2026-143532) です。詳しくは[12月9日の記事](https://blog.fuga.jp/posts/2026-12-09-linux-oss-trend/)を見てください。ここでは再掲にとどめます。

- 要点: 権限のないユーザーが、別のユーザーが待ち受けているポートで待ち受けられる欠陥です。混入は 4.11（2017年4月30日）で、影響範囲は 4.11 から 7.4-rc3 です。CVSS は 3.1 で 7.8（High）、採点は kernel CNA です。安定版は 7.3.8、6.18.67、6.12.121、6.6.164、6.1.194 に修正が入っています。
- 条件: 影響を受けるのは、IPv4 の全アドレス（0.0.0.0）で TCP を待ち受け、IPv6 では待ち受けていないサービスです。発見者は、特別な設定は要らないと書いています。SO_REUSEPORT は、攻撃する側が使う仕組みです。
- ベンチマーク: 発見者の計測では、16,384 個のソケットのバインドが、修正前 9.80 ms、修正後 9.86 ms です。修正は高速化を残しています。
- 別の採点: Red Hat は CVSS 3.1 で 5.3（Moderate）と採点しています。Red Hat の API 上、この採点の状態は draft です。
- ディストリビューション: Red Hat は、確認時点で RHEL 8〜10 を「Fix deferred」としています。Debian は、bookworm の 6.1.194-1 で修正済みです。Ubuntu の[セキュリティページ](https://ubuntu.com/security/CVE-2026-143532)は、確認時点で修正版の案内がありません。

同じ期間の通知には、CVE レコードに「Anthropic が Claude を使って見つけ、Ada Logics が検証した」と書かれた1件（[CVE-2026-139219](https://nvd.nist.gov/vuln/detail/CVE-2026-139219)）があります。CVSS 3.1 で 7.8（kernel CNA の採点）の、解放済みメモリを使い続ける種類の欠陥です。ほかの通知にも AI が関わったものがあるかは、2,310 通の全部を読んでいないため確認していません。

動画の訂正です。

- 動画では、優先度を上げる条件として「とくに SO_REUSEPORT を使うサービスがある場合」と話しました（台本194〜196行目。パネルは196行目）。被害を受けるサービスは SO_REUSEPORT を使っている必要がなく、IPv4 の 0.0.0.0 で TCP を待ち受け、IPv6 では待ち受けていないサービスが対象です。SO_REUSEPORT を使うのは攻撃する側です。

## 3. OpenEuroLLM の Prelude 9B

OpenEuroLLM は、heise online によると、当初20の欧州の研究機関、企業、計算センターで始まったコンソーシアムです。[公式ブログ](https://openeurollm.eu/blog/prelude-announcement)は、最初の公式モデルとして Prelude を公開したと書いています。構成は dense で、テキストだけを扱うベースモデルです。heise は、EU の Digital Europe Programme の資金と書いています。

- 規模と条件: パラメータは約90億（Hugging Face の API で 9,093,567,488）で、35言語に対応し、ライセンスは Apache 2.0 です（[モデルカード](https://huggingface.co/openeurollm/prelude-base)）。
- 公開物: 公式ブログによると、ベースモデル、anneal（decay）の段階の前後のチェックポイント、中間チェックポイント、訓練データ、訓練の設定とコード、Weights & Biases の訓練ログ、評価結果がすべて Apache 2.0 で公開されています。モデルカードは、チェックポイントを 2,400 イテレーションごとに保存したと書いています。
- 未公開の分: anneal（decay）の段階の訓練データは、モデルカードで coming soon とされています。
- 訓練: 公式ブログは、約10兆トークンで、8割が英語・数学・コード、残りの2割がほかの言語と書いています。計算はイタリアのボローニャにあるスーパーコンピュータの Leonardo で、1,024 GPU を使いました（heise は CINECA の運用と書いています）。
- 設計: モデルカードは、Qwen 3 のアーキテクチャに近い設計（closely follows）と書いています。
- 評価: 公式ブログは、多言語のベンチマークでは、評価した公開モデルの中で一貫して上位にあり、英語のベンチマークでは、同程度の規模の完全公開モデルと同等の水準だと書いています。これはコンソーシアム自身の評価です。
- 位置づけ: 今回はベースモデルで、モデルカードは、追加の学習なしにチャットボットやアシスタントとして使わないよう書いています。公式ブログは、指示に従うよう追加で学習した版（post-trained）を数週間のうちに出すと書いていますが、日付は示していません。
- 規則との関係: モデルカードは、欧州委員会のひな形に沿った、訓練に使った内容の公開サマリを出したと書いています。EU の AI 規則（第53条）は、汎用 AI モデルの提供者に、訓練に使った内容の十分に詳しい要約の公開を求めています。

作り方まで公開した、という点を主権（sovereignty）の話に結びつけるかどうかは、書き手の見方によります。公式ブログとモデルカードに、この言葉でのコンソーシアムの説明は見当たりません。

動画の訂正です。

- 動画では、「コンソーシアムの考え方では、主権の中身はデータ・工程・ライセンスの透明性」と話しました（台本245〜247行目。パネルは247行目）。公式ブログとモデルカードに、この位置づけは見当たりません。番組側の解釈でした。
- 動画では、指示に従うタイプを「年末から来年の初めに公開予定」と話しました（台本258〜259行目。パネルは259行目）。公式ブログは「数週間のうちに（in the next few weeks）」と書いていて、日付は示していません。

## 4. Ivanti ITSM の CVE-2026-126124

Ivanti IT Service Management（ITSM）の [CVE-2026-126124](https://nvd.nist.gov/vuln/detail/CVE-2026-126124) は、CVE レコード（CNA は Ivanti）によると、信頼できないデータのデシリアライズが原因で、認証なしの遠隔の攻撃者によるコード実行につながる欠陥です。CVE レコードの公開は2026年12月8日（火）15:26 UTC で、日本時間では12月9日（水）0:26 です。

- CVSS: 3.1 で 10.0 です。採点は CNA の Ivanti で、NVD は独自の評価を付けていません。ベクタの Scope は Changed です。
- 同じ発表の SQL インジェクション3件（CVE-2026-126125、126126、126127）: CVSS 3.1 で 8.8 で、採点は Ivanti です。認証済みの遠隔の攻撃者が、任意の SQL 文を実行できるとされています。
- 影響を受ける版: クラウド版は 2026.3.1.3 未満です。オンプレミス版は、2025.3、2025.4、2026.1、2026.2 のそれぞれで、「Nov 2026 Security Patch」より前の版です。
- クラウド版: Ivanti の記載（BleepingComputer が引用）は、クラウドサービスは2026年11月8日（日）時点で更新済みで、利用者の作業は要らない、というものです。
- 対象の確認: オンプレミス版は、自分の系列の「Nov 2026 Security Patch」を適用しているかを確かめます。2026.3.1.3 はクラウド側の版で、オンプレミスの確認には使えません。

悪用の状況は、確認時点で次のとおりです。

- Ivanti: 公表の時点で、この欠陥を悪用された顧客は把握していないと書いています（[BleepingComputer](https://www.bleepingcomputer.com/news/security/ivanti-warns-of-max-severity-itsm-remote-code-execution-flaw/) が引用）。
- CISA: SSVC の評価は exploitation: none です。KEV（カタログの版 2026.12.09）には載っていません。
- Previdian: 自社のハニーポットで、12月9日に Ivanti ITSM への悪用の試みを観測したと書いています。ただし、この活動が CVE-2026-126124 を狙ったものかは、自社でははっきりさせていない、としています（[Previdian のブログ](https://blog.previdian.com/ivanti-itsm-exploitation-attempts/)）。

発見者について、SecurityOnline は、Ivanti のバグバウンティプログラムの匿名の報告者が4件すべてを報告したと書いています。CVE レコードの発見者の欄は UNKNOWN で、この点は二次の報道1本の記述です。

Ivanti 自身のセキュリティ情報（[Security Advisory](https://hub.ivanti.com/s/article/Security-Advisory-Ivanti-ITSM-Multiple-CVEs)）は、確認時点でページの本文を取得できませんでした。回避策の有無は、このページで確かめる必要があります。Ivanti の別の製品（Connect Secure）の件は、[10月16日](https://blog.fuga.jp/posts/2026-10-16-linux-oss-trend/)と[11月2日](https://blog.fuga.jp/posts/2026-11-02-linux-oss-trend/)の記事で扱いました。

動画の訂正はありません。

## 5. SAP の12月のパッチデー

SAP の [Security Patch Day（2026年12月）](https://support.sap.com/en/my-support/knowledge-base/security-notes-news/december-2026.html)は、2026年12月8日に、新規のセキュリティノート32件、GitHub のセキュリティアドバイザリ2件を出し、既刊のノート4件を更新したと書いています。この中で CVSS 10.0 の2件が、動画の題の「SAPの2件」です。

- CVE-2026-120171（SAP Commerce Cloud の yForms）: 認可チェックの欠落です。CVE レコードは、影響を受ける環境の設定の問題で、コンポーネントへの意図しない外部アクセスが生じ、認証なしの攻撃者が内容の変更を含む不正な操作をできる、と書いています。対象は COM_CLOUD 2211-JDK21、修正は Security Note 3847861 です。CVSS 3.1 で 10.0 です。
- CVE-2026-120164（SAP BTP の Kyma Runtime、API Gateway）: 認可のバイパスです。NVD の説明は、特定のルーティング設定が重なると、認可ルールが正しく適用されない、と書いています。対象は API Gateway 3.12.1 以前で、修正は 3.12.2 以降、Security Note は 3850693 です。CVSS 3.1 で 10.0 です。機密性と完全性への影響は高、可用性への影響はなしと採点されています。
- 採点: 2件とも CVSS 3.1 で、採点は SAP（CNA）です。NVD は独自の評価を付けておらず、状態は分析待ちです。
- 同じ製品の別の件: SAP の一覧には、Commerce Cloud の証明書検証の不備（CVE-2026-91403）もあります。

Kyma の欠陥について、[GitHub のアドバイザリ GHSA-5gqh-vj87-4rjh](https://github.com/kyma-project/api-gateway/security/advisories/GHSA-5gqh-vj87-4rjh) は、APIRule v2 のルールが重なり、文書化された優先順位と排他の保証に反することで、認証なしのユーザーが制限のない操作をできる、と書いています。バックエンドのデータの読み取りと変更が範囲です。どのルールの組み合わせで起きるかは、ここには書きません。修正の 3.12.2 は、パッチデーより前の11月4日（水）にリリースされています。

悪用について、CISA の SSVC は2件とも exploitation: none で、KEV（2026-12-09 の版）にも載っていません。

動画の訂正です。

- 動画では、Kyma の欠陥の仕組みを「JWT の認可チェックより手前で行き先を決める処理が間違うので、チェック自体が走らない」と話しました（台本380〜381行目。パネルは381行目）。この処理順序の説明は、SAP、NVD、GitHub のアドバイザリのいずれにもなく、確認できませんでした。一次ソースが書いているのは、ルーティング設定が重なると認可ルールが正しく適用されない、という範囲までです。

## まとめ

点数や件数より先に確かめたいのは、自分の環境が条件に当てはまるかどうかです。確認する点を、各節の一次ソースの範囲で挙げます。

- IIS: 影響があるのは、IIS 上で動く ASP.NET（.NET Framework）で、実行時コンパイルを許すアプリです。対象の Windows に、Microsoft が挙げる .NET Framework の更新を入れて再起動したかを確かめます（[MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)）。Windows Server 2012 と 2012 R2 は修正が載っていないため、[CERT-EU の勧告](https://cert.europa.eu/publications/security-advisories/2026-024/)で対応を確かめます。
- Linux: CVE-2026-143532 について、使っている系列が 7.3.8、6.18.67、6.12.121、6.6.164、6.1.194 以降かを確かめます（[NVD: CVE-2026-143532](https://nvd.nist.gov/vuln/detail/CVE-2026-143532)）。ディストリビューションのカーネルは、各社の案内で修正の有無を見ます。2,310 通の通知は、自分の環境のカーネルの版と使っている機能に照らして絞るのが現実的だと、書き手は考えます。
- Ivanti ITSM: オンプレミス版は、自分の系列の「Nov 2026 Security Patch」を適用したかを確かめます。回避策の有無は Ivanti の情報で確かめます（[Security Advisory](https://hub.ivanti.com/s/article/Security-Advisory-Ivanti-ITSM-Multiple-CVEs)）。
- SAP: Commerce Cloud は Security Note 3847861、Kyma は Security Note 3850693 に従い、API Gateway を 3.12.2 以降にします。Kyma は、使っている版が 3.12.1 以下かを確かめます（[GHSA-5gqh-vj87-4rjh](https://github.com/kyma-project/api-gateway/security/advisories/GHSA-5gqh-vj87-4rjh)）。
- Prelude 9B: ベースモデルで、チャットには追加の学習が要ります。使うなら、モデルカードの公開物と、anneal（decay）の段階のデータが未公開である点を確かめます（[モデルカード](https://huggingface.co/openeurollm/prelude-base)）。

## 参考リンク

- [Microsoft MSRC: CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)
- [NVD: CVE-2026-142748](https://nvd.nist.gov/vuln/detail/CVE-2026-142748)
- [Searchlight Cyber: NemesIIS](https://www.slcyber.io/research/nemesiis)
- [OpenAI: Vulnerability response with AI](https://openai.com/index/vulnerability-response-with-ai/)
- [Huntress: NemesIIS の悪用](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet)
- [CERT-EU: 勧告 2026-024](https://cert.europa.eu/publications/security-advisories/2026-024/)
- [linux-cve-announce（openwall）2026年12月](https://lists.openwall.net/linux-cve-announce/2026/12/)
- [kernel.org: CVE の割り当ての方針](https://docs.kernel.org/process/cve.html)
- [oss-security: CVE-2026-143532 の開示](https://www.openwall.com/lists/oss-security/2026/12/07/3)
- [NVD: CVE-2026-143532](https://nvd.nist.gov/vuln/detail/CVE-2026-143532)
- [OpenEuroLLM: Prelude の発表](https://openeurollm.eu/blog/prelude-announcement)
- [Hugging Face: openeurollm/prelude-base](https://huggingface.co/openeurollm/prelude-base)
- [NVD: CVE-2026-126124](https://nvd.nist.gov/vuln/detail/CVE-2026-126124)
- [Previdian: Ivanti ITSM への悪用の試み](https://blog.previdian.com/ivanti-itsm-exploitation-attempts/)
- [SAP: Security Patch Day 2026年12月](https://support.sap.com/en/my-support/knowledge-base/security-notes-news/december-2026.html)
- [GitHub Advisory: GHSA-5gqh-vj87-4rjh](https://github.com/kyma-project/api-gateway/security/advisories/GHSA-5gqh-vj87-4rjh)

（2026/12/10 Linux・OSSトレンド）
