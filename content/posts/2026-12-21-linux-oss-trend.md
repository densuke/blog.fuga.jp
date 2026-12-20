---
title: "そのラベルは、どこまでを約束しているのか（2026/12/21 Linux・OSSトレンド）"
date: 2026-12-21T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "CISA KEV", "Mitel", "ライセンス", "形式検証", "Linux カーネル", "TypeScript"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

CVSS の 10.0、MIT という名前、「証明済み」、stable。ソフトウェアの世界には、こうしたラベルがいくつもあります。それぞれのラベルは、実際にはどこまでを約束しているのでしょうか。

2026年12月21日（月）の動画は、「壊れた先に公式の入り口ができた! TypeScriptに10年越しのプラグイン、Linux 5系統の同日更新 約束の範囲を知れば怖くない 2026年12月21日(月)」という題で5本を取り上げました。テーマは、ラベルが約束している範囲を確かめることです。このテーマでくくれるのは、1本目（CVSS の最大値と KEV）、2本目（MIT という名前）、3本目（証明済み）、4本目（stable の約束の範囲）の4本です。5本目の TypeScript は、動画の締めくくりで、大きな移行のあとに TypeScript 自身に新しい仕組みが加わった例として扱っており、このテーマではくくりません。4本をテーマで結ぶのは書き手の考察で、各節では一次ソースの記述に戻ります。

確認時点は2026年12月21日（日本時間）で、動画は12月20日 21:41 UTC（日本時間 12月21日 6:41）に公開されました。一次ソースと食い違った発言の訂正は、1本目、3本目、4本目の節の末尾にまとめています。2本目と5本目に訂正はありません。

{{< youtube "xZLidkps4TI" >}}

## 1. Mitel MiCollab の悪用確認8件と KEV

Mitel は [MISA-2026-0015](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) で、MiCollab と MiVoice Business Solution Virtual Instance（MiVB SVI）の MiCollab Client Service 部分の脆弱性を扱っています。CVE は15件で、内訳は AWV（Audio, Web and Video Conferencing）が8件、NuPoint Unified Messaging が6件、MiCollab Client Service が1件です。アドバイザリは2026年12月2日（水）の初版（Revision 1.0）から、12月10日（木）の第2版、12月17日（木）の第3版へと改訂されています。

