---
title: "Zoom の4件の CVE は8月公表で修正版あり、NSA の勧告をめぐる P-256 の見方は確度が分かれ、Linux 安定版5本に CVE-2026-143532 の修正、dial9 の記事は allocator の2行の変更で identity 操作の p50 が約20 ms から約9 ms に、LLM Council の CVE-2026-77304 は 0.39.0 で修正（2026/12/09 Linux・OSSトレンド）"
date: 2026-12-09T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "Zoom", "暗号", "ポスト量子暗号", "NSA", "Chrome", "OpenSSH", "Linux カーネル", "Rust", "Tokio", "jemalloc", "AI", "LLM"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

Zoom のクライアント、暗号の曲線、カーネルの内部のキャッシュ、メモリ確保の仕組み、LLM に渡すファイルの選び方。2026年12月9日（水）の動画で取り上げた5本は、どれも、使う側がふだん意識せずに受け入れている部分の話でした。動画はこれを「誰も選んだ覚えのない既定値が、速さも危うさも左右している」というテーマでまとめています。5本をこの見方でくくるのは書き手の考察で、各社の一次ソースが互いを関連づけているわけではありません。

動画の題は「24時間で武器化、 2行で応答半減! Zoomの攻撃連鎖 Tokio高速化とLinux安定版 現場の既定値は大丈夫? 2026年12月09日(水)」です。「武器化」「半減」といった題の言葉は引用として扱い、本文では一次ソースの言い方に合わせます。

Zoom の4件は、2026年8月11日（火）に公表された件です。12月に新しく起きたことは確認できていません。動画がこの件を取り上げたのはテーマとの関係からだと、書き手は読んでいます。

一次ソースと食い違った動画の発言は、1本目の節の最後に「動画の訂正」としてまとめました。ほかの4本に訂正はありません。確認時点は2026年12月9日（日本時間）です。

{{< youtube "FSTiWEjpLZ4" >}}

## 1. Zoom のクライアントの CVE-2026-53413 ほか4件

