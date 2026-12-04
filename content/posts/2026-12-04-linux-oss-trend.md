---
title: "WireGuard が v2 の調査に着手し当座は事前共有鍵、Athena に DuckDB エンジンが Preview で登場、Mastodon 5.0 は Ruby 4.0 と Node 24 以上が必要に、x86 の syscall dispatch を固める6パッチ、Zig の浮動小数点の変換を書き直し（2026/12/04 Linux・OSSトレンド）"
date: 2026-12-04T00:00:00+09:00
draft: false
tags: ["セキュリティ", "WireGuard", "ポスト量子暗号", "AWS", "DuckDB", "Mastodon", "Linux カーネル", "Zig"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

入り口はなるべく変えずに中身を入れ替える作り直しと、そのとき使う側が確かめておく場所が、2026年12月4日（金）の動画の軸でした。並んだのは、WireGuard のポスト量子対策、AWS の Athena への DuckDB の導入、Mastodon 5.0、x86 の syscall dispatch を固めるパッチシリーズ、Zig の浮動小数点の変換の書き直しの5本です。動画の題は「中身から作り直す! WireGuard・DuckDB・Zig 使う側は何を確かめる? 2026年12月04日(金)」でした。

この軸で5本をくくったのは書き手の考察で、一次ソースがそう述べているわけではありません。当てはまり方も一様ではありません。Mastodon 5.0 は画面や用語を大きく変える話なので、入り口を変えない作り直しには当たらず、運用者が要件と更新手順を確かめる話として書きます。WireGuard の v2 も調査に着手した段階で、作り直しが決まったわけではありません。

動画の説明と違っていた点は、各節の終わりに「動画の訂正」として挙げました。一次ソースでの確認は、動画の公開（12月3日 20:18 UTC、日本時間 12月4日（金）05:18）のあと、日本時間の12月4日に行っています。

{{< youtube "5XkGZOJ_pe4" >}}

## 1. WireGuard のポスト量子対策と v2

WireGuard の作者 Jason Donenfeld 氏は、WireGuard のメーリングリストにメールを投稿しました。日付は12月2日（UTC。日本時間 12月3日（木）6:05）です。件名は "Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth" で、[メールの全文](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)が公開されています。メールの内容は、今の WireGuard で取れる当座の策が2つと、v2 の調査に着手したことです。

- 当座の策1: WireGuard は 256 ビットの事前共有鍵（PSK）の仕組みを持っています。メールは、安全なオフラインの手段で鍵を事前に共有できるなら、プロトコルの安全性は対称鍵の ChaCha20 を破れるかどうかに帰着する、と書いています。PSK は任意の設定で、[wg(8)](https://man7.org/linux/man-pages/man8/wg.8.html) では PresharedKey に genpsk で作った base64 の鍵を指定します。未設定のときは、[プロトコルの説明](https://www.wireguard.com/protocol/)にあるとおり、32バイトの全ゼロの値が使われます。
- 当座の策2: すでにつながっている WireGuard のトンネルの中で、さまざまなポスト量子の鍵交換（またはその組み合わせ）を行い、その結果を PSK の欄に入れる方法です。メールは "a variety of PQ key exchanges" と書き、特定の方式を挙げていません。
- v2: メールは、WireGuard は "versioned crypto" を軸に設計されていて、必要になったらバージョンを上げて新しい部品を入れられるのは良いことだ、と書いています。そのうえで、現在のポスト量子の部品を使って WireGuard の良さを保つ洗練された設計を作るのは難しい（ただし不可能ではないと期待する）とし、v2 の調査にすでに着手したと述べています。仕様と時期は書かれていません。メーリングリストのスレッドで皆で設計しようという誘いではない、とも断っています。

暗号化された通信を今のうちに記録しておき、将来解読するという攻撃の想定も、メールには書かれていません。こちらは [WireGuard の論文](https://www.wireguard.com/papers/wireguard.pdf)の5.2節が、攻撃者が暗号化された通信を長期間記録し、いつか Curve25519 を破って過去の通信を解読することを望む、という形で書いています。

AI の話題について、メールは書き出しで、暗号の安全性に影響しうる AI による数学的な進展が最近話題になっており、WireGuard プロジェクトはそれを把握している、と触れています。ただし、特定の組織や論文は名指ししていません。脚注で挙げているのは NSA の報道発表だけです。

動画は、11月30日に Anthropic の AI の助けを借りて格子問題への量子アルゴリズムが見つかったと報じられた、と紹介しました。これは Anthropic 自身が公開したものです。Anthropic は11月30日（UTC）に、格子問題と格子暗号に関する論文4本と、Lean 4 での形式化を [GitHub のリポジトリ](https://github.com/anthropics/formal-math/tree/main/lattices)に公開しました。README は、結果は社内の研究用 Claude モデルが見つけたもので、漸近的な結果であり、アルゴリズムは ML-KEM と ML-DSA のパラメータでは実用的でない、と書いています。ML-KEM は、2024年8月に [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) として公開された、モジュール格子に基づく鍵カプセル化の標準です。

[CIRG（Cryptography Incident Review Group）の声明](https://cirg.org/statements/1/)は、この結果を、ある種のモジュール格子の問題（Ring-LWE と Module-LWE の一部の形を含む）を攻撃する、準多項式時間の量子アルゴリズムと説明しています。そのうえで、現行の NIST の標準（ML-KEM と ML-DSA）に当てはめると、既存の最良の攻撃よりはるかに多くの計算を要し、現行の標準を破るには遠く及ばない、と評価しています。

このメールと Anthropic の結果を結びつける記述は、確認できた範囲の一次ソースにはありません。メールが Anthropic の結果を受けて書かれた、とは言えません。

動画の訂正です。

- 動画では、今の鍵交換は1つの UDP パケットに収まる設計だが、ポスト量子の鍵や暗号文はずっと大きいので相性が悪い、と「明示されています」と話し、パネルにも出しました。Donenfeld 氏のメールに、パケットや鍵の大きさの記述はありません。メールが書く課題は、現在のポスト量子の部品で WireGuard の性質を保つ洗練された設計を作るのが難しいことです（[メール](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)）。
- 動画では、当座の策2を「ML-KEM の鍵交換」と紹介し、パネルにも出しました。メールは "a variety of PQ key exchanges" と書いていて、ML-KEM に限っていません（[メール](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)）。

## 2. AWS の分析サービスに DuckDB: Athena で Preview

AWS は re:Invent の期間中の12月1日（火）に、Amazon Athena に DuckDB のエンジンを加えた Preview を発表しました。[Amazon の公式記事](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries)は、DuckDB が EMR にも来て、Redshift には直接組み込まれ、さらに多くのサービスが2027年を通じて続くとし、そうなれば DuckDB SQL が AWS の分析の共通言語になる、と書いています。確認時点で DuckDB のエンジンを使えるのは Athena だけです。EMR と Redshift については、AWS は「来る」「組み込まれる」と書いていて、時期は示していません。

- Preview の条件: [AWS の発表](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)によると、対象リージョンは US East（バージニア北部とオハイオ）、US West（オレゴン）、欧州（アイルランド）、アジアパシフィック（東京）の5つです。[Athena の FAQ](https://aws.amazon.com/athena/faqs/) は、Preview の間、対応リージョンでは新しいワークグループの既定が DuckDB エンジンで、既存のワークグループは変えるまで現行のエンジンのまま、と書いています。ビューやマテリアライズドビュー、フェデレーテッドクエリ、Apache Hudi・Delta Lake・ORC のテーブルなどは未対応です。AWS は、本番のワークロードは正式リリースまで Athena version 3 に置くよう勧めています。
- 速さとコスト: Amazon の公式記事によると、Athena version 3 と比べて最大2倍速く、100GB 以上のクエリではコストが最大50%下がります。
- 既存のクエリ: FAQ は、標準的な SQL の多くはそのまま動くが、Athena version 3 の SQL と DuckDB の SQL では、一部の文、関数名、データ型が違う、と書いています。書き換えが要る場合があります。

同じ日に発表された DuckDB Scales は、DuckDB を複数のマシンに広げる拡張です。[DuckLabs の技術ブログ](https://ducklabs.com/news/2026/12/01/duckdb-scales/)によると、コーディネーターが処理を段階に分けてワーカーに渡し、ワーカー同士は直接やり取りせず、段階の間の結果は共有のオブジェクトストレージにファイルとして書いて受け渡します。失敗したタスクは再実行できます。同ブログの試験は、TPC-H（CSV で 100TB、約8,660億行）を最大256台のワーカーで処理したもので、256台での全クエリの所要時間の中央値は 57.1 秒です。これは DuckLabs 自身の試験の数字です。

DuckDB Scales は確認時点では Athena の中でだけ提供されています。Athena の正式リリースは2027年の予定です（DuckLabs は2027年上半期を目標としています）。DuckDB Scales の OSS 化も、Athena の正式リリースと同時の2027年とされています。開発元の DuckLabs は8月に AWS への合流を発表しました。DuckDB 本体については、[DuckDB Foundation のページ](https://duckdb.org/foundation/)が、非営利の財団が知的財産と商標を持ち、今後も MIT ライセンスで配布する、と書いています。

動画の訂正です。

- 動画では、DuckDB Scales は管理するサーバーが別に要らず、やり取りは S3 上のファイルを介するので、メタデータを管理する追加のサービスを立てなくていい、と話しました（パネルは「調整は S3 上のファイル経由」）。DuckLabs の技術ブログが書くのは、段階の間の結果の受け渡しが S3 などのオブジェクトストレージ上のファイル経由であることまでです。「メタデータを管理する追加のサービスが不要」という記述は一次にありません（[DuckLabs の技術ブログ](https://ducklabs.com/news/2026/12/01/duckdb-scales/)）。
- 動画では、Athena の正式リリース、EMR と Redshift への展開、DuckDB Scales の OSS 化を、どれも2027年の予定と話し、パネルにも出しました。2027年と書かれているのは、Athena の正式リリースと OSS 化、および「さらに多くのサービスが2027年を通じて」の部分です。EMR と Redshift への展開に時期は付いていません（[Amazon の公式記事](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries)）。

## 3. Mastodon 5.0

Mastodon 5.0.0 は12月2日（水）に公開されました。[GitHub のリリース](https://github.com/mastodon/mastodon/releases/tag/v5.0.0)の公開は 14:16 UTC で、日本時間では同じ12月2日の 23:16 です。[公式ブログ](https://blog.joinmastodon.org/2026/12/mastodon-5.0/)は "In the season of Mastodon's 10th birthday" と書き、10周年の頃のリリースとしています。

運用者に関わる点から書きます。

- 要件: リリースノートの依存関係は、Ruby 4.0、PostgreSQL 14 以上、Redis 7.2 以上、Node 24 以上、libvips 8.13 以上、FFmpeg 5.1 以上です。v4.7 系の要件と比べて新しくなったのは Ruby、Node、Redis で、PostgreSQL 14 は据え置きです。
- 更新手順: リリースノートの手順は 4.7.6 以降からの更新を前提としています。それより古い版からは、飛ばした版のアップグレードノートを読み、特に 4.7.0 のリリースノートを読むことが重要だと書いています。ゼロダウンタイムでの移行は、4.7 系からの場合に限られます。
- セキュリティの修正: [GitHub のアドバイザリ](https://github.com/mastodon/mastodon/security/advisories/GHSA-5j82-r5fw-73xp)（GHSA-5j82-r5fw-73xp）の重大度は critical で、LD-Signature の検証に関するものです。修正版は 5.0.0、4.7.7、4.6.13、4.5.23、4.4.30 です。攻撃の具体はここには書きません。

利用者に見える変更として、公式ブログは、画面の書体を Roboto から Inter に、アイコンを Phosphor に変えたと書いています。名称も変わり、リストは Custom Feeds、ブックマークは Save Post、お気に入りは Like になりました。分かりにくい用語だった Quiet Public という名前をやめ、同じ設定が「検索に出ない公開」（英語表示は Hide from search results）になっています。設定そのものがなくなったわけではなく、名称の変更です。モデレーションの操作は1つのページにまとまり、警告のプリセットは Canned Moderation Responses という名前になりました。

アカウントの削除通知には、ブルームフィルターが加わりました。リリースノートによると、アカウントを取得したことのあるサーバーの一覧をブルームフィルターで持ち、削除の通知をその範囲に絞ります。そのために、アカウント取得のリクエストに署名を要求する新しい設定が入り、リリースノートは、頻繁に多数のアカウントを削除する大規模なサーバーでの利用を強く勧めています。

robots.txt については、公式ブログが、既定の robots.txt が主要な AI クローラーによる収集を断る内容に更新され、管理者が独自の robots.txt を設定できるようになった、と書いています。

動画の訂正です。

- 動画では、標準の robots.txt で AI クローラーを断るようになった、と 5.0 の新機能のように紹介しました。4.2.0 以降の既定の robots.txt に、GPTBot の拒否はすでにあります。5.0 は既定で断る AI のユーザーエージェントを増やし、管理者が独自の robots.txt を設定できるようにしました（[リリースノート](https://github.com/mastodon/mastodon/releases/tag/v5.0.0)）。
- 動画では、削除のたびに大量の通知が飛ぶのが問題だと話しました。公式ブログが書くのは、多数のアカウントを一度に削除したとき（悪意ある登録の波に対応するときなど）に、短時間に大量の通知が飛ぶ、という場合です（[公式ブログ](https://blog.joinmastodon.org/2026/12/mastodon-5.0/)）。

## 4. x86 の syscall dispatch を固めるパッチシリーズ

Peter Zijlstra 氏は、11月2日（月）11:25 UTC（日本時間 同日 20:25）に、Linux カーネルのメーリングリストへ "x86: Harden syscall dispatch" というパッチシリーズを投稿しました。6つのパッチで、カバーレターの diffstat は24ファイルの変更、118行の追加、90行の削除です。パッチの署名行には "Peter Zijlstra (Intel)" とあります。[カバーレター](https://lists.openwall.net/linux-kernel/2026/11/02/1400)は、この少数のパッチで syscall dispatch を固め、通常の system call の乗っ取り（hijack）をかなり難しくする、と説明しています。LWN は「Hardening system-call dispatch」という記事でこのシリーズを取り上げています（購読者限定で、本文は確認できていません）。

6つのパッチの件名は次のとおりです。

- 1/6 [x86_64/entry: Unconditionally use -fno-jump-table](https://lists.openwall.net/linux-kernel/2026/11/02/1416): 従来は RETPOLINE=y または X86_KERNEL_IBT=y のときだけ強制していて、事実上ほぼすべての環境ですでに使われている、と説明しています。これを x86_64 で無条件にします。振り分けが jump table にならず、syscall の番号が配列の添字にならないので、`array_index_nospec()` を除ける、と書いています。
- 2/6 [objtool: Add instrumentation_weak()](https://lists.openwall.net/linux-kernel/2026/11/02/1407)
- 3/6 [x86_64/entry: Make syscall dispatch noinstr](https://lists.openwall.net/linux-kernel/2026/11/02/1415): 振り分けの関数を noinline から noinstr にします。
- 4/6 [x86_64/entry: Mark all syscalls __noendbr](https://lists.openwall.net/linux-kernel/2026/11/02/1401): 全 syscall の関数に `__noendbr` を付けます。syscall を間接的に呼ぶ理由はなく、`sys_call_table[]` はトレースなどのための参照用だと説明しています。
- 5/6 [objtool: Allow EXPORT_SYMBOL() of __noendbr functions](https://lists.openwall.net/linux-kernel/2026/11/02/1399)
- 6/6 [x86_64/entry: Mark C noinstr __noendbr](https://lists.openwall.net/linux-kernel/2026/11/02/1402)

IBT（Indirect Branch Tracking）は、Intel の CET に含まれる機能です。[Intel のデータシート](https://edc.intel.com/content/www/us/en/design/platforms/core-processor-series-3-datasheet-volume-1-of-2/indirect-branch-tracking/)によると、ENDBRANCH 命令が間接の CALL/JMP の有効な飛び先を示し、ENDBRANCH が見つからないと CPU は control protection exception を起こします。カバーレターは、IBT のハードウェアでは `sys_call_table[]` を使った呼び出しが失敗する、と書いています。カーネル側の設定は `CONFIG_X86_KERNEL_IBT` で、保護が働くには、この設定を有効にしてビルドしたカーネルと、IBT に対応した CPU が要ります。

確認時点（12月4日）では、GitHub のミラーの torvalds/linux の master にある [syscall_64.c](https://github.com/torvalds/linux/blob/master/arch/x86/entry/syscall_64.c) に、このシリーズの変更は入っていません。tip ツリーや linux-next、再投稿の有無は確認できていません。メインラインに入る時期は書けません。

動画の訂正はありません。

## 5. Zig の標準ライブラリで浮動小数点の変換を書き直し

Zig の標準ライブラリで、浮動小数点数を文字列にする処理と、文字列から読み取る処理が書き直されました。Codeberg の [PR #37793](https://codeberg.org/ziglang/zig/pulls/37793)（std.fmt.float: new floating-point formatting/parsing algorithm）で、作者は Marc Tiehuis 氏、マージは Andrew Kelley 氏です。マージは12月2日（水）21:07（日本時間）で、master に入りました。リリース済みの版にはまだ含まれていません。変更は20ファイル、2,777行の追加、4,465行の削除です。

新しい実装は、Russ Cox 氏が1月19日に公開した [Floating-Point Printing and Parsing Can Be Simple And Fast](https://research.swtch.com/fp) の手法が下敷きです。Cox 氏の記事は、近似値を求める unrounded scaling という演算の上に、固定桁の表示、読み取り、最短表現の表示を組み立てます。Cox 氏は1月の記事で、この Go のコードが何らかの形で Go 1.27（2026年8月の予定）に入ると見込んでいました。Go 1.27 に採用されたかどうかは確かめられていません。旧実装は、PR の差分では、表示が Ryū、読み取りが Eisel-Lemire でした。

速さの数字は、PR の本文に作者が書いた測定です。環境は AMD Ryzen 5 5600X、ビルドは ReleaseFast で、比較の相手は同じ PR の旧実装です。PR に載っているのは、作者による1回の実行（`--iters=1`、`--samples=1000`）の結果で、第三者による再現は確かめていません。

- f64 の最短表現の表示は、新しい実装が 14.49ns、旧実装が 28.64ns で、約2倍です。f64 の最短表現の読み取りは 16.50ns 対 19.09ns で、約1.2倍にとどまります。
- f128 の読み取りは、新しい実装が 120.47ns、旧実装が 1,117,267.61ns で、比は約9,274倍です。動画の「約9300倍」は、この値を丸めたものです。PR の説明では、f64 より大きい型の読み取りは、旧実装では常に遅い多倍長整数のフォールバックを通っていました。
- バイナリサイズは、f64 のエンジンをサイズ優先でビルドしたとき、新しい実装が 10.6KiB、旧実装が 30.4KiB で、約65%小さくなります。

テストについて、PR は、f16 と f32 は旧実装と全通りで突き合わせ、f64、f80、f128 は旧実装に対してファズテストを行ったと書いています。

出力は変わる場合があります。PR のテストの期待値には、丸めの境界のケースのほか、16進出力や、桁数を指定した全桁表示の変更も含まれています。作者は、API は互換になるように書いたが、見落としがあれば知らせてほしい、と書いています。ただし、`std.fmt.float` の内部の関数のいくつかは、なくなるか名前が変わります。`{d}` や `parseFloat` の呼び出し方はそのままでも、文字列の完全一致で比べているテストは結果が変わりうるので、更新時に確認が必要です。内部の関数を直接呼ぶコードも同様です。

動画の訂正です。

- 動画では、旧実装が難しいケースで多倍長整数の計算に逃げていた、と話しました。PR の本文では、f64 より大きい型の読み取りは、旧実装では常に多倍長整数のフォールバックを通っていました（[PR #37793](https://codeberg.org/ziglang/zig/pulls/37793)）。
- 動画では、Russ Cox 氏が Go での採用を発表している、と話しました。Cox 氏の1月の記事は、この Go のコードが Go 1.27 に入ると見込む、と書いているだけで、採用の発表ではありません（[Cox 氏の記事](https://research.swtch.com/fp)）。
- 動画では、3.1415 の丸めの例を、型を言わずに紹介しました。PR のテストで期待値が直ったのは、f32 の 3.1415（実際の値は 3.141499996…）を3桁に丸める場合です。f64 の 3.1415 は 3.1415 よりわずかに大きい値なので、3桁に丸めると 3.142 が正しくなります（[PR #37793](https://codeberg.org/ziglang/zig/pulls/37793)）。

## まとめ

5本を作り直しの話としてくくったのは書き手の考察です。そのうえで、使う側が確かめる点を、各節の一次ソースの記述の範囲で拾いました。

- WireGuard: PSK を使うなら、両端に同じ 256 ビットの鍵を、安全なオフラインの手段で渡す。設定の手順は [wg(8)](https://man7.org/linux/man-pages/man8/wg.8.html) を見る。v2 の仕様と時期は未公表。
- Athena: Preview の対象は5リージョンで、Preview の間は新しいワークグループの既定が DuckDB になる。既存のクエリは書き換えが要る場合があるので、自分のクエリで確かめる。本番は正式リリースまで Athena version 3 に置くよう、AWS が勧めている（[FAQ](https://aws.amazon.com/athena/faqs/)）。
- Mastodon: 更新前に、Ruby 4.0、Node 24 以上、Redis 7.2 以上などの要件を確かめる。手順は 4.7.6 以降が前提で、ゼロダウンタイムでの移行は 4.7 系からに限られる。4.7 系に留まる場合の修正版は 4.7.7（[リリースノート](https://github.com/mastodon/mastodon/releases/tag/v5.0.0)）。
- x86 の syscall dispatch: 確認時点ではメインラインに未反映。カバーレターによると、このシリーズが入ると、IBT 対応のハードウェアでは `sys_call_table[]` を使った呼び出しが失敗する。取り込まれた後は、自分で使っているモジュールの挙動を確かめる（書き手の助言です）。
- Zig: 文字列の完全一致で浮動小数点の出力を比べているテストは、更新時に確認する。`std.fmt.float` の内部の関数を直接呼んでいるコードも確認する（[PR #37793](https://codeberg.org/ziglang/zig/pulls/37793)）。

## 参考リンク

- [Donenfeld 氏のメール（WireGuard のメーリングリスト）](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)
- [WireGuard の論文](https://www.wireguard.com/papers/wireguard.pdf)
- [wg(8)](https://man7.org/linux/man-pages/man8/wg.8.html)
- [Anthropic の formal-math: lattices](https://github.com/anthropics/formal-math/tree/main/lattices)
- [CIRG の声明](https://cirg.org/statements/1/)
- [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)
- [Amazon: Athena と DuckDB](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries)
- [Amazon Athena の FAQ](https://aws.amazon.com/athena/faqs/)
- [DuckLabs の技術ブログ: DuckDB Scales](https://ducklabs.com/news/2026/12/01/duckdb-scales/)
- [Mastodon 5.0 の公式ブログ](https://blog.joinmastodon.org/2026/12/mastodon-5.0/)
- [Mastodon v5.0.0 のリリースノート](https://github.com/mastodon/mastodon/releases/tag/v5.0.0)
- [GHSA-5j82-r5fw-73xp](https://github.com/mastodon/mastodon/security/advisories/GHSA-5j82-r5fw-73xp)
- [x86: Harden syscall dispatch（カバーレター）](https://lists.openwall.net/linux-kernel/2026/11/02/1400)
- [Zig の PR #37793](https://codeberg.org/ziglang/zig/pulls/37793)
- [Russ Cox 氏の記事](https://research.swtch.com/fp)

（2026/12/04 Linux・OSSトレンド）
