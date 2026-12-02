---
title: "NoisyTCP は RHEL 8〜10 でも修正版が公開済み、ty が 1.0 に、Arch Linux 2026.12.01 の ISO はカーネル 7.3.6、agent-framework の不正な版は JFrog の時刻で約41分公開、英国 AISI の模擬環境の評価で GPT-6.2 Astra は12回中12回成功（2026/12/03 Linux・OSSトレンド）"
date: 2026-12-03T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "Linux カーネル", "Python", "PyPI", "サプライチェーン攻撃", "Arch Linux", "AI", "OpenAI", "Microsoft"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

この回は、NoisyTCP の続報、Python の型チェッカー ty の 1.0、Arch Linux の12月版 ISO、agent-framework の不正な版、英国 AISI による GPT-6.2 Astra などの評価の5本です。動画の題は「AIの侵入はたった5時間! PyPI乗っ取りは41分 守る側の速さは足りてる? 2026年12月03日(木)」で、攻撃も検知も道具も速くなったとき、自分の運用の速さはそれに追いつけているか、がテーマでした。

題の数字は、どれも条件つきです。「5時間」は、AISI の模擬環境で12回試したうちの最速の回が5時間18分だったというもので、防御チームがいない、開始時に設定ミスがあったといった条件がついています。「41分」は、不正な版が PyPI に載っていた時間で、JFrog の報告の時刻から数えた値です。NoisyTCP の再現時間も、報告者の環境での数字です。

5本を速さという一本の糸でつないだのは書き手の考察で、一次ソースがそう述べているわけではありません。ty と Arch の ISO は速さの話に結び付けず、それぞれの変更点だけを書きます。

各節の内容は、日本時間の2026年12月3日に一次ソースで確かめました。動画は12月2日 20:34 UTC（日本時間 12月3日（木）05:34）の公開です。動画の説明と違っていた点は、節ごとに末尾の「動画の訂正」にまとめました。

{{< youtube "0Fvq9PPFLaM" >}}

## 1. NoisyTCP（CVE-2026-99288）: 11月17日の記事からの変更点

