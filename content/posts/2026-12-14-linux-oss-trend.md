---
title: "メモリ安全への2つの道、Rust へ移るか C/C++ のまま守るか（2026/12/14 Linux・OSSトレンド）"
date: 2026-12-14T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "Vite", "Rust", "bcachefs", "Linux カーネル", "C言語", "メモリ安全", "MediaTek", "Wi-Fi", "オープンソース"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

コアだけで約15万行あるファイルシステム bcachefs が、C から Rust に移りました。一方で、C/C++ を残したままコンパイラで検査する Clang のフォーク Safe C/C++ が、アルファの段階にあります。2026年12月14日（月）の動画は、この2本を含む5本を取り上げ、題を「15万行はRustへ、C/C++はそのまま守る bcachefs・Safe C/C++・realloc再考 メモリ安全への道は1本じゃない」としました。動画のテーマは、安全を決めるのは言語の名前よりも、どこで何を「信用済み」として扱うかの設計だ、というものです。

1本目の Vite は、URL から導かれた名前を確かめずに、生成したコードを信用していた例です。5本目の MediaTek の Wi-Fi ドライバー mt_wifi は、認証の処理をカーネルの中で独自にこなしていた例です。2本目の bcachefs は言語ごと移る道、4本目の Safe C/C++ は言語を残してコンパイラで守る道、3本目の realloc は API の設計から見直す話です。5本を「信用の置き方」という見方でまとめたのは動画と書き手の解釈です。どのプロジェクトも、自分の取り組みをこの言葉では説明していません。

各節の数値と日付は、一次ソースで確かめた範囲だけを書いています。一次ソースと食い違った動画の発言は、1〜4本目の節の最後に「動画の訂正」として載せました。5本目に訂正はありません。確認時点は2026年12月14日（日本時間）です。題の「そのまま守る」は動画の言い方で、4本目の節で述べるとおり、書き換えがゼロという意味ではありません。

{{< youtube "rPrboK7L2C0" >}}

## 1. Vite の開発サーバーの脆弱性（CVE-2026-140097）

[GitHub のセキュリティアドバイザリ](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)によると、Vite は内部で仮想モジュールを作ります。その識別子は URL から導かれますが、生成する JavaScript に埋め込むときにエスケープされていませんでした。Vite は生成したコードを信用するため、この欠陥から2つの問題が生じます。1つは、`server.fs` の確認を通ってプロジェクト外のファイルを読まれうること、もう1つは、Worker と import.meta.glob の値の取り出しに eval を使うため、注入されたコードがサーバー側で評価されうることです。細工の具体は、ここには書きません。

- 条件: アドバイザリは、開発サーバーを `--host` か `server.host` で明示的にネットワークへ公開している場合だけが対象と書いています。
- 点数: [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) に載る CVSS 4.0 の 9.1（Critical）は、GitHub（CNA）が採点した値です。NVD は独自の採点をしておらず、状態は Received（未分析）です。
- 影響する版: 4.0.0〜6.4.5、7.0.0〜7.3.7、8.0.0〜8.1.6、8.2.0〜8.2.4、8.3.0〜8.3.6、vite-plus 1.5.0 以下です。
- 修正版: 6.4.6、7.3.8、8.1.7、8.2.5 以上、8.3.7、vite-plus 1.5.1 です。8.2 系の 8.2.5 は GitHub にありますが npm には無く、次の版は 8.2.6 です。4系・5系の修正版は、アドバイザリに示されていません。
- Rolldown: 8系では問題のコードが Rolldown 側にあり、修正版の Vite は修正を含む Rolldown に依存します。ロックファイルの Rolldown も確かめる対象です。

日付は次のとおりです。修正版の公開は2026年11月9日（UTC）で、アドバイザリの公開は11月10日（UTC。日本時間 10:35）です。Palo Alto Networks の Unit 42 は、自身の[公開文書](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-10-in-the-wild-exploitation-of-CVE-2026-140097.txt)に、公開された Vite の開発サーバーへの実際の攻撃を観測したと書いています（文書の日付は12月10日）。CISA は、[告知](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog)のとおり米国時間の12月11日に KEV へ追加し、対応期限は2026年12月14日です。悪用を観測したのは Unit 42、KEV に追加したのは CISA と、主語が分かれます。Unit 42 の文書は、侵入後に Rust 製のローダーがメモリ上で Havoc のインプラントを実行し、通信を Kubernetes の API へのアクセスに似せていた、とも書いています。

アドバイザリには応急処置の項がありません。条件が「ネットワークへの公開」なので、公開しない設定にすることがその裏返しになる、というのは書き手の読みです。Unit 42 は、リバースプロキシ越しに届く開発サーバーも狙われると書いているため、その構成が公開しない設定で塞がるかは別に確かめる必要があります。

動画の訂正です。

