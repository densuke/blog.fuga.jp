---
title: "HivePro の観測、PoC 取得の46秒後に vCenter へ攻撃（2026/12/17 Linux・OSSトレンド）"
date: 2026-12-17T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "CISA KEV", "VMware", "vCenter", "Linux カーネル", "BPF", "Python", "暗号", "楕円曲線", "権限昇格", "shadow-utils"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

46秒。セキュリティベンダーの HivePro が観測した1件で、攻撃者が公開済みの PoC（概念実証のコード）を取得してから実行するまでにかかった時間です。この脆弱性は VMware vCenter Server の CVE-2026-123903 で、CISA の KEV への追加は2026年12月15日（火）、連邦機関の対応期限は12月18日（金）です。

2026年12月17日（木）の動画は、「認証失敗なのに管理者!? vCenterの穴と 表示名からのroot奪取 失敗のあとに何が残る? 2026年12月17日(木)」という題で5本を取り上げました。テーマは、失敗のあとに何が残るかです。このテーマでくくれるのは、1本目（認証エラーのあとに身元が残る）、2本目（打ち切りのあとの後始末）、5本目（名前のはずの文字列がオプションとして読まれる）の3本です。3本目の Python の `??` と4本目のプレプリントは、このテーマとは別の話です。3本をテーマで結ぶのは書き手の考察で、各節では一次ソースの記述に戻ります。

確認時点は2026年12月17日（日本時間）で、動画は12月16日 21:23 UTC（日本時間 12月17日 6:23）に公開されました。一次ソースと食い違った発言の訂正は、2本目、4本目、5本目の節の末尾にまとめています。1本目と3本目に訂正はありません。

{{< youtube "5GBG_i5rwwk" >}}

## 1. VMware vCenter Server の認証バイパス CVE-2026-123903

Broadcom は2026年11月24日（火）に、[VMSA-2026-0011](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626)で、vCenter Server の VMware Directory Service（vmdir）に認証バイパスの脆弱性があると公表しました。ネットワークから到達できる攻撃者が、認証を迂回して不正にアクセスできる、というのが Broadcom の書き方です。CVSS は 3.1 で 9.8 です。採点は Broadcom で、[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123903)では Secondary の扱いです。NVD 自身の採点は、確認時点ではありません。

