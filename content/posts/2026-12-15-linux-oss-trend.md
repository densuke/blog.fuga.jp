---
title: "Vite への攻撃、7時間未満で3版。狙いは AI ツールの認証情報（2026/12/15 Linux・OSSトレンド）"
date: 2026-12-15T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "Vite", "Rust", "Linux カーネル", "Apple Silicon", "Asahi Linux", "Canonical", "ドキュメント", "AIコーディング"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

2026年12月15日（火）の動画は、数時間で作り替えられる攻撃と、何年も決まらない言語への提案を並べ、その「速さの差」をテーマにしました。このうち一次ソースで裏づけが取れたのは2つです。Lupovis が観測した攻撃者が Vite を狙うペイロードを7時間未満で3版出したこと（5本目）と、jyn 氏の集計で Rust の提案の多くが年単位で決定を待っていること（3本目）です。動画の題は「M4 MacでLinuxゲーム! Gravity、7.4、Rust分散化 速さの差は何を変える? 2026年12月15日(火)」です。

残る Gravity Linux、Linux 7.4-rc7、Canonical を去る Daniele Procida 氏の3本も速さという軸で読めますが、それは書き手の考察です。各節では一次ソースの言葉に戻ります。数値と日付は一次ソースで確かめたものに限り、確認時点は2026年12月15日（日本時間）です。一次ソースと合わなかった動画の発言は、1〜3本目の各節の末尾で訂正しています。動画の公開は2026年12月14日 20:32 UTC（日本時間 12月15日 5:32）です。

{{< youtube "gCqm_1aAbHs" >}}

## 1. Gravity Linux が M4 世代の Mac 向けに Alpha を出した