- 動画では、台本41行目で「修正とアドバイザリが出たのは11月10日」と話しました。アドバイザリの公開は11月10日（UTC）で正しいものの、修正版の公開は11月9日（UTC）で、アドバイザリより1日早く出ています。

## 2. bcachefs の Rust 移行

Kent Overstreet 氏は、Patreon の投稿「[And now we are Rust](https://www.patreon.com/bcachefs/posts/and-now-we-are-178028089)」（2026年12月12日 14:35 UTC。日本時間 23:35）で、bcachefs が Rust になったと書きました。[Changelog](https://github.com/koverstreet/bcachefs-tools/blob/v1.40.0/Changelog.mdwn) の v1.40.0（2026年12月12日付）は「bcachefs is now written in Rust」で始まります。動画の題の「15万行」は、同氏が "150kloc (counting just the core)" と書いた数字で、コアだけを数えた約15万行という限定が付きます。

- C の残り: Changelog は、同梱したカーネルの Rust サポートの中のシムコードを除いて、コードベースに C は残っていないと書いています。
- unsafe の数: 同氏は、コアのファイルシステムのコードを最初に見た時点で 2,000 超だった unsafe が、grep で数えて 430 になったと書いています。あわせて「まだ 100% safe Rust ではなく、今後も減り続ける」という趣旨も書いています。
- 書き直しの中身: Changelog は、手書きの C の継続渡しから Rust の async への大きな書き直しを、unsafe の除去と全般的な構造の整理のために行ったと書いています。カーネル内のファイルシステム層と FUSE の層でコードを共有する部分も増えたと、同氏は書いています。
- 依存と新しい部品: g2p は、移行で bcachefs が依存に加えた既存の crate です。crates.io では2018年12月に別の作者が公開しています。同氏は、SIMD のコードをそのプロジェクトへ pull request で送る予定と書いています。同じ投稿は、今後数週間から数か月で複数の crate を別のリポジトリに分けるとも書いています。

カーネルとの関係は、一次ソースで次のとおりです。Linux 6.6 に `fs/bcachefs/` は無く、6.7 にあります。MAINTAINERS の記載は、6.16 が Supported、6.17 が Externally maintained で、6.18 では `fs/bcachefs/` が無くなっています。[bcachefs.org](https://bcachefs.org/) は、6.18 以降はカーネルと一緒に配布されないこと、現在は DKMS モジュールで配布していること、DKMS パッケージが対応するのは Linux 6.16 以降であることを書いています。メインラインへの復帰については、同氏の投稿、Changelog、bcachefs.org のいずれにも言及を見つけられませんでした。

動画の訂正です。

- 動画では、台本153〜157行目（パネルを含む）で、g2p を「移行で生まれた副産物」と話しました。g2p は2018年12月25日に別の作者が公開した既存の crate で、bcachefs は依存に加えただけです。

## 3. realloc を見直す提案

Jordan Rose 氏は、2026年12月12日（土）のブログ記事「[We can do better than realloc](https://belkadan.com/blog/2026/12/realloc/)」で、realloc は malloc、memcpy、free の組み合わせのように働くが、ときには元の割り当てをその場で広げる関数だと説明しています。冒頭には Doug Gregor 氏の「memcpy を意味に焼き込むのは、本当によくない」という趣旨の言葉が引かれています。

- 問題: 筆者は、長さ0を渡したとき、確保に失敗したとき、NULL を渡したときの扱いというエッジケースを挙げます。より大きな問題として、コピーが必ず入ること（ハッシュテーブルでは入れ直しが要るので、コピーは無駄な仕事になる）、コピーすると同じアドレスに残らないこと、C++ で自明でない移動が必要な型には使えないことを挙げています。
- 提案: 「その場で広げられるか」だけを試す expand です。成功すればそのまま使い、失敗したら、広げたい理由は残るので、呼び出し側が新しく確保して入れ直すなど、移し方を選びます。
- 既存の実装: 筆者は、Windows の C ランタイムの `_expand`、mimalloc の `mi_expand`、jemalloc の `xallocx`、Zig の `Allocator.resize` を挙げています。返り値の型は実装ごとに違い、`_expand` と `mi_expand` はポインタか NULL、`xallocx` は実際のサイズ、Zig の `resize` は bool です。筆者の一覧では、glibc と Apple のライブラリには、同様のものがありません。
- C 標準: 筆者は、2004年に提案があったと書いています。[WG14 の N1085](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1085.htm)（2004年11月4日、Howard Hinnant 氏）は、割り当てをその場で広げたり縮めたりする要求を含みますが、ブログの言う提案がこの文書だとは、ブログに書かれていません。入らない理由について筆者は、「C 標準については、私の理解では、主に惰性の問題だ」と書き、理由として、C の標準ライブラリを作る人の作業が増えること、どこでも使えるわけではないので「既存の慣行の標準化」とも言えないことを挙げます。

Rust の側について、筆者は、最近安定化された Allocator API への不満を話したところ、別の人に「realloc の何が悪いのか」と聞かれたのが、この記事のきっかけだと書いています。Allocator の安定化は、[PR #156882](https://github.com/rust-lang/rust/pull/156882) が2026年9月23日にマージされ、1.100.0 に入りました。筆者は、その場で広げる機能が Rust の Allocator API に今は無く、将来加わるかもしれないと書いています。[wg-allocators の issue #40](https://github.com/rust-lang/wg-allocators/issues/40) は開いたままですが、最後のコメントは2026年3月31日で、Post-MVP に設定されています。安定化の PR は、将来の追加の余地として挙げつつ、実現には LLVM の対応が要り、近いうちには起きないかもしれないと書いています。筆者自身も、これは新しい話ではなく、微小な最適化だと言われても否定しないと書いています。

動画の訂正です。

- 動画では、台本243〜244行目（パネルを含む）で、Rust では `grow_in_place` として議論が続いていると話し、まとめの411〜412行目（パネルを含む）でも議論が続いていると話しました。`grow_in_place` は、使うアロケータが無いとして2024年に Allocator の案から削除されました。issue #40 は開いたままですが、議論が続いているとまでは言えません。

## 4. Safe C / Safe C++

[Safe C / Safe C++ のサイト](https://safe-c-project.github.io/)によると、これは Chad Smith 氏による Clang のフォークで、C 用の safecc（`-fsafe-c`）と C++ 用の safec++（`-fsafe-cxx`）からなります。状態はアルファです。[リポジトリ](https://github.com/safe-c-project/safe-c)は2026年11月29日に作られました。ISO C/C++ のうち検査できるサブセットだけを受け付け、それ以外は拒否します。[拒否されるもの](https://safe-c-project.github.io/docs/safe-cxx-rules/)は、C++ では new と delete、ポインタ演算、reinterpret_cast などのキャスト、union などで、C では gets、strcpy、sprintf など約70の関数です。約70の中には POSIX の関数も含まれます。検査できないコードは `__unsafe` で囲って例外にできます。

- 検査: [仕組みのページ](https://safe-c-project.github.io/docs/how-it-works/)によると、所有権と借用、寿命、null、ロックなどをコンパイル時に検査します。未初期化の読み取りもエラーです。コンパイル時に証明できない配列の範囲の検査だけは、実行時に埋め込まれます。
- 目標: README は「safecc か safec++ でコンパイルが通れば、Rust と同じ安全さ」を目標として書いています。目標であり、現状はアルファです。
- Lean の証明: [Lean のモデル](https://github.com/safe-c-project/safe-c/tree/main/safe-c-lean)の README によると、対象はルールの小さなモデルで、コンパイラの実装そのものではありません。`__unsafe` を含まないプログラムに限った話です。プロジェクトの[証拠のページ](https://safe-c-project.github.io/docs/evidence/)は「46のルールのうち46を証明」と書いています。これはプロジェクト自身の数字です。

数値はすべてプロジェクト自身の発表値です。

- Magma: ベンチマークの実際のバグを Safe C で書いた21件を、すべて防いだとされています。ただし、数行に手書きで縮約したもので、ライブラリそのものではありません。21件は、メモリのバグ17件と use-after-free の4件です。17件のうち14件は実行時の停止、3件がコンパイル時の拒否で、use-after-free の4件はすべてコンパイル時に拒否されています。
- Juliet: C のケースを書き換えた版で、645件をコンパイル時に拒否し、7,371件を実行時に止めたと発表しています。証拠のページは合計として8,330件とも書いていますが、この2つの件数との対応は示されていません。実行ノートでは、8,330件は11,522件中の件数として出てきます。どの数がどれに当たるのかは、公開資料では揃っていません。
- 書き換えの量: json11 では行の4.3%、argparse では25%を変更し、argparse には `__unsafe` の関数が4つ残ったと、証拠のページは書いています。

題の「そのまま守る」は、言語を替えないという意味では合っていますが、書き換えがゼロという意味ではありません。

動画の訂正です。

- 動画では、台本271〜274行目（パネルを含む）で、検査は段階に分かれ、まず構文と所有権・借用、続いて null と未初期化のフロー検査に進むと話しました。この段階と順序を書いたプロジェクトの一次ソースは確認できませんでした。所有権・借用・null・未初期化の検査があること自体は確認できています。

## 5. MediaTek の Wi-Fi ドライバー mt_wifi

研究者の Mohammed al-Ramadany 氏は、2026年12月12日に [oss-security](https://www.openwall.com/lists/oss-security/2026/12/12/5)（日本時間 15:22）と[自身のブログ](https://subjective.work/blog/saenguine/en.html)で、MediaTek の mt_wifi ドライバーの問題を公開しました。投稿は、番号を付けた8項目を挙げています。事前の調整なしの公開だと書かれています。

- 実機で確かめた範囲: 動かして確かめたのは、自分の GL.iNet GL-MT6000（ファームウェア 4.11.4、mt_wifi 7.6.7.1）だけです。パスワードを知らない装置から電波越しに試したと書いています。mt_wifi を載せた機種として、研究者は GL.iNet、ASUS、Xiaomi、TP-Link、Cudy などを挙げ、ブログでは「一部の機種」と書いています。
- 項目の種類: WPA2 と WPA3 の認証の回避、WPA3 のセッション鍵の受動的な回収、認証前に数フレームでルーターを再起動できるサービス拒否などです。攻撃の具体は、ここには書きません。
- 作りの違い: mt_wifi は hostapd を使わず、認証、4-way ハンドシェイク、SAE、WPS をカーネルの中で処理します。独自の乱数生成器も持ち、研究者は、暗号用の乱数生成器ではないと書いています。研究者が調べた Wi-Fi 7 のルーターは hostapd を使うため、最も重い問題の対象外のはずだとも書いています。
- 既知の CVE: 項目の1つは [CVE-2025-20674](https://nvd.nist.gov/vuln/detail/CVE-2025-20674)（2025年6月公開）です。CVSS 3.1 の 9.8 は CISA（CISA-ADP）が付けた値で、NVD 自身の採点ではありません。MediaTek の[セキュリティ情報](https://corp.mediatek.com/product-security-bulletin/June-2025)は、同じ CVE の深刻度を Medium としています。修正は MediaTek の 7.6.7.3 のソースにありますが、研究者が調べた 7.6.x のファームウェアには、どのメーカーのものにも入っていませんでした。
- 未修正の範囲: 研究者が調べたファームウェアでは、1、2、4、7、8 の5項目が直っていません。「メーカーの修正が出ていない」ではなく、調べた範囲での話です。
- 追加の問題: エミュレーション上のファジングとバイナリの読解で見つけた47件があり、うち17件がメモリ安全性のバグです。実機では動かしていません。

対策として、研究者は OpenWrt と mt76 ドライバーへの移行を挙げています。oss-security では、多くのルーターにとって現実的な対策、と書かれています。ただし、8月19日の記事で扱ったように OpenWrt にも脆弱性は出ているので、移れば安全という話ではありません。

動画の訂正はありません。

## まとめ

5本を通して言えるのは、言語を替えるか替えないかより前に、どこで何を信用しているかを見る必要がある、ということだと書き手は考えます。実務で確かめる点を、一次ソースの範囲で挙げます。

- Vite: 使っている版が、修正版（6.4.6、7.3.8、8.1.7、8.2.5 以上、8.3.7、vite-plus 1.5.1）以降かを確かめます。開発サーバーをネットワークへ公開していないかも合わせて見ます（[アドバイザリ](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)）。CISA の KEV は対応期限を2026年12月14日としています。
- bcachefs: カーネルに同梱の版ではなく、DKMS で入れているかを確かめます。DKMS パッケージの対応は Linux 6.16 以降です（[bcachefs.org](https://bcachefs.org/)）。
- Safe C / Safe C++: 試すなら、アルファであること、拒否される構文、書き換えが要ることを、先に[サイトの説明](https://safe-c-project.github.io/docs/how-it-works/)で確かめます。
- mt_wifi を載せたルーター: 使っているルーターが mt_wifi を載せているか、ファームウェアの版は何かを確かめ、メーカーの案内を見ます。研究者が確かめた機種は1つだけで、型番だけでは影響の有無を判断できません（[oss-security の投稿](https://www.openwall.com/lists/oss-security/2026/12/12/5)）。

## 参考リンク

- [GitHub: Vite のセキュリティアドバイザリ GHSA-p4f5-76q4-ffq7](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)
- [NVD: CVE-2026-140097](https://nvd.nist.gov/vuln/detail/CVE-2026-140097)
- [CISA: KEV への追加の告知（2026年12月11日）](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog)
- [Kent Overstreet 氏の投稿「And now we are Rust」](https://www.patreon.com/bcachefs/posts/and-now-we-are-178028089)
- [bcachefs-tools の Changelog（v1.40.0）](https://github.com/koverstreet/bcachefs-tools/blob/v1.40.0/Changelog.mdwn)
- [belkadan.com: We can do better than realloc](https://belkadan.com/blog/2026/12/realloc/)
- [Safe C / Safe C++ のサイト](https://safe-c-project.github.io/)
- [oss-security: mt_wifi の投稿](https://www.openwall.com/lists/oss-security/2026/12/12/5)
- [研究者のブログ: SAEnguine](https://subjective.work/blog/saenguine/en.html)

（2026/12/14 Linux・OSSトレンド）