- 悪用: 第3版は、悪用を確認した8件の CVE を名指しします。残りの7件について、Mitel は悪用を確認していないと書いています。12月2日の初版は、すでに脆弱性が悪用されていると書き、設定の案内とハードニングスクリプトを示していました。このとき修正版は開発中で、CVE 番号も CVSS もありませんでした。初版は [Internet Archive の保存](https://web.archive.org/web/20261204085718/https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015)で読めます。
- KEV: CISA は[米国時間12月18日に KEV へ追加](https://www.cisa.gov/news-events/alerts/2026/12/18/cisa-adds-10-known-exploited-vulnerabilities-catalog)しました。カタログの公開は 19:46 UTC で、日本時間では12月19日の早朝です。対応期限は8件とも米国の日付で12月21日（月）で、BOD 26-04 の対象は連邦文民行政機関（FCEB）です。8件のうち7件は、対応に加えてフォレンジックのトリアージも求められます。トリアージが求められないのは CVE-2026-146879 です。[BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) は BOD 22-01 に代わる指令で、トリアージは、システムが侵害されているかを評価することと定義されています。
- CVE-2026-146879: AWV に埋め込まれたサービスアカウントの認証情報（ハードコード認証情報）の問題です。Mitel の説明では、認証なしの攻撃者が会議の作成・予約と会議のメタデータへのアクセスをできる可能性があります。CVSS 3.1 で 6.5（Medium）で、採点は Mitel です。[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146879) も同じ値を載せていますが、NVD 自身の採点は確認時点でありません。
- CVE-2026-146888: AWV のコマンドインジェクションです。認証なしで、有効な会議の識別子を事前に知っている攻撃者が、任意のコマンドを実行できる可能性があります。CVSS 3.1 で 9.0（Critical）で、採点は Mitel です。攻撃の複雑さは High で、KEV に入っています。
- 組み合わせ: Mitel は、これらの脆弱性を組み合わせると影響が大きく増える可能性があると書きます。順序や手順は書いていません。
- KEV 外の7件: KEV に追加されなかった7件のうち、NuPoint の CVE-2026-155121 と CVE-2026-155120 は、認証なしで、CVSS 3.1 で 10.0（Critical、採点は Mitel）です。どちらも KEV にありません。KEV の基準は、CVSS の高さではなく、[悪用の確かな証拠と明確な対処の存在](https://www.cisa.gov/known-exploited-vulnerabilities)です。CVSS と KEV は、測っているものが違います。
- 修正版: MiCollab は 10.3（10.3.0.18）以前が対象で、10.3 HF1（10.3.0.105）以降が修正版です。MiVB SVI は R2.1.0.9-5 以前が対象で、R2.1.0.9-6 以降が修正版です。15件とも同じ修正版で直ります。10.3 HF1 には、11月27日の記事で扱った MISA-2026-0012 の修正も含まれます。
- 緩和策: Mitel はハードニングスクリプトを案内しています。MiCollab の機能に影響する（service impacting）と書かれています。スクリプトの中身は Mitel のサポート記事にあり、確認できていません。
- サポート終了の製品: アドバイザリは "Products which have reached End of Support status are not considered." と書きます。考慮されていないことと、影響がないことは別です。

動画の訂正です。

- 動画では、台本41〜42行目（パネル42行目を含む）で、Mitel が12月17日に出したアドバイザリの改訂で、悪用が確認されたと公式に認めたと話しました。また54〜55行目と57行目で、12月2日の初回の告知は、重大な脆弱性があるので更新を、という内容だけで、更新だけが促されていたと話しました。悪用は、12月2日の初版から公式に書かれていました。初版が案内していたのは更新ではなく緩和策で、更新（セキュリティアップデート）は開発中と書かれていました。12月17日の第3版が加えたのは、悪用を確認した8件の CVE の名指しと、各 CVE の説明、CVSS などです。「CVE 番号も詳細も出ていなかった」という説明は、初版について正しいものです。

## 2. MIT + NO CLAUDE License（MITNC-1.0）

GitHub の組織 the-shop が、[the-shop/mitnc](https://github.com/the-shop/mitnc) で公開したライセンスです。正式名称は MIT + NO CLAUDE License で、略称は MITNC-1.0、SPDX の識別子は LicenseRef-MITNC-1.0 です。リポジトリの作成は2026年12月19日（土）13:24 UTC（日本時間 12月19日 22:24）です。この節は、LICENSE と README の記述の範囲で書きます。法的に有効か、執行できるかの評価は、一次ソースにないので書きません。

- 構造: [LICENSE](https://github.com/the-shop/mitnc/blob/main/LICENSE) は MIT に準じた許諾を与えたうえで、除外対象者（Excluded Party）には、著作権・特許などによるあらゆる許諾や権利を与えないと定めます。README は、Anthropic, PBC を除くすべての人に MIT に準じた条件を与える、という説明です。Section 1 は、再配布や派生物（学習済みの重み、データセット、ベンチマークを含む）にも Section 2 を引き継ぐことを求めます。
- 除外対象者: 3つの類型があります。Anthropic, PBC とその関連会社（議決権の50%を超える所有、または経営や方針を指示する直接の力による支配。支配する側、される側、共通の支配下にある側を含みます）、Anthropic またはその関連会社のために動く役員・従業員・契約者・代理人、Anthropic またはその関連会社が所有・運営・管理するクローラー、学習パイプライン、モデル、製品などです。3つ目は、Claude や Claude Code などを名指しし、Anthropic の利益のために動作する範囲で、という限定が付きます。
- 留保される行為: 除外対象者に対して、アクセス、複製、クローリング、学習、蒸留、評価、ベンチマークなどのあらゆる利用の権利を留保する、と書かれています。
- 公開ホスティング: 公開のリポジトリやウェブサイトに置くだけでは違反になりません。禁じているのは、除外対象者への再許諾・譲渡・販売と、知りながらの提供です。
- 是正: 意図しない違反は、除外対象でないライセンシーが書面の通知から30日以内に是正すれば、権利が回復します。
- OSD との関係: README は、Open Source Definition の第5条（"The license must not discriminate against any person or group of persons."）を理由に、MITNC-1.0 を source-available のライセンスと説明しています。GitHub では Other の扱いです。OSI がこのライセンスについて何か表明しているかは、確認できていません。
- 作者の趣旨: README は、公開の場で作る人が、公開の AI 研究を制限しながら自社の内部の研究モデルには制限をかけない研究所へ、コードや研究成果を無償で差し出す必要はない、という趣旨を書いています。README には "Not legal advice" の注意書きもあり、法的助言ではないとされています。
- README が挙げる発表: README は、2026年12月18日（金）の Anthropic の発表 [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) を挙げます。発表は共同創業者の Sam McCandlish 氏の署名で、次の Opus モデルから、LLM の事前学習のデータ、トークナイザー、モデルアーキテクチャ、オプティマイザー、スケーリングに関する作業を、すべてのモデルサイズでブロックするとしています。ブロックは既定ですべての利用者に適用されると書き、Claude Fable 5.2 の公開以降、新しいモデルが LLM の研究開発で向上する速さを遅らせるため、公開モデルの学習方法も変えたと書きます。同じ発表は、社内の研究用モデルにはこの制限がないと書き、その理由の説明も発表の中に置いています。
- 参考: JSON のライセンス（[json.org](https://www.json.org/license.html)）には、"The Software shall be used for Good, not Evil." という一文があります。

動画の訂正はありません。

## 3. Rattle のパーサーの3件と「証明済み」の範囲

Modestas Valauskas 氏は、ブログ [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/)（日付表記は Dec 19, 2026）で、Anthropic の Rattle のパーサーの構文に3件の問題があると公表しました。Rattle は、Anthropic が研究プレビューとして公開している、Rust に似た依存型の言語です。[リポジトリの README](https://github.com/anthropics/rattle) は、保守されておらず、コントリビューションも受け付けていないと書き、本番の用途では使わないよう求めています。この節は、Anthropic への評価もブログの著者への評価も含めず、一次ソースの記述の範囲で書きます。

- 1件目: match の分岐の前に属性（Rattle では hint）を付け、その直後が文字列、char、バイトのいずれかのリテラルだと、hint が拒否されてファイルが失敗します。ブログは、リテラルを整数に置き換えると受理されると書きます。
- 2件目: トレイトの境界の並びの最後に spec という名前を書き、波括弧が続くと失敗します。ブログによると、always、canceled、panics_only_if、spec、total_if は契約の節を始める語で、ほかの場所では普通の名前です。
- 3件目: Rattle では for が、高階の境界と、ターゲットごとの契約の節の両方で使われます。ブログによると、境界の並びのあとに for が来ると、パーサーはそれを常に別の境界の始まりとして読み、ターゲットの節で失敗します。修正方法をブログが示しているのはこの件だけで、for のあとに続く `<` を確かめれば足りた、という内容です。
- 再現: ブログの追記は、Hacker News のユーザーがコンパイラをビルドし、3件とも再現したと書いています。ブログは3件それぞれに、数トークンだけ違って受理される対照のプログラムを付けています。
- バグか仕様か: 著者は "You can argue either way." と書きます。定義上はパーサーが正しく、拒否されるプログラムは形式的には Rattle ではない、としたうえで、拒否が仕様の書き方の偶然の結果であって設計ではない、という点を、自分ならバグと呼ぶと述べています。
- 証明の範囲: Anthropic 側の[パーサーの README](https://github.com/anthropics/rattle/blob/main/rattle/compiler/syntax/README.md)は、このクレートが Rattle のソースを構文解析し、`specs/Grammar.antt` の文法と一致することが証明されている、と書きます。一方で、エラーの内容、span が何を覆うか、`ItemHandle` の往復は、テストだけで確かめていると書いています。リポジトリ全体の README は、証明を書く AnTT 自体が検証されていないことも明記しています。
- 著者の結論: "Formal verification proves that a parser does what its specification says. It can't prove that the specification says what its authors meant." つまり、形式検証が示すのは仕様との一致で、仕様が意図どおりかは別です。
- 開発者の応答: Hacker News では、Rattle の作者の1人と名乗る投稿者が、開発者の意図を、驚くようなことも含めて形式仕様に写し取ることは、いまも大きな未解決の設計課題だと書いています。個人の投稿で、Anthropic の公式の発表ではありません。

ここからは書き手の考察です。「証明済み」というラベルを見たときは、何と何の一致が証明されたのかを、その文書の範囲で確かめることになります。

動画の訂正です。

- 動画では、台本251〜253行目（パネル253行目を含む）で、ライオン狩りのジョークを、檻を使ってある範囲にライオンがいないことは示せても、世界中のライオンを捕まえたことにはならない、というたとえだと話しました。ブログの原文のジョークは、数学者が小さな檻を作って中に入り、世界の残りを檻の内側と定義する、というものです。するとライオンは檻の中にいて、自分は外にいることになります。ブログは、このジョークを、証明が示すのは仕様との一致だけで、仕様が意図どおりかは示せない、という点のたとえとして使っています。
- 動画では、台本240行目で、著者は for の直後が山かっこか文字列かを見て分岐すれば解決できた、と指摘していると話しました。ブログの原文は、for のあとに続く `<` を確かめれば足りた、というものです。文字列かどうかの分岐は書かれていません。

## 4. Linux 安定版5系統の同日リリース

2026年12月19日（土）に、7.3.10、6.18.69、6.12.123、6.6.166、6.1.196 の5つが出ました。各 ChangeLog のリリースコミットの日付は12月19日で、日本時間では 21:36〜21:51 です。6.18 系には12月20日（日）に [6.18.70](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.18.70) が出ており、確認時点で kernel.org のトップは 6.18.70 を表示しています。ChangeLog は、[7.3.10](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.10)、[6.18.69](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.18.69)、[6.12.123](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.12.123)、[6.6.166](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.6.166)、[6.1.196](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.1.196) で読めます。

- サポート期限: [kernel.org の Releases ページ](https://www.kernel.org/releases.html)の表で、長期サポート（longterm）の4系統のメンテナーは Greg Kroah-Hartman 氏と Sasha Levin 氏です。表の見出しは Projected EOL（予定）で、6.1 と 6.6 が2027年12月、6.12 と 6.18 が2028年12月です。5.15 と 5.10 は、どちらも2026年12月1日の更新が最後で、kernel.org は EOL と表示しています。
- 7.3.10 の主な修正: kprobes の最適化プローブ（optprobe）に関する修正が、まとまって入りました。そのうちの1件は、強制的な最適化の解除の経路で、optinsn のスロットの中でプリエンプトされたタスクが、実行を再開したときに use-after-free に当たる、という問題です。FUSE では、memfd のようにカーネルだけがマウントするファイルシステム上のファイルを passthrough のバッキングファイルとして登録できないように拒否する修正が入りました。コミットは、passthrough が memfd のシールを守らないことを理由に挙げています。LSM では、監査記録に ioctl のコマンドを欠けずに残す修正があります。
- stable の約束: [stable-kernel-rules](https://docs.kernel.org/process/stable-kernel-rules.html) は、stable に入る変更を、実際のバグの修正か、デバイス ID の追加に限っています。また、メインラインにすでにある修正であることなどを条件にします。ディストリビューションのカーネルの利用者が報告した深刻な問題は、目立つ性能や応答性の問題の修正であれば検討されることがありますが、そうした修正は、ディストリビューションのカーネルのメンテナが出すべきだと書かれています。
- 7.4-rc7: Linus Torvalds 氏の告知は、米国太平洋時間2026年12月13日（日）14:29（日本時間 12月14日 7:29）です。[LWN の転載](https://lwn.net/Articles/1113255/)で確認できる範囲では、"So we're still on track" と書き、休暇の時期が近いので準備を先に終えるよう促していました。確認時点で、kernel.org の mainline は 7.4-rc7 のままです。Releases ページには、rc7 は通常は最後のリリース候補だが、rc8 以降が出ることもある、と書かれています。
- 受け取り方: kernel.org は、ディストリビューションが独自の longterm カーネルを提供することがあり、そのカーネルは kernel.org では配布されず、カーネル開発者はサポートを提供できないと書いています。

動画の訂正です。

- 動画では、台本287〜288行目（パネル288行目を含む）で、7.3.10 の修正で一番集中したのが kprobes で、7つのコミットだったと話しました。7.3.10 の ChangeLog で、件名が `kprobes:` で始まるのは8件です。また、件名の接頭辞の中で最多でもありません。言えるのは、kprobes の optprobe に関する修正がまとまって入った、というところまでです。
- 動画では、台本333〜334行目（パネル333行目を含む）で、7.4-rc7 の告知で Linus 氏がこれを最後のリリース候補になるだろうと告げたと話しました。告知は "So we're still on track" と書くだけで、最後の候補とも、7.4 の日付とも書いていません。確認時点（2026年12月21日）で、kernel.org の mainline は 7.4-rc7 のままです。

## 5. TypeScript 7.1 の Content Mapper API

TypeScript 7.1 は2026年12月17日（木）に公開されました。[公式ブログ](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)は、7.1 が content mappers という新しい plugin point への対応を導入する、と書いています。content mapper は、特定のファイル拡張子に登録し、TypeScript が見るための仮想的な表現をファイルから作ります。

- 背景: [TypeScript 7](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)（2026年7月8日公開）は、Go で作られたネイティブ移植版です。7.0 の公式ブログは、安定したプログラム用 API をまだ公開していないため、Vue、MDX、Astro、Svelte などを使うワークフローは、7.0 をまだ使えない可能性が高い、と書いていました。7.1 のブログは、JavaScript や TypeScript を埋め込む形式のサポートを 7.0 で考え直した、と書いています。
- 仕組み: [公式ドキュメント](https://www.typescriptlang.org/docs/handbook/content-mappers/implementation.html)によると、content mapper は TypeScript のコンパイラが起動する子プロセスで、標準入出力で JSON-RPC のメッセージをやり取りします。どの言語でも実装できますが、起動方法を書いた package.json を持つ Node.js のパッケージとして配布する必要があります。返すのは、変換後の内容、拡張子、元のファイルとの位置の対応（span mappings）、診断の指示です。
- 例: 公式ブログは、Astro、CSS Modules、Ember、MDX、Svelte、Vue などのマッパーを挙げ、一部はプレリリースとして公開されているだけ、と注記しています。Vue のマッパーは、Vue の [vuejs/language-tools](https://github.com/vuejs/language-tools) リポジトリで公開されている @vue/content-mapper で、確認時点の npm 上では 4.0.0 のアルファ版（プレリリース）です。
- 有効にする条件: コマンドラインでは、コンパイラにマッパーの実行を許す `--runExternalCode` フラグが必要です。公式ブログは、content mappers が実質的に任意の実行ファイルで、フラグがそれを明示させると書いています。VS Code のようなエディターでは、workspace trust と content mapper permissions の両方の付与が必要です。
- 評価の一次: Colin McDonnell 氏のエッセイ [TypeScript's new Content Mapper API is a big deal](https://colinhacks.com/essays/typescript-content-mappers)（12月20日（日）公開の表示）は、content mappers を "the real, first-party plugin system for tsc people have been wanting for a decade" と書いています。動画の題の「10年越し」は、TypeScript チームの言葉ではなく、このエッセイの言葉に由来します。エッセイ自身は、TypeScript の plugin API が9年前からあるが LSP 向けで誰も使っていない、と留保も書いています。
- vue-tsc: エッセイは、Vue のようなフレームワークが、かつて専用の言語サーバー（Volar）とラッパー CLI（vue-tsc）を保守していた、と書きます。span mappings を使えば、通常の tsc と TypeScript 7 の組み込みの言語サーバーが直接扱える、という説明です。
- Reylo: エッセイが紹介する SQL ファイル用のマッパーで、エッセイの著者自身が作ったものです。エッセイに、その開示があります。
- 範囲: エッセイによると、content mappers が扱うのは型チェックだけで、TypeScript はマップされたファイルの JavaScript を出力しません。実行時には、バンドラのプラグインなどを併用します。

動画の訂正はありません。

## まとめ

ラベルが約束している範囲を、一次ソースで確かめておきたい点を挙げます。

- MiCollab: MiCollab は 10.3 HF1（10.3.0.105）以降、MiVB SVI は R2.1.0.9-6 以降へ更新します（[MISA-2026-0015](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015)）。KEV の連邦機関向けの対応期限は米国の日付で12月21日です（[CISA](https://www.cisa.gov/news-events/alerts/2026/12/18/cisa-adds-10-known-exploited-vulnerabilities-catalog)）。KEV に載っていない CVE も、同じ修正版に含まれます。
- MITNC-1.0: このライセンスのコードや成果物を取り込む前に、LICENSE の条項を読みます（[LICENSE](https://github.com/the-shop/mitnc/blob/main/LICENSE)）。
- 「証明済み」: 何と何の一致が証明されているのかを、README などで確かめます（[パーサーの README](https://github.com/anthropics/rattle/blob/main/rattle/compiler/syntax/README.md)）。
- カーネル: 使っているカーネルの系統と、予定の EOL を確かめます（[Releases ページ](https://www.kernel.org/releases.html)）。ディストリビューションのカーネルは、ディストリビューションの案内に従います。
- TypeScript 7.1: 公開されている content mapper には、プレリリースのものがあります。有効にする条件は、コマンドラインとエディターで異なります（[公式ブログ](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)）。

## 参考リンク

- [Mitel: MISA-2026-0015](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015)
- [CISA: BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk)
- [the-shop/mitnc: LICENSE](https://github.com/the-shop/mitnc/blob/main/LICENSE)
- [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/)
- [kernel.org: Releases](https://www.kernel.org/releases.html)
- [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)

（2026/12/21 Linux・OSSトレンド）