Zoom は2026年8月11日（米国の日付）に、4件のセキュリティ情報を公表しました。[CVE-2026-53413（ZSB-26015）](https://www.zoom.com/en/trust/security-bulletin/zsb-26015)は、アノテーション機能のメッセージ処理で長さの確認が抜けていて、バッファへの上書きが起きる欠陥です。発見者は A Security（Idan Levcovich）で、「ZOOMSDAY」は同社の公表の題です。

- CVE-2026-53413: CVSS 3.1 で 8.3（High）です。採点は Zoom で、NVD は独自の評価を付けていません（確認時点で未分析）。
- CVE-2026-53414（[ZSB-26016](https://www.zoom.com/en/trust/security-bulletin/zsb-26016)）: 読み越しの欠陥で、Zoom の分類はサービス拒否です。CVSS 3.1 で 6.5（Medium、Zoom の採点）です。
- CVE-2026-53415（[ZSB-26017](https://www.zoom.com/en/trust/security-bulletin/zsb-26017)）: Use After Free で、会議の参加者がほかの参加者の端末でコードを実行できる可能性があります。CVSS 3.1 で 8.3（High、Zoom の採点）です。報告は Zoom Offensive Security と書かれています。A Security は、この欠陥を独立した2つ目のコード実行の欠陥として説明しています。
- CVE-2026-53416（[ZSB-26018](https://www.zoom.com/en/trust/security-bulletin/zsb-26018)）: VDI クライアントのパストラバーサルで、ローカルアクセスのある認証済みユーザーによる情報漏えいです。CVSS 3.1 で 7.1（High、Zoom の採点）です。
- 修正版: Zoom Workplace は 7.1.5 以降（延長サポートの系列は 7.0.6 以降）です。Zoom Rooms と Meeting SDK も 7.1.5、Video SDK は 2.6.5 以降です。VDI クライアントは 7.0.11 以降または 6.6.16 以降です。
- 悪用: 確認時点で、悪用の報告は見つかっていません。Orca Security の解説は「実環境での悪用は報告されていない」と書いています。CISA の KEV（カタログ 2026.12.08）にも、4件とも載っていません。

「24時間」は、発見者 A Security の[公表](https://a.security/blog/asecurity-zoomsday)にある自己申告です。同社は、脆弱性を見つけてから動作する攻撃コードを作るまでを、公開されている AI モデルへの20回未満の指示、24時間以内で行ったと書いています。モデル名は書かれていません。攻撃の手順はここには書きません。

A Security の経過表では、2026年6月22日（月）に 7.1.0 で 53413 と 53414 が、7月20日（月）に 7.1.5 で 53415 が修正されています。公表の8月11日より前に、修正版が出ていたことになります。Zoom 自身のリリースノートでは、この日付を確かめていません。

必要な条件について、A Security は、被害者に必要なのは会議にいることだけだと書いています。Zoom の CVSS は「ユーザー操作あり」で、ゼロクリックは発見者と Orca Security の言い方です。A Security の経過表では、修正前のクライアントを守るサーバー側の対策が2026年7月15日（水）に入っています。同社は、E2EE の会議ではサーバーが中身を検査できないため、この対策は効かないと書いています。また、E2EE を使っていてもこの攻撃は防げなかった、とも述べています。

Orca Security は[解説](https://orca.security/resources/research-pod/zoom-zero-click-rce-vulnerability-orca-security/)で、更新が行き渡るまでアノテーション、ファイル転送、ホワイトボード、リモート操作の機能を止める案を挙げています。これは Zoom の案内ではありません。

動画の訂正です。

- 動画では、重い欠陥2件を鎖のようにつなぎ、CVE-2026-53415 の Use After Free で ASLR を越える二段構えだと話しました（台本37行目、39-40行目、48行目、50-51行目、53行目。パネルは45行目と51行目）。A Security の公表では、53415 は連鎖の一部ではなく、独立した2つ目のコード実行の欠陥です。メモリの配置の手がかりになる漏えいは、53414 の側です。攻撃の中心は 53413 です。
- 動画では、条件を「画面共有をしているだけで」と話しました（台本32行目、59-60行目。パネルは60行目。冒頭のトピック紹介の19行目も同じです）。一次の条件は、会議に参加していることで、画面共有には限られません。
- 動画では、「月曜の朝に公表されたら、火曜の朝にはもう武器になってる」と話しました（台本71行目）。24時間は、研究者が脆弱性を見つけてから攻撃コードを作るまでの時間で、公表後の時間ではありません。公表は8月11日で、修正版はそれより前に出ていました。
- 動画では、開発キットも 7.1.5 以降だと話しました（台本88行目）。Video SDK は 2.6.5 以降です（Meeting SDK は 7.1.5）。

## 2. NSA の勧告と P-256

NSA は、国家安全保障システム（NSS）の所有者、運用者、ベンダーに、ポスト量子暗号への移行を急ぐよう勧告しました。NSA の原文は取得できなかったため、勧告の中身は、Filippo Valsorda の[解説](https://words.filippo.io/nsa-advisory/)（2026年12月2日付）と Bruce Schneier のブログが引用している範囲で書きます。

- 勧告の一文: Valsorda が引いた勧告には、各システムが使う暗号方式を洗い出し、CNSA 2.0 または CNSA 1.0 で認められていない方式を確かめるよう求める部分があります。例に挙がっているのは、P-384 と P-521 以外の ECDH・ECDSA の楕円曲線、EdDSA などです。
- Valsorda の読み: 256ビットの楕円曲線（P-256 と Curve25519、X25519、Ed25519）は、「破られたか、想定よりかなり弱い可能性が高い」（原文は likely broken or significantly weaker than we thought）と読んでいます。これは勧告の行間についての Valsorda の読みです。12月4日の本人の投稿（Bluesky）でも、この読みを変えないと書いています。
- Schneier: [12月3日のブログ](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)の追記で、信頼できる情報源から ECC P-256 は破られたと聞いた、と書いています。ただし、暗号の研究者が言う「破られた」は一般の意味と違うこと、詳細は知らず詳細が重要であることも添えています。
- 政府の声明: Valsorda が引いた NSA、CISA、ONCD の声明は、最近の SI の進展（原文は recent SI advances）は、その暗号に対し差し迫った広範な脅威とはならない、という評価を示しています。
- 公開された手法: int08h の[個人ブログ](https://www.int08h.com/post/how-cooked-are-your-keys/)は、P-256 に何が起きているかを説明した公開の論文はなく、あるのは手がかりと伝聞だと書いています。何を前提にした攻撃かについて3通りの仮定を整理していますが、どれが当たっているかは誰も知らない、という位置づけです。

現時点では、P-256 が破られたと断定できる一次の資料はありません。誰がどの程度の確度で言っているかを分けて読む必要があります。

別の話として、[Anthropic の研究](https://www.anthropic.com/research/ecdsa-curve-origins)（2026年10月16日公開）があります。NIST の曲線の seed（係数 b を決めるハッシュの元の値）の生成元が、C ライブラリの lrand48 に Unix タイムスタンプを与えた出力だと特定しています。P-224、P-256、P-384、P-521 の基点の選び方は説明できていません。Anthropic は、暗号の破りでも弱点でもないと明記しています。

実務に近い動きもあります。

- Chrome: [Google の記事](https://blog.google/security/keeping-https-connections-safe-in-chrome/)（12月3日付）によると、Chrome は2027年3月15日（月）以降、ECDSA P-256 を使う CA の鍵への信頼をやめる意向（intends to stop trusting）です。その CA にチェーンがつながる証明書は、新しい証明書への取り替えが要ります。Google は、サーバーの運用者に、チェーンに P-256 の CA 鍵がないかを確かめるよう求めています。
- OpenSSH: 公式ミラーのコミット履歴によると、12月5日に [ssh-keygen の既定の鍵の種類が ECDSA NISTP384 に変わりました](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)。Valsorda は、OpenSSH 10.6 に更新して `ssh-mldsa44-ed25519` の鍵へ移すことを勧めています。

動画の訂正はありません。

## 3. Linux 安定版5本と CVE-2026-143532

2026年12月6日（日）に、Linux の安定版が5本公開されました。kernel.org の `releases.json` では、公開は UTC の 00:01 から 00:24 で、日本時間でも同じ12月6日です。版は 7.3.8、6.18.67、6.12.121、6.6.164、6.1.194 です。kernel.org の ChangeLog に並ぶコミットの数は、7.3.8 が742、6.6.164 が1166です。

今回の修正には、CVE-2026-143532 が含まれます。[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143532) と CVE レコードの説明では、SO_REUSEPORT のためのバインドのキャッシュが、競合するソケットを受け入れていました。その結果、権限のないユーザーが、別のユーザーが待ち受けているポートで待ち受けられます。

- CVSS: 3.1 で 7.8（High）です。採点は kernel CNA で、NVD は確認時点で解析前です。
- 混入と範囲: [oss-security の投稿](https://www.openwall.com/lists/oss-security/2026/12/07/3)によると、2017年（4.11、4月30日）に入った、競合の確認を省く高速化が原因です。影響範囲は 4.11 から 7.4-rc3 です。9年間残っていたことになります。mainline の修正は 7.4-rc4（11月22日）で、5本の安定版すべてに入っています。
- 条件: IPv4 の 0.0.0.0 で TCP を待ち受けていて、IPv6 では待ち受けていないサービスが対象です（IPv6 の条件は発見者の解説による）。特権ポート（`ip_unprivileged_port_start` 未満）は対象外です。名前空間で分けられたコンテナ同士には届きません（CNA の説明では、VM や別のネットワーク名前空間をまたがない）。
- 開示: 発見者の Juan Agustin Niccolini が oss-security に投稿したのは、米国東部時間の12月7日（月）15:11（日本時間では12月8日（火）5:11）です。同じ投稿に検証用のコードが付いていました。修正そのものは、11月11日（水）に netdev へ公開されています。
- 対処: oss-security は、副作用なしで適用できる一般的な緩和策はなく、カーネルの更新が修正だと書いています。更新後に新しいカーネルで動いているかは、`uname -r` で確かめられます。これは書き手の補足です。
- KEV: カタログ 2026.12.08 の時点で、この CVE は載っていません。

5.10 と 5.15 の系列は、12月1日が最後の更新で、kernel.org は両方を EOL としています。上流の保守の予定（Projected EOL）は、6.1 と 6.6 が2027年12月、6.12 と 6.18 が2028年12月です。kernel.org は、この予定は変わりうると書いています。ディストリビューションのカーネルの期限は別なので、各社の案内を確かめる必要があります。この点は [kernel.org の Releases ページ](https://www.kernel.org/category/releases.html)にあります。

動画の訂正はありません。

## 4. Tokio のサービスで見つかったアロケータの競合

dial9 のブログに、Matthew Pope による寄稿（12月3日（木））が載りました。[記事](https://dial9-rs.github.io/blog/allocator-contention-in-a-tokio-service/)によると、Amazon Ion を扱う Tokio のサービスで、サーバー側の p50 の応答時間が、置き換え元の Java のシステムのクライアント側 p50 の9倍を超えていました。ion-rs が約2.3倍遅いだけでは、この差を説明できないとも書かれています。受け取ったデータをそのまま返す identity 操作の読み込みは 12 MB/s で、実際のトラフィックでは 28 MB/s でした（Graviton4）。

- 初期のプロファイル: 全サンプルの約60%で malloc、free、realloc がスタックに現れていました。この数字は初期のプロファイルのもので、記事に載っているフレームグラフは dial9 で作ったものではない、と脚注にあります。
- 原因の説明: 著者は「My best explanation」として、glibc のスレッドごとのキャッシュ（tcache）が小さい（既定でサイズごとに7個）ため、スレッドをまたぐ解放が続くと arena のロックを取り合う、と説明しています。著者自身が留保した説明です。
- 変更: システムの allocator（glibc の malloc）を tikv-jemallocator に替える2行のコード変更（`#[global_allocator]` と `static GLOBAL` の2行）です。identity 操作のサーバー側の p50 は約20 ms から約9 ms、p99 は約49 ms から約28 ms に下がりました。実トラフィック全体の応答が半減したとは書かれていません。
- ほかの修正: 著者は、これは必要だった修正の1つにすぎないと書いています。中間表現の排除、リクエスト単位の arena などにも手を入れています。
- 合成の試験: 別のスレッドで解放する条件では、glibc は jemalloc と mimalloc のどちらよりも約2.5倍遅くなりました。同じスレッドで解放する条件（16スレッド）では、glibc が 80 req/s、jemalloc が 95 req/s、mimalloc が 98 req/s で、著者は15〜20%遅いことを、glibc をやめる理由として十分かもしれないと書いています。jemalloc と mimalloc の選択は任意だったとも書いています。
- 範囲: 問題は Tokio に固有ではなく、Rayon や `std::thread` でも、スレッド間でヒープのメモリを渡す場合に起こりうる、と記事は書いています。
- 条件: 勧めは、フレームグラフで allocator が目立つなら、最初に試す手段の1つとして global allocator の変更を考える、というものです。

動画の訂正はありません。

## 5. LLM Council の CVE-2026-77304

LLM Council は、複数の LLM に同じ質問を出し、互いの回答をレビューさせ、議長役の LLM が合成する仕組みです（リポジトリは amiable-dev/llm-council、PyPI のパッケージ名は llm-council-core）。[GitHub のアドバイザリ GHSA-fpxw-qr53-pxfp](https://github.com/amiable-dev/llm-council/security/advisories/GHSA-fpxw-qr53-pxfp)は、verify などの機能が、コミット済みの認証情報のファイルの内容を、設定された外部の LLM プロバイダへのプロンプトに含めていた、と書いています。

- 欠陥: 独立した2つの欠陥です。1つ目は、`target_paths` を指定しない既定の呼び出しで、絞り込みが働かなかったことです。2つ目は、許可リストに `.env` と `.npmrc`、`.yarnrc` などが入っていたことです。2つ目は、ファイルを明示して指定した場合にも残りました。
- 条件: コミットされた内容だけが対象で、`.gitignore` 対象の未追跡のファイルは読まれません。遠隔の攻撃者はおらず、利用者自身の verify や gate の実行が原因です。npm のトークンは `.npmrc` の例として挙がっています。
- 版と CVSS: 影響は 0.22.0 以上 0.39.0 未満で、修正は 0.39.0 です。CVSS 3.1 で 5.3（Medium）で、採点は GitHub、NVD は確認時点で未分析です。KEV には載っていません。
- 日付: リポジトリのアドバイザリは、UTC の2026年7月10日（金）20:57（日本時間では7月11日（土）5:57）に公開されました。GitHub Advisory Database への掲載は UTC の12月7日 22:40（日本時間では12月8日 7:40）で、5か月近い差があります。
- 発見: 開発元のメンテナー自身が、ADR-053 を起草する過程で、PR #539 に対する Council のレビューをきっかけに見つけました。
- 修正の中身: 0.39.0 では、`.env*`、`.npmrc`、`.yarnrc` などを、読み込みの前に外すリストが入りました。このリストは上書きできません。

対処として、アドバイザリは、0.39.0 以降に上げること、git の履歴と verify の実行記録を照らし合わせて影響を受けたかを確かめること、影響があれば該当の認証情報を再発行（rotate）すること、LLM プロバイダのデータ保持の設定を確かめることを挙げています。確認の手順はアドバイザリに書かれています。

動画の訂正はありません。

## まとめ

5本を「誰も選んだ覚えのない既定値」でくくったのは書き手の考察です。確認する点を、各節の一次ソースの範囲で挙げます。

- Zoom: Workplace を 7.1.5 以降（延長サポートの系列は 7.0.6 以降）に更新し、Rooms と Meeting SDK は 7.1.5、Video SDK は 2.6.5、VDI クライアントは 7.0.11 または 6.6.16 以降かを確かめる（[ZSB-26017](https://www.zoom.com/en/trust/security-bulletin/zsb-26017)、[ZSB-26015](https://www.zoom.com/en/trust/security-bulletin/zsb-26015)）。
- P-256: 自分のサイトの証明書のチェーンに、ECDSA P-256 の CA 鍵がないかを確かめる。ある場合は、P-256 の CA 鍵を使わない CA の証明書に、2027年3月15日までに取り替える（[Google の記事](https://blog.google/security/keeping-https-connections-safe-in-chrome/)）。
- Linux: 使っている系列が 7.3.8、6.18.67、6.12.121、6.6.164、6.1.194 以降かを確かめる。ディストリビューションのカーネルは、各社の案内で修正の有無を見る（[oss-security の投稿](https://www.openwall.com/lists/oss-security/2026/12/07/3)）。
- アロケータ: フレームグラフで malloc や free が目立つ場合に、global allocator の変更を試す。測るのは自分のサービスで、記事の数字は著者の環境のものです（[dial9 のブログ](https://dial9-rs.github.io/blog/allocator-contention-in-a-tokio-service/)）。
- LLM Council: 0.39.0 以降に更新し、認証情報のファイルをコミットしたうえで verify を実行した場合は、アドバイザリの手順で影響の有無を確かめ、影響があれば鍵を再発行する（[GHSA-fpxw-qr53-pxfp](https://github.com/amiable-dev/llm-council/security/advisories/GHSA-fpxw-qr53-pxfp)）。

## 参考リンク

- [Zoom: ZSB-26015（CVE-2026-53413）](https://www.zoom.com/en/trust/security-bulletin/zsb-26015)
- [Zoom: ZSB-26016（CVE-2026-53414）](https://www.zoom.com/en/trust/security-bulletin/zsb-26016)
- [Zoom: ZSB-26017（CVE-2026-53415）](https://www.zoom.com/en/trust/security-bulletin/zsb-26017)
- [Zoom: ZSB-26018（CVE-2026-53416）](https://www.zoom.com/en/trust/security-bulletin/zsb-26018)
- [A Security: ZOOMSDAY](https://a.security/blog/asecurity-zoomsday)
- [Orca Security: Zoom の解説](https://orca.security/resources/research-pod/zoom-zero-click-rce-vulnerability-orca-security/)
- [Filippo Valsorda: What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/)
- [Schneier on Security: NSA の勧告](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)
- [Anthropic: Claude reveals ECDSA curve origins](https://www.anthropic.com/research/ecdsa-curve-origins)
- [Google: Chrome の P-256 CA 鍵の扱い](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
- [OpenSSH: ssh-keygen の既定の鍵の種類の変更](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)
- [NVD: CVE-2026-143532](https://nvd.nist.gov/vuln/detail/CVE-2026-143532)
- [oss-security: CVE-2026-143532 の開示](https://www.openwall.com/lists/oss-security/2026/12/07/3)
- [kernel.org: Releases](https://www.kernel.org/category/releases.html)
- [dial9 のブログ: Tokio のサービスのアロケータの競合](https://dial9-rs.github.io/blog/allocator-contention-in-a-tokio-service/)
- [GitHub Advisory: GHSA-fpxw-qr53-pxfp](https://github.com/amiable-dev/llm-council/security/advisories/GHSA-fpxw-qr53-pxfp)

（2026/12/09 Linux・OSSトレンド）