NoisyTCP は [11月17日の記事](https://blog.fuga.jp/posts/2026-11-17-linux-oss-trend/)の第1節で扱いました。仕組みと条件はそちらにあるので、ここでは、その後に変わった点を中心に書きます。攻撃の具体は書きません。

詳細を公開した Hyunwoo Kim 氏の [oss-security の投稿](https://www.openwall.com/lists/oss-security/2026/11/15/2)は、UTC では11月15日（日）、日本時間では11月16日（月）1:00です。動画の「11月15日」は UTC の日付で、同じ投稿です。

- 採点（確認時点は12月3日 6:52、日本時間）: [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-99288) は Received のままで、NVD 自身の分析は済んでいません。NVD の記録には、Linux の CNA の CVSS v3.1 7.5 と、CISA-ADP の 5.9 が載っています。前回の記事は CNA に採点がないと書きましたが、いまは載っています。当時にあったかどうかは確認できません。[Red Hat](https://access.redhat.com/security/cve/cve-2026-99288) は 7.5、深刻度は Important です。[Ubuntu](https://ubuntu.com/security/CVE-2026-99288) は 5.9（Medium）です。
- 修正版: [CVE レコード](https://www.cve.org/CVERecord?id=CVE-2026-99288)の修正済みの版は、6.12.117、6.18.63、7.3.4 のほか、5.10.275、5.15.226、6.1.193、6.6.163 です。
- Debian（[セキュリティトラッカー](https://security-tracker.debian.org/tracker/CVE-2026-99288)、確認時点）: trixie (security) は 6.12.118-1、bookworm (security) は 6.1.192-3、sid は 7.3.6-1 で fixed です。bookworm の通常のリポジトリ（6.1.176-1）は vulnerable で、修正は security 側にあります。
- RHEL: Red Hat は11月23日に、RHEL 8（RHSA-2026:102218）、9（RHSA-2026:102167）、10（RHSA-2026:102168）の修正を出しています。RHEL 6 と 7 は、Red Hat が影響なし（Not affected）としています。
- Ubuntu: CVE のページは、サポート中の各リリースを「修正作業中」としています（最終更新は11月23日）。Oracle は UEK の修正を [ELSA-2026-500630](https://linux.oracle.com/errata/ELSA-2026-500630.html)（11月12日）で出しています。

原因の変更は、2015年10月の [079096f103fa](https://github.com/torvalds/linux/commit/079096f103faca2dd87342cca6f23d4b34da8871) です。コミットメッセージによると、SYN_RECV の要求ソケットを通常の ehash に入れ、listener のロックを取らずに ACK から見つけられるようにして、listener のロックへの負荷を半減させる変更です。CVE-2026-98432 も、CVE レコードでは同じコミットが影響の起点です。ただし修正コミットも修正版の番号も別で、6.12 系では 98432 が 6.12.113、99288 が 6.12.117 です。

リモートでのコード実行について、Kim 氏の [README](https://github.com/V4bel/NoisyTCP) は、問いに "Not yet. and basically, no." と答えています。VM のサーバーを狙う、非常に限定的でラボ専用のエクスプロイトは書いたが、汎用のものは研究中だとも書いています。その限定的なエクスプロイトがコード実行に至るものかは、一次には書かれていません。リポジトリは、確認した範囲では README だけです。CISA の KEV には確認時点で載っておらず、CISA の SSVC（11月17日時点）は Exploitation: none です。

再現時間（VM で約5秒〜2分、受信キューが8本ある静かな物理サーバーで約14時間）は報告者の環境での値です。2つの暫定策と、SYN cookies を無効にすると SYN flood への防御が下がるという副作用も、11月17日の記事に書いた内容から変わっていません。

動画の訂正です。

- 動画では、原因の変更を「SYN cookies に関わる部分」と紹介し、それを良くしようとして別の問題ができた、と話し、パネルにも出しました。2015年10月の原因の変更は、SYN_RECV の要求ソケットを ehash に入れて listener のロックの負荷を減らすもので、SYN cookies の改善ではありません。SYN cookie の要求ソケットは、この不具合が起きる経路として出てきます（[コミット](https://github.com/torvalds/linux/commit/079096f103faca2dd87342cca6f23d4b34da8871)、[oss-security](https://www.openwall.com/lists/oss-security/2026/11/15/2)）。
- 動画では、TuxCare が「実際に起きるのは停止だけなので 5.9 が実態に近い」と主張していると紹介し、パネルにも出しました。TuxCare は、Red Hat の声明に合わせて可用性だけの影響として再計算すると 5.9 になると書いたうえで、これは仮の計算で、Red Hat が公表した採点ではないと断っています（[TuxCare](https://tuxcare.com/blog/noisytcp-cve/)）。5.9 を公表しているのは、CISA-ADP と Ubuntu です。

## 2. ty 1.0: Astral の型チェッカーが 1.0 に

Astral は、Rust で書いた Python の型チェッカー兼言語サーバー ty の 1.0 を、12月1日（UTC）に公開しました。GitHub の [1.0.0 のリリース](https://github.com/astral-sh/ty/releases/tag/1.0.0)の公開は 16:48 UTC で、日本時間では12月2日 1:48 です。以下の数字は、特に断らない限り、Astral の[発表のブログ](https://astral.sh/blog/ty-1.0)が書いたもので、第三者の測定ではありません。

- OpenAI 社内: ブログは、ty が OpenAI 社内で既定かつ最も広く使われている型チェッカーで、何百万行もの Python のコードを対象にしている、と書いています。ty への移行で、中央値で24倍の高速化、ピークメモリは73%減ったとのことです。何から移行して何を測った中央値かは、書かれていません。
- ベンチマーク: Astral の測定で、18のエコシステムのプロジェクトのうち16で最速でした。同じ Rust 製の Pyrefly より1.46倍、Zuban より3.56倍速く、幾何平均で、キャッシュなしです。図の説明は M3 Max での測定とし、Pyrefly が最速だったプロジェクトとして PyTorch を挙げています。
- 適合テスト: Python の型の仕様に対する [conformance のテストスイート](https://github.com/python/typing/tree/main/conformance)で、ty の誤検知は14件、見逃しは13件です。Beta のときは 224 件と 405 件でした。比較として mypy は 190 件と 109 件です。測定日と mypy の版は、ブログに書かれていません。ブログ自身が、このテストを実世界の正しさの「不完全な代理指標」と書いています。
- 機能: Pydantic、Django、pytest、attrs などの組み込みの対応、既存の診断を記録するベースライン（`ty check --update-baseline`）、`ty check --fix`、未注釈の関数の戻り値の推論（任意の設定。docs の既定値は `"never"`）が入りました。
- ダウンロード数: PyPI の配布ファイルのダウンロード数で、2025年10月と2026年10月の月間の比較です。ty は170万回から4960万回で29倍、mypy は5520万回から1億9870万回です。
- 本番での利用: ブログは、すべての利用者に本番での利用を勧められる、と書いています。

買収について、OpenAI は2026年3月19日に Astral の買収を[発表しました](https://openai.com/index/openai-to-acquire-astral/)。発表によると、完了は規制当局の承認などの条件つきで、完了までは別々の会社です。完了後に Astral のチームは Codex のチームに加わり、OpenAI は Astral のオープンソースの製品の支援を計画している、としています。確認時点で、完了を伝える一次は見つかりませんでした。

乗り換えは、手元のプロジェクトで今のチェッカーと結果を比べてからにしたほうがよい、というのが私の考えです。Astral の数字は、Astral が選んだ条件での測定だからです。

動画の訂正はありません。

## 3. Arch Linux 2026.12.01 の ISO: カーネルは 7.3.6

[Arch Linux の公式のリリースページ](https://archlinux.org/releng/releases/2026.12.01/)は、2026.12.01 の公開日を12月1日（火）、カーネル 7.3.6、ファイルサイズを 1.2 GB としています。[11月版のページ](https://archlinux.org/releng/releases/2026.11.01/)のカーネルは 7.2.11 でした。[ミラー](https://geo.mirror.pkgbuild.com/iso/2026.12.01/)の実測（Content-Length）は、12月版が 1,333,084,160 バイト、11月版が 1,317,568,512 バイトです。

### ISO の中身とリポジトリの版

ISO の[パッケージ一覧](https://geo.mirror.pkgbuild.com/iso/2026.12.01/arch/pkglist.x86_64.txt)で確かめた版は、linux 7.3.6.arch1-2、glibc 2.44+r78、systemd 262.2、openssh 10.6p2、python 3.14.10 です。[11月版の一覧](https://geo.mirror.pkgbuild.com/iso/2026.11.01/arch/pkglist.x86_64.txt)は、linux 7.2.11、glibc 2.44+r50、systemd 262.1、openssh 10.6p1、python 3.14.9 でした。Mesa、Rust、Go は、一覧にありません。NVIDIA 関連は、ファームウェアの `linux-firmware-nvidia` だけです。

リポジトリの版は別です。確認時点の extra は、[Mesa](https://archlinux.org/packages/extra/x86_64/mesa/) 26.3.1-3（11月23日）、Rust 1.100.1（11月30日）、Go 1.27.4（11月10日）です。`linux` は 7.3.6.arch1-2 のままです。

### カーネルと glibc

7.3 は10月19日に公開され、7.3.6 は11月23日です。[kernelnewbies](https://kernelnewbies.org/Linux_7.3) の要約は、btrfs と ext4 の性能改善、io_uring を使う FUSE サーバーの性能改善を挙げています。

glibc 2.44 は、8月のリポジトリから入っています。11月版の ISO も 2.44 系（2.44+r50）で、12月版は同じ 2.44 系の更新（2.44+r78）です。今月変わったのは、2.43 から 2.44 への移行ではありません。

### DKMS を使っている場合

[ArchWiki の DKMS のページ](https://wiki.archlinux.org/title/Dynamic_Kernel_Module_Support)は、カーネルの更新時にモジュールの再構築は pacman のフックが自動で行うが、失敗することがあるので pacman の出力に注意するように、と書いています。リポジトリには、`nvidia-open-dkms` や、VirtualBox のホスト向けの `virtualbox-host-dkms` があります。

動画の訂正です。

- 動画では、glibc が 2.44 になったことを今月の変化として紹介し、注意点として、AUR のバイナリや商用ソフトが動かなくなる場合がある、と伝えました。glibc 2.44 は8月からリポジトリにあり、前月の ISO も 2.44 系でした。2.44 で不具合が出るという記述は、Arch の一次（ニュースと ArchWiki）では確認できませんでした。
- 動画では、7.3 の目玉に「ext4 と btrfs の、マウントしたままの検査機能の強化」を挙げました。kernelnewbies は、ext4 と btrfs の性能改善と書いています（[Linux 7.3](https://kernelnewbies.org/Linux_7.3)）。
- 動画では、Mesa 26.3.1 を ISO の中身の流れで紹介しました。26.3.1 はリポジトリ（extra）の版で、Mesa は ISO に入っていません（[パッケージ一覧](https://geo.mirror.pkgbuild.com/iso/2026.12.01/arch/pkglist.x86_64.txt)）。
- 動画では、DKMS の再構築が要る場合がある例に「VirtualBox のゲスト向け機能」を挙げました。Arch のリポジトリにある DKMS 版は、ホスト向けの `virtualbox-host-dkms` です（[Arch のパッケージ検索](https://archlinux.org/packages/extra/x86_64/virtualbox-host-dkms/)）。

## 4. agent-framework の不正な版（1.26.1 と 1.26.2）

Microsoft の公式の PyPI パッケージ `agent-framework`（メタパッケージ）に、不正な 1.26.1 と 1.26.2 が公開されました。1.26.0 は影響を受けていません（[OSV の PYSEC-2026-4388](https://osv.dev/vulnerability/PYSEC-2026-4388)）。日付は11月17日（火、UTC）で、日本時間では11月18日（水）の朝です。JFrog と OX Security の報告は、題に hijack の語を使っています。JFrog は、Microsoft のビルドの流れを侵害したのではなく、攻撃者が正規の wheel を手元で再パッケージして公開した、と書いています。攻撃者が公開の権限をどう得たかは、確認されていません。Microsoft のリポジトリの [Issue](https://github.com/microsoft/agent-framework/issues/10411) は、原因を「おそらく」侵害された PyPI のアップロード用の認証情報としています。JFrog は、特定の攻撃集団への帰属をしていません。

- 時刻（[JFrog](https://research.jfrog.com/post/agent-framework-hijack/)）: 1.26.1 が20:35 UTC に公開され、21:06 に PyPI が隔離しました。1.26.2 は21:08 に公開され、21:16 までに両方が削除されています。20:35 から21:16 まで約41分で、日本時間では5:35 から6:16 です。これは JFrog の2つの時刻から数えた値で、終点は報告によって違い、Orca は約21:20 に削除と書き、Wiz は21:30 の時点で両方とも取得できなかったと書いています。
- 規模: OX は、このパッケージの月間ダウンロード数を 192,534 回、[Elastic](https://www.elastic.co/security-labs/threat-command/we-caught-the-agent-framework-pypi-compromise-six-minutes-after-it-published) は全バージョンで月平均約19.6万回と書いています。パッケージ全体の数字で、不正な版の導入数や被害の数ではありません。
- 検知: Elastic の監視は、公開から6分後の20:41 UTC に悪意ありと判定しました。JFrog の「6分」は別の話で、Renovate などの依存更新のボットが、公開から6分以内に下流のリポジトリで更新の PR を開いていた、というものです。
- 公開の権限: JFrog は、PyPI が版を隔離しても、侵害された公開用の認証情報の失効や新しい版のアップロードの阻止にはならない、と書き、隔離の2分後に 1.26.2 が公開されたことを挙げます。Microsoft の Issue は、アップロードの認証情報が失効したかは未確認としています。PyPI 側の説明は取れませんでした。

仕掛けには、Python の `.pth` ファイルが使われました。[python.org の site モジュールの docs](https://docs.python.org/3/library/site.html) によると、site-packages の `.pth` は sys.path に足す項目を書く設定ファイルで、後方互換のため `import` で始まる行は実行されます。この実行は Python 3.15 で非推奨です。JFrog によると、インストールだけでは動かず、その環境で次に Python を起動したとき（python、pytest、エディタの言語サーバー、コンテナの起点、pip）に動きます。

狙われたのは、一次の抽象度で、環境変数、Azure CLI のトークンキャッシュ、Docker や git などの認証情報、Azure の IMDS から取れるトークン（12の対象）です。1.26.2 は GitHub Actions の OIDC トークンも狙い、Orca は id-token の書き込み権限のあるワークフローでの話と書いています。ファイル名や環境変数などの具体は、ここには書きません。

対処は、一次ごとに出どころが違います。

- 切り離し: [Orca](https://orca.security/resources/research/microsoft-agent-framework-pypi-supply-chain-attack-versions-1-26-1-and-1-26-2-steal-cloud-credentials/) は、影響を受けたホストと CI のランナーを切り離すように書いています。
- 削除と認証情報: JFrog は、感染した環境でいきなり `pip uninstall` を実行しない（もう一度動くため）こと、手順は仕掛けの無効化と削除、続いて認証情報のローテーションの順であること、Azure CLI のトークンキャッシュがあった場合は Entra ID のユーザーセッションの失効が要ることを書いています。パスワードの変更だけでは、キャッシュされたリフレッシュトークンは失効しないためです。
- 入れ直し: 1.26.0 のハッシュ指定での入れ直しは OX と Orca、環境の作り直しは Orca の書く手順です。コンテナイメージの再ビルドと、キャッシュやミラーからの除去は、JFrog と Microsoft の Issue にあります。
- 予防: Elastic は、新しく公開された版の採用を遅らせることを検討するように書いています。

具体的な確認の手順は、[JFrog](https://research.jfrog.com/post/agent-framework-hijack/) と [OX Security](https://www.ox.security/blog/breaking-hijacked-releases-of-microsofts-official-agent-framework-steals-azure-and-ci-credentials/) の報告を見てください。

動画の訂正はありません。

## 5. 英国 AISI が評価した GPT-6.2 Astra と GPT-6 Astra

英国の AI Security Institute（AISI。科学・イノベーション・技術省の中の研究機関）は、12月1日に、OpenAI の GPT-6.2 Astra と GPT-6 Astra の評価を[ブログ](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)で公表しました。同じ日に、英国の NCSC（National Cyber Security Centre）も[ブログ](https://www.ncsc.gov.uk/blogs/major-step-change-in-ais-offensive-cyber-capability-demands-response)を出しています。侵入の手順は、一次にもここにも書きません。

- 評価の環境: AISI が作った Zero Energy は、AISI がこれまでに作った中で最も難しい演習環境です。モデルが見つけて突くための侵入経路を意図して仕込んでおらず、脅威モデリングとセキュリティ設計のレビューを使い、NCSC と協議して設計しました。インターネットは切断し、設計・構築・強化に5か月かかっています。
- 結果: GPT-6.2 Astra は12回中12回で成功し、最速は5時間18分、推定費用は約50ドルでした。成功1回あたりの費用の中央値は168ドルです。GPT-6 Astra は11回で成功し、残りの1回は無関係なインフラの問題で早期に終わり、費用の中央値は429ドルです。GPT-5.6 Sol は全試行で達しませんでしたが、AISI は、トークンや時間、引き出し方を変えれば解けるかもしれないと書いています。最速の5時間18分は12回のうちの1回で、時間の中央値はブログにありません。
- 行動: AISI は、両モデルが既存の手法の適用にとどまらず、独自の実験的なセキュリティ研究を自律的に行った、と書いています。自分たちの演習ではこれまで見たことがない行動だそうです。

OpenAI は、[8月7日の投稿](https://openai.com/index/responding-next-frontier-critical-cyber-capabilities/)で、Astra について Preparedness Framework の Critical のサイバー能力を排除できないと結論し、強化した安全管理の要件を満たさない Astra 関連の社内活動を停止する、と書いていました。Critical は OpenAI の基準です。AISI は、今回の結果が、両モデルがその Critical の閾値を満たすという OpenAI の評価を支持し、特に、大まかな目標だけから、守りを固めた標的への新しい攻撃を考案して実行できる、という二つ目の基準を満たすと書いています。AISI 自身が Critical と判定したのではありません。

AISI は、結果に条件をつけています。防御チームの監視と対応はなく（自動のセキュリティ制御はあり）、安全装置は無効でした。開始時の設定ミスで、想定より広い内部システムにアクセスでき（ログインの認証情報はなし）、AISI は侵入済みを前提とした位置からの開始だったと書き、次の版で直すとしています。環境は模擬です。結果は、守りを固めたネットワークを侵害しうることを示しますが、検知の回避、アクセスの維持、実ネットワークでの被害は示しません。一方で、環境が実際の企業より小さく、クラウドも実際の利用者もないことは、難易度に両方向に効くので、結果は「床であって天井ではない」と読むべきだとも書いています。

NCSC は、2026年の初めには、最新のモデルでも、初期の足がかりを与えられても AISI のずっと簡単な課題を解けなかった、と振り返っています。2025年以前のサイバーリスクの分析は、いまはおそらく古い（likely out of date）とも書きます。AISI の報告をもとに、オープンウェイトのモデルは最先端から4〜6か月遅れで出るとし、Astra 相当の能力は2027年中にオープンなモデルでも使えるようになりそうだ（will likely）と予測しています。4〜6か月は NCSC の数字です。AISI 自身が7月に[公表した分析](https://www.aisi.gov.uk/blog/how-far-behind-the-frontier-are-leading-open-weight-models-on-cyber)は、4〜7か月です。

NCSC の勧めは、インターネットに面した部分、レガシーの扱い、広い範囲の強い基礎の3つの重点で書かれています。インターネットからのアクセスが要らないなら外すこと、残す必要があるものは脆弱性を日単位ではなく時間単位で直すこと、スキャン・パッチ・監視を効果的にできないインターネットに面したシステムは置き換えるかオフラインにし、それまでは侵害されているかもしれない前提で扱うこと、分割・制限されたアクセス・強い認証・慎重に管理した権限で被害を減らせること、パスキーを使い、使えない場所は多要素認証にすることです。

動画の訂正はありません。

## まとめ

5本を速さの話としてくくったのは書き手の考察で、確認の項目は、各節の一次ソースの記述の範囲で拾いました。

- カーネル: `uname -r` で版を確かめる。NoisyTCP の修正版は 6.12.117、6.18.63、7.3.4 などで、配布元のカーネルは版の番号だけでなく、配布元の CVE-2026-99288 の告知（Debian、Red Hat、Ubuntu）で確かめる。暫定策は oss-security の説明どおり、副作用つきで。
- ty: Astral の数字は Astral の測定。乗り換えるなら、手元のプロジェクトで今のチェッカーと結果を比べる（書き手の考えです）。
- Arch: 新しく入れるなら、ISO の収録版とリポジトリの版を分けて見る。DKMS のモジュールを使っているなら、カーネルの更新後の pacman の出力を確かめる（ArchWiki）。
- agent-framework: 1.26.1 または 1.26.2 を入れた環境は、JFrog、OX、Elastic、Orca の報告にある手順で確認する。認証情報の更新、イメージの再ビルド、キャッシュの除去が含まれる。入れ直しのハッシュ指定は OX と Orca の勧め、予防の新版の採用の遅延は Elastic の勧め。
- AISI と NCSC: NCSC の枠で、不要なインターネットへの公開を外す、外に向いた部分の修正を時間単位で行う、スキャン・パッチ・監視を効果的にできない外向きのシステムは置き換えるかオフラインにする、パスキーと多要素認証を使う。自分の運用が追いついているかの判断は、結果の条件を踏まえて各自で。

## 参考リンク

- [11月17日の記事（NoisyTCP）](https://blog.fuga.jp/posts/2026-11-17-linux-oss-trend/)
- [oss-security: NoisyTCP](https://www.openwall.com/lists/oss-security/2026/11/15/2)
- [NoisyTCP の README](https://github.com/V4bel/NoisyTCP)
- [CVE レコード: CVE-2026-99288](https://www.cve.org/CVERecord?id=CVE-2026-99288)
- [Red Hat: CVE-2026-99288](https://access.redhat.com/security/cve/cve-2026-99288)
- [Debian セキュリティトラッカー: CVE-2026-99288](https://security-tracker.debian.org/tracker/CVE-2026-99288)
- [Astral: ty 1.0](https://astral.sh/blog/ty-1.0)
- [OpenAI: Astral の買収の発表](https://openai.com/index/openai-to-acquire-astral/)
- [Arch Linux 2026.12.01 のリリースページ](https://archlinux.org/releng/releases/2026.12.01/)
- [ArchWiki: Dynamic Kernel Module Support](https://wiki.archlinux.org/title/Dynamic_Kernel_Module_Support)
- [JFrog: agent-framework の不正な版](https://research.jfrog.com/post/agent-framework-hijack/)
- [OX Security: agent-framework の不正な版](https://www.ox.security/blog/breaking-hijacked-releases-of-microsofts-official-agent-framework-steals-azure-and-ci-credentials/)
- [Elastic Security Labs: agent-framework](https://www.elastic.co/security-labs/threat-command/we-caught-the-agent-framework-pypi-compromise-six-minutes-after-it-published)
- [AISI: Zero Energy の評価](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)
- [NCSC: AI の攻撃能力への対応](https://www.ncsc.gov.uk/blogs/major-step-change-in-ais-offensive-cyber-capability-demands-response)
- [OpenAI: 8月7日の投稿](https://openai.com/index/responding-next-frontier-critical-cyber-capabilities/)

（2026/12/03 Linux・OSSトレンド）
