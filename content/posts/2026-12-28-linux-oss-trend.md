---
title: "コンテナからホストの root へ、Proxmox VE の CVE-2026-157312（2026/12/28 Linux・OSSトレンド）"
date: 2026-12-28T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "Proxmox", "仮想化", "NixOS", "systemd", "KDE", "Plasma", "Bazel", "Rust", "Freenet", "P2P"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

Proxmox VE 9 でコンテナのコンソールを他の人に使わせているなら、spiceterm を 3.4.3 以降、vncterm を 1.9.3 以降に更新します。CVE-2026-157312 は、コンソールを開ける権限（VM.Console）を持つ利用者が、ホストの root でコマンドを実行できる脆弱性です。

2026年12月28日（月）の動画は、「コンテナの中から ホストのrootへ! BazelのRust化と Freenet 1.0 何を残して作り替える? 2026年12月28日(月)」という題で、5本の話題を扱いました。テーマは「確認を外す、部品を替える、名前を継ぐ。作り替えるときに何を残したかで、その後が変わる」です。このテーマでくくれるのは、1本目（Proxmox VE の端末の初期化）、4本目（Bazel が古い Java の実装を答え合わせに残す）、5本目（Freenet がコードを変えずに互換性の約束を足す）で、動画の締めくくりもこの3本を結び付けています。2本目と3本目は、テーマに無理に入れません。これらをテーマで結ぶのは書き手の考察で、各節では一次ソースの記述に戻ります。

確認時点は2026年12月28日（日本時間）です。一次ソースと食い違った発言の訂正は各節の末尾に書いていて、今回は5本とも訂正はありません。

{{< youtube "wk8KYhMy9rE" >}}

## 1. Proxmox VE の spiceterm（CVE-2026-157312）

Proxmox は、2026年12月22日付けの[セキュリティ告知 PSA-2026-00144-1](https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/)で、spiceterm と vncterm の修正版を出しました。告知は、これらのコンソールに入れる認証済みの攻撃者が、ホストの root としてコードを実行できた、と書いています。xterm.js ベースのコンソールは対象外とされています。