[Gravity Linux の公式ブログ](https://gravitylinux.org/blog/m4-release/)（日付表記は2026年12月13日）によると、M4 世代の Mac と MacBook Neo 向けの Alpha が出ました。Fedora の remix で、GPU ドライバーに Vulkan 1.4 と Direct3D 12 の対応を加え、Windows 用の AAA ゲームが動くとしています。Linux は macOS の上ではなく、Mac のハードウェア上で動きます。

- 翻訳の4層: OS（Wine）、グラフィックス API（DXVK と vkd3d-proton）、CPU アーキテクチャ（[FEX](https://github.com/FEX-Emu/FEX)）、ページサイズ（4 KB から 16 KB へ。P3S）の4つの変換が要り、多くは他のプロジェクトが済ませている、とブログは書きます。
- GPU ドライバー: カーネル側を全面的に書き直し、最初に出したドライバーと比べて2倍を超える性能を見たとあります。何の性能か、どう測ったかは書かれていません。
- ゲームの速度: M4 Mac mini の 1080p で Elden Ring がおおむね 40〜45fps で動く、という Gravity 側の試験の結果です。画質設定は書かれていません。
- 音: beatdropd は macOS のオーディオの仕組みを解析して作ったユーザー空間のデーモンで、ブログは DSP パイプラインと fail-closed の安全モデルを備えると説明します。スピーカーは損傷の恐れがある機器の代表例です（[Gravity のドキュメント](https://gravitylinux.org/docs/installer-safety/)）。
- 動作確認: コアチームが確認したのは 16 インチ M4 Max MacBook Pro、13 インチ M4 MacBook Air、M4 Mac mini、MacBook Neo で、コミュニティが確認したのは 15 インチ M4 MacBook Air と M4 Pro Mac mini で、ほかは未確認です。
- 既知の制限: 指紋センサーは動かず、HDR は不安定なことがあり、消費電力は macOS よりわずかに高いとあります。
- M5: 解析は終わり、13 インチ M5 MacBook Air 向けの Alpha は macOS 27.3 の公開後に出るはずで、1週間以内の可能性もある、という Gravity の見込みです。M5 Pro と Max は実機がなく対応できないとあります。資金は、1万ドルほどあれば M4・M5・M6 世代の機種に良い体験を提供できると「信じている」と書いています。

「Vulkan 1.4 対応」はブログの言葉で、適合の認定を受けたという意味ではありません。確認時点で、[Khronos の適合製品リスト](https://www.khronos.org/conformance/adopters/conformant-products/vulkan)に Gravity は見当たりませんでした。インストールは[公式サイト](https://gravitylinux.org/)の案内を見てください。コマンドはここに載せません。

Gravity の[About](https://gravitylinux.org/about/)は、LLM の利用をめぐる方針の違いから Asahi Linux からフォークしたと書いています。Asahi 側の[方針](https://asahilinux.org/llm-policy/)は、Asahi Linux への重要な貢献に生成 AI のツールを使うことを広く禁じる（broadly forbid）もので、運用は状況により変わりうると添えています。なお Asahi Linux は2026年9月の[ブログ](https://asahilinux.org/2026/09/m2-episode-1/)で M3 への対応を報告し、GPU と DCP の全面的な対応は残っていると書いています。

LLM について、ブログは2つのことを書いています。自分たちの技術力と最近の LLM で GPU を徹底的に理解し、性能のボトルネックを取り除けたという記述と、LLM でアップストリームに出せる質のコードを書く進歩が最近あったという記述です。全部を上流に入れるのが中心的な目標だが、まだ届いていないとも認めています。About は、それが持続できるプロジェクトにする現実的な方法だとしています。LLM が開発の速さにどう効いたかは、ブログからは分かりません。

動画の訂正です。

- 動画では、台本17行目で題の紹介として「Gravity登場」と話しました。Gravity Linux の発表は2026年9月5日で、M4 Mac mini 向けの Early Alpha は9月18日に出ています。12月13日のブログは新規の登場ではなく、その後のリリースの報告です。
- 動画では、台本84〜87行目（パネル86行目を含む）と、まとめの399行目で、LLM を使ったことを M5 の解析が速かった理由として話しました。ブログの「LLM と自分たちの技術力で GPU を理解した」は、性能のボトルネックを取り除いた文脈の記述で、M5 の解析の速さの理由としては書かれていません。

## 2. Linux 7.4-rc7 と、AI ツールの指摘とみられる修正

Linus Torvalds 氏は、米国太平洋時間2026年12月13日（日）14:29（日本時間 12月14日（月）7:29）に Linux 7.4-rc7 を公開しました。告知メールは [LWN に掲載](https://lwn.net/Articles/1113255/)されています。

- 大きさ: 特に驚くものはなく、大きな rc7 であることも全く驚きではない、と書いています。rc6 の[告知](https://lwn.net/ml/all/gmail-patch-mxcgq4lc.y6dfpf5e8nx5@linux-foundation.org/)でも、過去の rc の大きさをなお大きく上回ると書いていました。
- 中身: 大半はドライバーで、ファイルシステム（smb と fuse）、コアカーネル、ネットワークが続きます。
- AI ツール: 各所の小さな修正は、大半が各種の AI ツールの指摘だろうと「思う」と書きます。統計は取っていないので話半分に（take that with a grain of salt）と添え、小さなエッジケースで、しばしば初期化と後片付けの順序にからむものだとしています。
- 休暇: この季節は LLM のノイズは無視して消してよい、と書きます。続けて、次のマージウィンドウに向けた準備が間に合わなければ認めて手放すこと、休暇の前にできなかったことは休暇中にもやるべきではない、と書いています。
- 安定版の時期: rc7 の告知は、まだ予定どおりだ（still on track）と書くだけで、日付は示していません。rc6 では、順調ならクリスマスの直前に出ると書いていました。
- Binder: Android の Binder の C 版ドライバーは 7.4 で削除され、Rust 版だけになりました（[LWN](https://lwn.net/Articles/1102739/)）。rc7 の変更履歴にも rust_binder の修正が9件あります。
- 開発統計: LWN は rc7 の時点で、この開発サイクルの貢献者は3,463人、うち1,037人が初めての貢献者だと伝えました。7.4 のマージウィンドウの non-merge changeset は18,591件で、LWN は記録を更新した（record-breaking）と書いています。
- 新機能: [KernelNewbies](https://kernelnewbies.org/Linux_7.4)によると、AMDGPU で HDMI 2.1 の FRL が既定で有効になります（対応ハードウェアで 4K 120Hz などの例）。io_uring は DMA-BUF とブロックデバイスの間のやり取りに対応しますが、今は NVMe だけです。close_range() は、100万個のファイルディスクリプターを閉じる測定で 484 ms から 337 ms になりました（カバーレターの測定を KernelNewbies が要約した値）。

動画の訂正です。

- 動画では、台本106行目（パネル107行目を含む）で「7.4の安定版は12月20日前後になりそう」と話しました。Torvalds 氏は rc7 の告知で日付を示していません。rc6 では、順調ならクリスマスの直前と書いています。
- 動画では、台本126〜128行目・158行目と、まとめの401行目で、休暇中のマージを控えるのはリリースを守るブレーキ、という趣旨で話しました。Torvalds 氏の言葉は、次のマージウィンドウに出すものを休暇の前に準備しておけ、という趣旨で、7.4 の安定版を守る話ではありません。

## 3. 「Rust needs to decentralize」と、決定を待つ提案

Rust に関わってきた jyn 氏は、2026年12月12日（土）にブログ記事「[Rust needs to decentralize](https://jyn.dev/rust-needs-to-decentralize/)」を公開しました。「What should Rust do about AI reimplementations?」という全4回の[シリーズ](https://jyn.dev/rust-llms-and-open-source-funding/)の最終回で、12月9日から12日まで1日1本が出ています。

- 主張: Rust は中央に集中しすぎている、と同氏は書きます。言語チーム（T-lang）の同じ5人に多くが通り、実験するだけでも承認が要り、多くが不安定なままの rustc_driver の中に閉じている、という趣旨です。rust-analyzer は、rustc_driver を迂回して第2のコンパイラのフロントエンドを書くことで作られた、とも書いています。
- 集計: 同氏の集計では、2023年に開かれた言語の RFC の半数近くが、3年を超えて決定を待っています。2025年に開かれた提案を365日後に測ると、T-lang は41件中30〜31件が決定待ちでした（73〜76%）。Python は33件中13〜15件（39〜45%）、Swift は54件中13件（24%）、Go は63件中3〜5件（5〜8%）です。数値は記事の図の説明文から読みました。同氏は、測った言語のどれよりも Rust は RFC の決定が遅いと書きます。
- 安定化の例: Rust 1.100.0 で、Never 型と Allocator API の中核部分が安定化されました（[公式告知](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/)）。同氏は、これらが長い年月を経て安定化された例に挙げます。年数は同氏と公式告知で食い違うので書きません。build-std、安定した ABI、C++ との相互運用、async drop などは、同氏の言葉でまだ大きな疑問符のままです。
- LLM が作った Rust コンパイラ: 同氏は知っている5つを挙げ、ほとんどはトイか概念実証で、借用チェックや async などが欠けていると書きます。今の rustc ほど多くの場合で健全（sound）なコンパイラを LLM が無人で作れるとは思わない、少なくとも今後3〜5年は、という同氏の予測です。
- 懸念と提案: 同氏が懸念するのは、審査に我慢できなくなった企業が上流から離れた開発に資金を回すことです。大企業のフォークでも、Rust プロジェクトから資金を奪わない限りは問題ないと書きます。言語そのもののフォークは望まないが、ツールチェーンのフォークは望む、というのが同氏個人の立場です。提案には、フォークの奨励、Niko Matsakis 氏が2020年に書いた「[Library-ification and analyzing Rust](https://smallcultfollowing.com/babysteps/blog/2020/04/09/libraryification/)」にあるコンパイラのライブラリ化、実行可能な仕様などが含まれます。

動画の訂正です。

- 動画では、台本213〜214行目（パネル214行目を含む）で、jyn 氏が Jane Street の OxCaml を具体例として挙げたと話しました。jyn 氏の本文に OxCaml や Jane Street の語はなく、リンク先の一つが OxCaml の紹介でした。Jane Street 自身は、OxCaml を fork ではなく「our branch of the compiler」と書いています。
- 動画では、台本199行目（パネル200行目を含む）で、LLM が作ったコンパイラは「どれもトイ実装」と話しました。原文は「Most of them are toys or proofs-of-concept」で、ほとんどがトイか概念実証です。

## 4. Canonical を去る Daniele Procida 氏と Diátaxis

Daniele Procida 氏は、日付表記が2026年12月13日（日）の記事「[Why I am leaving Canonical](https://vurt.org/articles/leaving-canonical/)」で、Canonical を去ると書きました。最終出社日は2026年12月31日（木）です。同氏は5年半前に director of engineering と head of documentation として入社しました。

- 2027年の計画: ナミビアでオープンソースソフトウェアを通じて変化を起こす、継続的で専念した取り組みを計画しているとあります。何ページにもわたり、数値で測れる目標を含む計画で、対象は学校、大学、スタートアップ、既存のソフトウェア企業、専門団体、政府機関です。退職の理由として明示した文ではなく、2027年の計画として書かれています。
- 現地との関わり: 運営を手伝ったり参加したりして、ナミビアに10回、ガーナとタンザニアに各2回、カメルーンにも行ったと書きます。
- ドキュメントチーム: 入社時は650人の会社に4人、今は1650人の会社に40人で、会社全体より数倍速く成長したと書きます。技術文書の担当者の募集は多く残っており、チームは今後も成長するとしています。
- 面接: Mark Shuttleworth 氏（CEO）との面接は2回で、1回目はほぼ1時間、会社のドキュメントの実践をどう変えるのがよいかで意見が合わなかったそうです。数日後に採用の連絡を受けて少し驚いたとあります。
- Canonical への見方: 全員に同じソフトウェアを、同じ品質と力、同じセキュリティとサプライチェーンの保証で提供するという Canonical の約束は揺らいでいない、と書きます。活動のあとは有償の仕事を探し直すことになり、Canonical に戻りたいが、1年で何が起きるか分からない、とも書いています。

Procida 氏は、ドキュメントの枠組み [Diátaxis](https://diataxis.fr/) の作者です。Diátaxis はドキュメントを、学習者の手を引くチュートリアル、基本を知る人が現実の目標や問題に取り組むためのハウツーガイド、正しく作業するための事実の技術的な記述であるリファレンス（公式は地図にたとえます）、背景と文脈を示してなぜそうなのかに答える解説、の4つに分けます。4つの境界が曖昧になることがドキュメントの多くの問題の中心にある、と[公式の入門](https://diataxis.fr/start-here/)は書いています。

[来歴のページ](https://diataxis.fr/colophon/)によると、考え方の初期の提示は同氏が Divio にいた2014〜2021年のもので、2021年には Software Sustainability Institute のフェローシップを受けて科学研究での応用を探りました。採用は数百のプロジェクトとあります。公式サイトには、Cloudflare の開発者向けドキュメントの再設計で Diátaxis が指針になったという Adam Schwartz 氏の推薦の言葉がありますが、採用先の一覧ではありません。

動画の訂正はありません。

## 5. Vite の CVE-2026-140097 の続報と、Lupovis の解析

12月14日の記事の続報です。[GitHub のアドバイザリ](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)によると、対象は開発サーバーを `--host` か `server.host` で明示的にネットワークへ公開している場合です。修正版は 6.4.6、7.3.8、8.1.7、8.2.5 以上（npm では 8.2.6）、8.3.7、vite-plus 1.5.1 で、4系と5系の修正版はアドバイザリに示されていません。

- 点数: GitHub（CNA）の CVSS 4.0 は 9.1（Critical）です。[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140097)は、確認時点（2026年12月15日）で状態が Analyzed になっており、NVD 自身が CVSS 3.1 の 9.8（Critical）を Primary として付け、GitHub の 9.1 は Secondary です。12月14日の記事の時点では、NVD は独自の採点をしておらず、状態は Received でした。
- KEV: CISA は米国時間の12月11日に KEV へ追加し、対応期限の2026年12月14日はすでに過ぎました。CISA の[告知](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog)が挙げる追加の理由は、悪用の証拠があることだけです。
- Unit 42: 前回扱った Palo Alto Networks の Unit 42 の[文書](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-10-in-the-wild-exploitation-of-CVE-2026-140097.txt)は、Rust 製のローダーがシェルコードをバッテリーの化学データの表に隠していたとも書いています。下の Lupovis の解析とは別の観測で、同じ攻撃者かどうかはどちらの文書にも書かれていません。

新しい中身は、Xavier Bellekens 氏による Lupovis の[解析](https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity)（日付表記は2026年12月13日）です。Lupovis は、観測した1つの攻撃者がペイロードを7時間未満で3版出したと書いています。初観測は12月12日の 15:41、19:14、22:34（いずれも UTC。日本時間では12月13日の 0:41、4:14、7:34）です。この速さは Lupovis が観測した攻撃者の話で、攻撃者一般には広げません。

- 裏口の性質: Lupovis によると、侵入後に開発サーバーの中へ裏口が作られます。その要求は Vite のミドルウェアを通らず、Vite 自身のログに出ません。手前にリバースプロキシがあれば、そちらのログには残りえます。終了のシグナルを無視するので Ctrl+C では止まらず、`kill -9` なら止まります。この部分はディスクに書かれず、開発サーバーを再起動すると消えます。
- 狙われたもの: Claude Code のログイン（macOS のキーチェーンにあるコピーを含む）、OpenAI Codex のトークン、Antigravity と Gemini CLI が持つ Google の OAuth トークンです。`.env` ファイル、AWS や Kubernetes の設定も読まれます。FOFA や Shodan などの検索サービスの設定も狙われ、Lupovis は、公開された開発サーバーを探すのに使えるものだと書いています。
- 規模: 20か国・39のネットワークの48アドレスを観測したとあります。

Lupovis が挙げる対応は、`kill -9` で止めて Vite を更新してから起動し直すこと、開発サーバーを二度とインターネットに公開せず localhost に束縛するか VPN や認証付きのプロキシの内側に置くこと、その開発機の SSH の秘密鍵を盗まれたものとして扱うことです。Claude Code はサインアウトして入り直し、Anthropic Console で API キーを無効化します。Codex は `codex logout` を実行し、OpenAI のアカウント側でも無効化します。Google は権限を取り消し、`.env` や設定ファイル、環境変数にあった鍵はすべて入れ替えます。アドバイザリに応急処置の項が無いことと、リバースプロキシ越しの構成の注意は、12月14日の記事のとおりです。

動画の訂正はありません。

## まとめ

実務で確かめる点を、一次ソースの範囲で挙げます。

- Vite: 版が第5節の修正版以降か、開発サーバーをネットワークへ公開していたかを確かめます（[アドバイザリ](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)）。公開していたなら、Lupovis が挙げる AI ツールの認証情報を入れ替えます（[Lupovis の解析](https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity)）。
- Linux 7.4: 安定版は未公開です。上げる前に、[KernelNewbies の 7.4 のページ](https://kernelnewbies.org/Linux_7.4)で、AMDGPU の HDMI 2.1 の既定有効化など、使っているドライバーに関わる変更を確かめます。
- Gravity Linux: Alpha です。試す前に、確認された機種と既知の制限を[ブログ](https://gravitylinux.org/blog/m4-release/)で確かめます。

## 参考リンク

- [Gravity Linux: M4 向けリリースのブログ](https://gravitylinux.org/blog/m4-release/)
- [LWN: Linux 7.4-rc7 の告知メール](https://lwn.net/Articles/1113255/)
- [KernelNewbies: Linux 7.4](https://kernelnewbies.org/Linux_7.4)
- [jyn: Rust needs to decentralize](https://jyn.dev/rust-needs-to-decentralize/)
- [Daniele Procida: Why I am leaving Canonical](https://vurt.org/articles/leaving-canonical/)
- [GitHub: Vite のセキュリティアドバイザリ GHSA-p4f5-76q4-ffq7](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)
- [Lupovis: Vite のバックドアの解析](https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity)

（2026/12/15 Linux・OSSトレンド）