- 修正版: 8.0 系は 8.0 U3m、9.0 系は 9.0.2.0300、9.1 系は 9.1.2、VCF 5.x は 5.2.5 です。7.0 系は表に修正版がなく、延長サポートの契約があれば Broadcom のサポートに連絡する扱いです。
- 回避策と Quick Patch: Broadcom の公表では、ワークアラウンドは「None」です。[Questions & Answers](https://github.com/vmware/vcf-security-and-compliance-guidelines/blob/main/security-advisories/vmsa-2026-0011/README.md)は、この更新は vCenter Quick Patch の対象外で、Quick Patch は VCF 9.1 で導入された、と書いています。
- 別の脆弱性: 11月23日の記事で扱った CVE-2026-123890 とは別です。Broadcom は「新しい別の問題」と説明しています。VMSA-2026-0009 で 8.0 U3m を適用済みなら、8.0 系は再度の更新が不要とも書いています。
- 影響の範囲: [CISA の KEV カタログ](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-123903)は、特権のあるディレクトリ操作ができ、管理者アカウントの作成や SSO の機微情報へのアクセスにつながりうる、と書きます。ここでいう管理者は SSO のディレクトリ（vmdir）の管理者で、vCenter 全体の root ではありません。
- 仕組みの説明: 認証に失敗したあとも、名乗った管理者の身元が同じ接続に残る、というのは [HivePro](https://www.hivepro.com/threat-advisory/ai-driven-actor-hijacks-vcenter-sso-via-cve-2026-123903) と [Lupovis](https://www.lupovis.io/blog/vcenter-cve-2026-123903-exploitation-before-kev) の分析です。Broadcom、NVD、CISA にはこの説明はありません。手順は書きません。
- 観測（HivePro）: アジア太平洋の vCenter Server 8.0.0 のアプライアンス1台で、2026年11月29日に PoC を取得してから46秒後に実行し、69秒以内に管理者アカウントの作成、ディレクトリのダンプ、SAML の署名用の秘密鍵の抽出まで進んだ、と HivePro は書きます。これは1件の観測です。署名鍵を使った偽造の計画は下書きの段階までで、偽造は確認されていない、とも書いています。
- 観測（Lupovis）: Lupovis のセンサーでは、11月27日（金）00:11 UTC に、この脆弱性を狙ったはじめての試行を記録しました。KEV への追加の18日前で、12月10日までに13の送信元から23回です。広範なスキャンから始まったわけではない、と Lupovis は書いています。
- KEV: 追加は12月15日、期限は12月18日です。期限は連邦機関向けのものです。
- 侵害が疑われるとき: 署名証明書と秘密鍵の入れ替え、ESXi の root パスワードなど認証情報のリセット、不審な管理者アカウントの確認は、HivePro の勧告です。パッチを当てても、仕込まれたアカウントは消えない、と HivePro は書きます。Broadcom の指示ではありません。

動画の訂正はありません。

## 2. Linux BPF の実行途中の打ち切り（cancellation）のパッチシリーズ

2026年12月1日（火）に、Kumar Kartikeya Dwivedi 氏が「[PATCH bpf-next v1 00/73] Cancellations」を投稿しました（[カバーレター](https://lwn.net/ml/all/cover.1796099737.git.memxor@gmail.com/)。UTC 04:38、日本時間 12月1日 13:38）。73本のパッチで、88ファイル、12,435行の追加と2,573行の削除です。shortlog では、73本のうち21本の作者が BPF のメンテナの Alexei Starovoitov 氏、52本が投稿者の Kumar 氏です。これはパッチシリーズという提案で、メインラインに入ったものではありません。

- 現状: カバーレターは、ループが割り当てられた時間を超える、再帰が深くなりすぎる、アリーナへのアクセスで障害が起きる、`bpf_throw()` を呼ぶ、という例を挙げ、"Today, every case is handled differently." と書きます。アリーナの読み込みで障害が起きるとゼロを読んで続行し、`bpf_throw()` はプログラムが何かを保持している間は拒否され、再帰の検査は実行を止めません。
- 新しい仕組み: 検証器が、打ち切りが起こりうる地点ごとに、ランディングパッドを出します。パッドは、そのフレームが保持する RCU とプリエンプションの区間、ロックと irq フラグ、参照、イテレータ、dynptr を解放して抜けます。フレームは1つずつ巻き戻され、スタック全体をたどる処理はありません。
- 戻り値: プログラムの種類ごとに決まります。例は、tc の `TC_ACT_SHOT` と、errno を返す LSM フックの `-EPERM` です。この2つは例で、全種別が同じ向きに倒れるわけではありません。コミットメッセージの表には、「その他の種別は 0」とあります。
- sched_ext: 打ち切られたプログラムを、スケジューラのエラーとして扱います（パッチ69〜73）。
- 制約: この方法で打ち切られるのは、CAP_PERFMON で読み込まれたプログラムだけです。ランディングパッドが投機実行に対して強化されていないためで、対象は x86-64 と arm64 だけです。これまで読み込めたプログラムが拒否される場合があります。BPF の CI のボット（bot+bpf-ci）が、投稿日のうちにパッチ21で指摘しています。
- 取り込み: 2026年12月2日（水）に、73本のうち64本（1〜58、60、69〜73）が bpf-next に取り込まれました。マージコミットは13:23 UTC（日本時間 22:23）です。見送られたのは59と61〜68の9本です。Alexei 氏は、Rust のパッドを実行するのに2300行かかり、後始末のパッドが2回検証されて Rust のプログラムに負担が出ることを挙げ、"We can reconsider implementation and do a follow up." と書いています。実装の大きさと検証の負担が理由で、あとから出し直す可能性が残っています。メインラインへの取り込みの時期や版は、一次に書かれていません。

詳しくは [bpf-next のマージコミット](https://git.kernel.org/pub/scm/linux/kernel/git/bpf/bpf-next.git/commit/?id=c846c98451b96c2e3f0e7f792f7b3424b3b03479)と、失敗値の表を載せた[コミット](https://git.kernel.org/pub/scm/linux/kernel/git/bpf/bpf-next.git/commit/?id=a0f4d313b517)を見てください。

動画の訂正です。

- 動画では、台本166〜167行目（パネル167行目を含む）で、影響が大きいのは Cilium や BPFtrace のような可観測性ツールやセキュリティツールを作る人だと話しました。パッチシリーズとメンテナの返信が名指ししているのは、sched_ext と tcp_congestion_ops などです。Cilium と BPFtrace への影響は、一次に書かれていません。

## 3. Python 3.16.0a3 に入った `??` 演算子（PEP 824）

2026年12月15日（火）に、[Python 3.16.0a3](https://www.python.org/downloads/release/python-3160a3/) が公開されました。python.org のリリースのページは、None 合体演算子 `??`（[PEP 824](https://peps.python.org/pep-0824/)）が alpha 3 で新たに入ったと紹介し、`value ?? fallback` は value が None のときだけ fallback を使う、と説明しています。

- `or` との違い: PEP の例では、`name or "unknown"` は空文字列を "unknown" に置き換えますが、`name ?? "unknown"` は空文字列を残します。`d.get(key) ?? make_default()` は、キーがないか値が None のときだけ `make_default()` を呼びます。在庫数のようにゼロに意味がある値で差が出る、というのは書き手の例です。
- 評価: 右側は左側が None のときだけ評価されます。`??` は左から順に見て、はじめに現れる None でない値を返します。優先順位は `or` より低く、条件式より高いです。`and` や `or` と混ぜるときは、括弧を付けるよう PEP が勧めています。
- 経緯: 提案者は Marc Mueller 氏で、スポンサーは Guido van Rossum 氏です。2015年9月18日に作られた [PEP 505](https://peps.python.org/pep-0505/)（Deferred）から、`??` だけを切り出した提案です。Steering Council は2026年11月24日に、`??=` を外す条件で承認しました。実装の PR #162548 は12月5日に、Guido 氏がマージしています。PEP 824 は確認時点で Final です。
- 既存のコード: これまで `??` は構文エラーだったので、既存のプログラムはそのまま動きます。
- 周辺のツール: 型チェッカーやフォーマッターには、対応が必要です。Ruff には対応を求める [Issue #31586](https://github.com/astral-sh/ruff/issues/31586) が12月7日に立てられ、確認時点では open です。IPython では `??` がヘルプ表示の記法で、[PR #15508](https://github.com/ipython/ipython/pull/15508) が open（未マージ）です。CPython のトークナイザが `??` を1つのトークンとして認識するようになり、テストが失敗する、と説明されています。
- 正式リリース: 3.16.0 は2027年10月5日の予定です（[PEP 826](https://peps.python.org/pep-0826/)）。アルファ版はテスト用で、本番での利用は勧められない、と python.org は書きます。

動画の訂正はありません。

## 4. ECDLP を L[1/2] で解くと主張する、AI 生成のプレプリント

清華大学の Kaiyi Zhang 氏の名前で、「Elliptic Curve Discrete Logarithms in L[1/2] Time」というプレプリントが、12月15日から16日にかけて GitHub のリポジトリと Hexagon に公開されました。一般の楕円曲線の離散対数問題（ECDLP）を、時間 L_q[1/2, √12] で解くという主張です。査読前で、ECDLP が解けた、楕円曲線暗号が破られた、という話ではありません。

- 来歴: [著者の README](https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026)は、"This preprint is primarily AI-generated." と書きます。別の文として、"OpenAI Codex contributed substantially to the algorithm design, mathematical arguments, formalization, experiments and writing." とあります。さらに、"As of this version, no part has been both checked and understood by a human." と書き、独立したレビューを歓迎する、としています。
- 著者自身の留保: README は、時間の見積もりはすべて漸近的なものだと書きます。論文の導入は、"Neither time bound predicts a practical crossover." と書いています。論文の式に256ビットの曲線の値を当てはめると、o(1) を無視した書き手の概算で約2の151.5乗です。今の汎用の方法の約2の128乗より大きくなります。
- 形式検証: Lean による全体の証明が付くのは、定数を特定しない定理 1.1 のほうです。定理 1.2（√12）は数学的な証明で、通しの Lean 検証はありません。補足の Lean ファイルは、明示した仮定のもとで一部を確かめます。
- 別の研究: 同じ時期の [ePrint 2026/3187](https://eprint.iacr.org/2026/3187) も、素体上の楕円曲線で準指数時間のアルゴリズムを主張します。ただし著者自身が、今使われている曲線の大きさでは、Pollard の rho 法との交差点がはるか先だと書いています。
- 暗号ライブラリ: 確認時点で、[OpenSSL の脆弱性一覧](https://openssl-library.org/news/vulnerabilities/)（最新の公表は2026年12月1日）にも、libsodium の公開されたセキュリティアドバイザリにも、このプレプリントに関する項目はありません。
- 反応: 暗号の専門家による公式な反応は、確認時点で見つけられていません。

ポスト量子暗号への移行計画を見直すきっかけにする、というのは書き手の考えで、著者や標準化機関の勧告ではありません。

動画の訂正です。

- 動画では、台本289〜291行目（パネル291行目を含む）で、解説記事の試算では論文の定数のままだと約2の128乗の今の方法より遅くなる、と話しました。その試算は解説記事には書かれていません。論文の式に256ビットの曲線の値を当てはめた概算で、論文自身は "Neither time bound predicts a practical crossover." と書いています。論文の定数のままでは今の方法より速くならない、という結論は変わりません。

## 5. shadow-utils と AccountsService のローカル権限昇格 CVE-2026-150246

2026年12月15日（火）に、shadow-utils のメンテナの Alejandro Colomar 氏が [oss-security](https://www.openwall.com/lists/oss-security/2026/12/15/1) に投稿し、CVE-2026-150246 の修正版を告知しました（13:23 +0100。日本時間 21:23）。ローカルの権限昇格です。[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150246) によると、特権のあるプロセスが usermod の引数として渡す文字列（AccountsService が保存する利用者の表示名など）を、ローカルの攻撃者が制御できる場合に問題になります。シンボリックリンクの競合と組み合わせると、システムのパスワードファイルを上書きして root 権限を得られます。NVD は、usermod が通常のオプションを解析する前に、コマンドライン全体から `--prefix` を探すと説明しています。

- 深刻度: CVSS 3.1 で 8.8、採点は Red Hat（CNA）の暫定の値です。S:C（スコープ変更）を含みますが、理由は一次に書かれていません。NVD は確認時点で未評価（Awaiting Analysis）です。NVD のレコードの公開は12月15日 18:17 UTC（日本時間 12月16日 3:17）です。
- PoC: 公開されています。メンテナの事前連絡の転送に、公開されたエクスプロイトがあるとの記述があります。所在や手順は書きません。
- 「数十年前」: メンテナは告知で、このバグは "decades old" で、手元の shadow-utils は脆弱だと考えてよい、と書いています。ただし、同じメンテナが出した[修正のプルリクエスト #1841](https://github.com/shadow-maint/shadow/pull/1841)が原因として挙げる変更は、2011年（--root）と2017年（--prefix）のものです。
- 影響: 報告者が検証した環境は、Ubuntu 26.04、Kali 2026.3、Debian 13（GNOME）、Mint 22.3 です。影響するディストリの一覧ではなく、試した環境です。[Red Hat](https://access.redhat.com/security/cve/CVE-2026-150246)は、AccountsService を同梱する製品が対象で、デーモンが動いていないシステムは、権限のない利用者には悪用できないと書きます。[Ubuntu](https://ubuntu.com/security/CVE-2026-150246)のページは、22.04 LTS 以前は影響なしとし、24.04 LTS、26.04 LTS、26.10 が確認時点で修正待ち（Vulnerable）です。
- 修正版: shadow-utils は 4.20.5 と 4.19.5 が tarball で、4.18.1、4.17.5、4.16.1、4.15.4、4.14.9、4.13.1 は署名付きタグです。Debian は、13 が [DSA-6714-1](https://www.debian.org/security/2026/dsa-6714)（1:4.17.5-0+deb13u1）、12 が DLA-4990-1（1:4.13.1+dfsg1-0+deb12u1）で更新済みです。
- 回避策: メンテナは、利用者が適用できる緩和策を知らないと書き、AccountsService を使っているなら直ちに更新するよう勧めています。使っていなくても、近いうちの更新を検討するよう書いています。

共有の端末のように複数の人がログインする環境は、特に急ぐべきだ、というのは書き手の考えです。

動画の訂正です。

- 動画では、台本387行目で、AccountsService 側でも対応の issue が開かれていると話しました。[AccountsService の issue #157](https://gitlab.freedesktop.org/accountsservice/accountsservice/-/work_items/157) は、報告者が12月6日に立てた公開の報告で、12月15日に closed になっています（確認時点。閉じた理由は確かめられていません）。メンテナは、AccountsService のコードは正しく見えると書いています。

## まとめ

実務で確かめる点を、一次ソースの範囲で挙げます。

- vCenter: 修正版（8.0 U3m、9.0.2.0300、9.1.2。7.0 系は延長サポートの契約が前提）への更新を確かめます。Quick Patch では直りません（[VMSA-2026-0011](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626)）。KEV の期限は12月18日です。侵害が疑われる場合の確認は HivePro の勧告にあるので、[HivePro のアドバイザリ](https://www.hivepro.com/threat-advisory/ai-driven-actor-hijacks-vcenter-sso-via-cve-2026-123903)を読みます。
- shadow-utils: ディストリのパッケージを更新します。accounts-daemon が動いているかの確認は、Red Hat の記述を手がかりにします（[Red Hat](https://access.redhat.com/security/cve/CVE-2026-150246)）。Ubuntu は確認時点で修正待ちなので、[Ubuntu のページ](https://ubuntu.com/security/CVE-2026-150246)で最新の状況を見ます。
- Python 3.16: アルファ版は、本番には使いません（[python.org](https://www.python.org/downloads/release/python-3160a3/)）。Ruff などの対応は、Issue で確かめます。
- BPF: bpf-next への取り込みまでの話で、メインラインは未取り込みです。動向は[カバーレター](https://lwn.net/ml/all/cover.1796099737.git.memxor@gmail.com/)から追います。
- ECDLP のプレプリント: 査読前の主張として扱います。OpenSSL の[脆弱性一覧](https://openssl-library.org/news/vulnerabilities/)の更新を、必要に応じて見ます。

## 参考リンク

- [Broadcom: VMSA-2026-0011](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626)
- [CISA: KEV カタログ（CVE-2026-123903）](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-123903)
- [カバーレター: [PATCH bpf-next v1 00/73] Cancellations](https://lwn.net/ml/all/cover.1796099737.git.memxor@gmail.com/)
- [PEP 824: None-coalescing operators](https://peps.python.org/pep-0824/)
- [著者の README: Elliptic Curve Discrete Logarithms in L[1/2] Time](https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026)
- [oss-security: shadow-utils の告知](https://www.openwall.com/lists/oss-security/2026/12/15/1)

（2026/12/17 Linux・OSSトレンド）