- 原因: [CVE の記録](https://www.cve.org/CVERecord?id=CVE-2026-157312)（CNA は VulnCheck）によると、`init_spiceterm()` に渡る端末のサイズに上限の確認がなく、整数オーバーフロー（CWE-190）でヒープが壊れます。修正の[コミットメッセージ](https://git.proxmox.com/?p=spiceterm.git;a=commit;h=1a4035ceb72160e2fe305219873e62e66bad511f)は、画面の描画側にはサイズを上限に切り詰める処理があるのに、端末の初期化側は切り詰める前の値で呼ばれていた、と説明しています。攻撃の具体的な値や手順は、ここでは書きません。
- 条件: 発見者の John Jean 氏の[アドバイザリ](https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/)は、コンテナのコンソール内のシェルが必要だと書いています。権限は、Proxmox の[マニュアル](https://pve.proxmox.com/pve-docs/chapter-pveum.html)で、VM.Console がコンソールへのアクセス、Sys.Console がノードのコンソールへのアクセスです。標準ロールの PVEVMUser には VM.Console が入っています。
- 深刻度: CVSS は 4.0 で 9.4、3.1 で 9.9 です。この値を付けたのは CNA の VulnCheck で、[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157312) は確認時点で "Awaiting Analysis"、Proxmox の告知には点数がありません。CISA の SSVC の記載は、2026年12月22日時点で Exploitation が "poc" です。
- 時系列: 発見者の年表では、12月17日に Proxmox のセキュリティチームへ報告し、12月22日に修正版と告知が公開されました。修正コミットの作者は Fabian Grünbichler 氏（2026年12月18日作成）で、Thomas Lamprecht 氏が12月22日に取り込んでいます。
- 修正版: spiceterm 3.4.3 と vncterm 1.9.3 です。同じ告知は、両方を合わせて5件の CVE の修正を挙げています。
- 起点: 発見者は、このコードが2013年から spiceterm にあると書いています。2013年10月8日のコミット [ead260d](https://git.proxmox.com/?p=spiceterm.git;a=commit;h=ead260d74d2348610d190cba685fa66e95db2f7c)（件名 "remove unneeded assertion"）は、画面を作る関数の assert（上限を超えたら止める確認）を、上限に切り詰める処理に置き換えました。その切り詰めは画面の側にしかありません。この日から修正の12月22日までは13年2か月です。
- 既定のコンソール: 二次ソースの[StepSecurity の解説](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root)は、コンテナの既定のビューアは xterm.js だが、VM.Console を持つ利用者は API から SPICE のコンソールを直接要求できるので、既定であることは対策にならない、と書いています。
- PVE 8: Proxmox の告知は PVE の版に触れていません。確認時点で、pve-no-subscription リポジトリの bookworm（PVE 8 の Debian）向けには、修正版は無く、spiceterm は 3.3.1、vncterm は 1.8.2 までです。PVE 8 のサポートは、Proxmox の[FAQ](https://pve.proxmox.com/wiki/FAQ)の表で2026年8月に終了しています。PVE 7 のリポジトリは確認していません。

動画の訂正はありません。

## 2. NixOS のノート PC で見つかった、nix-update を名乗るバックドア

NixOS の利用者 yueyinqiu 氏が、2026年10月27日（UTC）に、自分のノート PC で見つけたバックドアを[NixOS Discourse に投稿](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793)しました。以下は、このスレッドの投稿者本人の記述です。

- 見つかったもの: 約12MBの Go 言語の実行ファイルと、nix-update という名前の systemd のサービスとタイマーです。のちの更新で、fwupd.service という名前のユーザー単位のサービスも、正規のサービスが悪用されたのではなく、それ自体が悪意あるプログラムらしい、と書いています（投稿 17）。
- 管理外と判断した根拠: 投稿者は、home-manager の管理下にあるファイルなら Nix ストアへのシンボリックリンクになるはずなのに、これらは通常のファイルだったことから、自分の設定によるものではないと判断しました。発見のきっかけは、投稿には書かれていません。
- 解析: 解析は、投稿者が AI の DeepSeek に頼んだもので、結論は「ligolo-ng の大幅に改造した版」です。スレッド内で、この結論に独立した検証は示されていません。[ligolo-ng](https://github.com/nicocha30/ligolo-ng)自体は、侵入テスト担当者向けのトンネリングのオープンソースツール（GPLv3）で、ツールそのものが悪いわけではありません。
- 通信: 約5分おきの接続は、投稿者が strace の下で実行したときの観察で、3回の接続を約300秒の間隔で試みて終了しました。タイマーの周期が5分だったという記述はありません。
- 検出: 投稿者が貼った結果では、VirusTotal で4社が検出し、ClamAV は検出なしです。検出の分類は社ごとに異なります。
- 時期: ファイルの書き込みは、投稿者の AI エージェントがファイルの時刻から組み立てた推定で、2026年10月22日です。投稿者自身も、それより前に入り込んでいた可能性を書いています。
- 侵入経路: 不明です。投稿者は、bash の履歴、SSH のログイン、cron、プロキシのログ、auditd（当時は未有効）のどれにも手がかりが無かった、と書いています。AI のコーディング支援が使う第三者の中継サービス経由の可能性は、読者の返信から出た仮説の1つです。投稿者は同日の更新で、中継サービスの問題は今のところ見つかっていないが、記憶違いやログの改ざんの可能性は否定できない、と書いています（投稿 11）。
- その後: 投稿者は、11月3日にシステムを入れ直したと書いています（投稿 21）。

自分の環境の点検には、systemd の考え方が使えます。`systemctl --user list-timers` は、呼び出したユーザーのサービスマネージャーのタイマーを一覧にします（[systemctl のマニュアル](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)）。ユーザー単位のユニットは、[systemd.unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)の表のとおり、`~/.config/systemd/user` などホームの下に置けます。知らない名前を見つけたら、起動しているファイルの場所まで確かめます。これは一般的な注意で、この件の一次ソースの助言ではありません。

動画の訂正はありません。

## 3. KDE の Union・Ocean と、Tokamak の提案

KDE は、アプリの部品、Plasma のパネルなどの見た目を、別々の仕組みで決めてきました。Niccolò Venerandi 氏の[2025年2月の記事](https://thelibre.news/the-future-of-kde-styling-and-design/)は、アプリは QStyle（C++）、Plasma は Plasma Theme（SVG）、Qt Quick のアプリは QML と、3層に分かれていると説明しています。これをまとめ直すのが Union で、見た目の入力、共通の抽象、出力の3段で作られています。

- Union の現状: [Plasma 6.8 の告知](https://kde.org/announcements/plasma/6/6.8.0/)（2026年10月14日）は、4か月前の 6.7 が Union のアルファ版を含み、6.8 がベータ版で Qt Widgets のアプリにも対応した、と書いています。システム設定のアプリケーションスタイルで "Breeze (Union)" を選べますが、既定で使う段階にはまだ達しておらず、見た目は従来の Breeze とほぼ同じです。
- 目標: KDE の2026〜2028年の目標のひとつが、[Next Generation Styling for KDE](https://invent.kde.org/teams/goals/goal-setting/2026/-/work_items/3)です。成功条件は、Ocean のスタイルが全体に正しく適用されたリリースを出すことと、利用者が CSS でスタイルを作って共有できることの2つです。担当は Arjen Hiemstra 氏、Akseli Lahtinen 氏、Andy Betts 氏の3名です。この目標は、[Akademy 2026](https://akademy.kde.org/2026/)（オーストリアのグラーツ、9月19日〜24日）で発表されました。
- Ocean: Andy Betts 氏の[記事](https://planet.kde.org/andres-betts-2026-05-31-what-even-is-ocean/)は、Ocean を Plasma デスクトップ向けの新しいグラフィックデザインの基盤と位置づけ、色や文字、影、ぼかしの段階をデザインシステムとして宣言する、と書いています。設計作業の場は、[2025年10月25日の告知](https://anditosan.wordpress.com/2025/10/25/plasma-design-system-leaps-forward-with-migration-to-penpot/)で Penpot への移行が告知されました。
- Tokamak: Venerandi 氏が[2026年12月24日に公開した提案](https://thelibre.news/a-proposal-for-a-new-kde-styling-system/)です。本人が個人の提案と書き、"Nothing from the Tokamak branches has been submitted to KDE yet"（Tokamak のブランチから KDE へ提出されたものはまだない）とも書いています。ライトとダークの配色で、アプリのウィンドウ47枚と Plasma の画面29枚のモックアップがあります。面の素材は、不透明な Pastel、ポップアップなどの一時的な面の Frost、クリックやタッチで操作する要素の Glaze、背後をぼかす Veil の4種類です。Glaze は、ポインターから光が当たり、近づくと反応します。この拡張は、Venerandi 氏の自分のブランチで動いているもので、試すには KDE Linux のイメージである Tokamak ISO を使います。

動画の訂正はありません。

## 4. Bazel の Project Skymetal

2026年11月19日（UTC。日本時間では11月20日）に、bazelbuild/bazel の[issue #32824](https://github.com/bazelbuild/bazel/issues/32824)、"Project Skymetal: Incrementally porting Bazel from Java to Rust" が立てられました。筆者は meisterT 氏です。以下は、この issue 本文の記述です。

- 動機: Java と JVM は20年にわたって Bazel を支えてきたが、大きなモノレポでは JVM のメモリモデルの限界に当たっている、と書いています。1回のビルドで数百GBの短命な割り当てが生じること、ガベージコレクションの CPU と停止時間、オブジェクトごとのヒープの管理情報を挙げています。
- 目標値: 早期の試作に基づき、ほとんどのアクションがリモートキャッシュに当たるビルドで、ピークのプロセス RSS を50%以上、CPU 時間と経過時間を25%以上減らすことを目指す、と書いています。目標であって、達成した値ではありません。移す部分が増えるほど、削減が積み上がるとも書いています。
- 方針: ほぼ挙動を保つ移植で、Build API と Starlark の意味は変えません（使われていない古いフラグとコードの経路の整理を除く）。通常の機能開発も止めません。最終形は、Bazel から JVM をなくすことです。
- 順序: PathFragment、Label、Artifact、NestedSet などの基盤の型を、共通のオフヒープのメモリ配置と合わせて早い段階で移し、続いて Starlark の評価、そのほかの部品を移します。Skyframe に着手する時期は、議論中と書いています。
- 作り方: 移した型は Rust のオフヒープのメモリに1つだけ置き、`#[repr(C)]`（[Rust の型配置の文書](https://doc.rust-lang.org/reference/type-layout.html)にある C 互換の配置）で各フィールドのバイト位置を固定します。Java 側は、ネイティブのアドレスを持つ薄い包みで、同じ位置を直接読みます。
- 段階的に進める理由: 20年分の利用者の振る舞いへの依存があり、一括の書き換えは Google にとって危険すぎる、と書いています。Java の実装を、継続的な正解の基準（ground-truth oracle）として使える点も挙げています。新しい部分は、段階的な機能フラグの下で出します。
- 言語の選定: issue は、Go は大きなヒープでの GC のオーバーヘッドが残り、Zig はこの規模と寿命のコードには安定性がまだ足りない、と書いています。C++ は、Skyframe が多数のスレッドで巨大な DAG を並行に評価するため、データ競合やイテレーターの無効化などの不具合を抑えにくい、とします。Rust は、決定論的なメモリの回収と、コンパイル時のスレッドとメモリの安全性が得られる、とします。

確認時点で、完了時期の記載はありません。筆者は2026年11月19日のコメントで、基礎が固まるまで Skymetal に関する PR は送らないよう、コミュニティに求めています。

動画の訂正はありません。

## 5. Freenet 1.0

Freenet の v1.0.0 は、[リリースノート](https://github.com/freenet/freenet-core/releases/tag/v1.0.0)の公開時刻が2026年12月25日 15:58（UTC。日本時間では12月26日 0:58）です。リリースノートは、"1.0.0 is the same code as 0.2.181, apart from the version number"（版番号を除いて 0.2.181 と同じコード）と書いています。0.2.181 は12月24日（UTC）に、実際のネットワークで先に動かすために出されました。

- 1.0 の意味: Ian Clarke 氏の[告知](https://freenet.org/about/news/freenet-1-0/)は、1.0 を、アプリケーション向けの後方互換性の約束と書いています。コントラクトとデリゲートのインターフェースの改善は続けるが、ネットワーク上にすでにあるコントラクトとの互換性を保つ形で行う、という内容です。リリースノートは、1.0 は alpha 段階の終わりで、Freenet が完成したという意味ではない、と書き、告知は多くの点でまだ実験的だと認めています。
- 沿革: [沿革のページ](https://freenet.org/about/history/)によると、1999年にエディンバラ大学で元の Freenet の開発が始まり、2019年に後継（内部名 Locutus）の開発が始まりました。2023年3月に、元のコードベースは Hyphanet という独立したプロジェクトに分かれ、Locutus が Freenet に改称されました。[FAQ](https://freenet.org/about/faq/)は、新しい Freenet は根本的な再設計で、古い Freenet との互換性はない、と書いています。
- 設計: FAQ は、以前の版を分散ハードドライブ、現在の版を分散コンピューターにたとえています。[ホワイトペーパーのソース](https://github.com/freenet/paper-1)によると、コントラクトは WebAssembly のモジュールで、デリゲートは利用者の端末で動いて秘密の状態を持ちます。ピアとコントラクトにはリング上の位置があり、コントラクトの状態は、その位置の近くのピアが複製して持ちます。更新の併合は、順序や重複によらず同じ結果になる性質を持ちます。苦手なものとして、同じ残高の二重の使用を防ぐような、厳密に順序づけられた取引を挙げています。
- アプリ: 告知は、Freenet 上の発見用ディレクトリ Atlas で、180を超えるアプリを見られる、と書いています。例として、グループチャットの River、共同のピクセルキャンバスの FreePlace などが挙がっています。
- 匿名性: リリースノートは "Freenet does not make you anonymous." と書いています。FAQ は、現在の版に匿名性は組み込まれておらず、必要なら Freenet 上のサービスとして各アプリが選ぶ、と説明しています。
- 既知の制限: リリースノートによると、小さな更新はたいてい数秒で届きますが、小さな試験用の更新の約40分の1は6〜8分かかりました。50MB の上限に近い更新は、1時間以上かかることがあります。

動画の訂正はありません。

## まとめ

実務で確かめておきたい点を挙げます。いずれも一次ソースが書いている範囲です。

- Proxmox VE: spiceterm が 3.4.3 以降、vncterm が 1.9.3 以降かを、[告知](https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/)の修正版と照らして確かめます。権限は、`pveum acl list`、`pveum role list`、`pveum user list` で見られます（[pveum のマニュアル](https://pve.proxmox.com/pve-docs/pveum.1.html)）。VM.Console と Sys.Console を持つ利用者が、そのホストの root を任せられる相手かを見直します。発見者も、コンソールの権限はホストを信頼できるアカウントに限るべきだと書いています。
- ユーザー単位の systemd: `systemctl --user list-timers` で、自分が把握していないタイマーが無いかを見ます。[systemctl のマニュアル](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)に説明があります。
- KDE: Plasma 6.8 では、Union のベータ版を[告知](https://kde.org/announcements/plasma/6/6.8.0/)にある手順で試せます。Tokamak は個人の提案で、KDE にはまだ提出されていません。
- Bazel: 完了時期は出ていません。[issue](https://github.com/bazelbuild/bazel/issues/32824)の動きを追います。
- Freenet: 現在の Freenet に匿名性は組み込まれていません。[リリースノート](https://github.com/freenet/freenet-core/releases/tag/v1.0.0)の既知の制限を確かめてから使います。

動画の締めくくりで案内した、Linux カーネルの14年前の不具合を取り上げた2026年12月25日（金）の回の記事は、[こちら](/posts/2026-12-25-linux-oss-trend/)です。

## 参考リンク

- [Proxmox のセキュリティ告知 PSA-2026-00144-1](https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/)
- [CVE-2026-157312（CVE の記録）](https://www.cve.org/CVERecord?id=CVE-2026-157312)
- [NixOS Discourse: Found a backdoor on my NixOS laptop](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793)
- [A proposal for a new KDE styling system（thelibre.news）](https://thelibre.news/a-proposal-for-a-new-kde-styling-system/)
- [bazelbuild/bazel issue #32824](https://github.com/bazelbuild/bazel/issues/32824)
- [Freenet v1.0.0 のリリースノート](https://github.com/freenet/freenet-core/releases/tag/v1.0.0)
