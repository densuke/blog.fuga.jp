---
title: "PHP の Critical 5件、構成が条件に当たるかを確かめる（2026/12/18 Linux・OSSトレンド）"
date: 2026-12-18T00:00:00+09:00
draft: false
tags: ["セキュリティ", "CVE", "CISA KEV", "Fortinet", "FortiWeb", "PostgreSQL", "PgBouncer", "X.Org", "Wayland", "AIエージェント", "PHP"]
categories: ["Linux・OSSトレンド"]
---

## はじめに

PHP を動かしているなら、8.2.37、8.3.38、8.4.29、8.5.14、8.6.1 のいずれかへ更新し、あわせて自分の構成が Critical 5件の条件に当たるかを確かめてください。php.net によると、Critical の5件は、既定でない設定か、一般的でない構成を必要とします。同じ動画で扱った FortiWeb は 8.0.6、7.6.10、7.4.14、7.2.13 のいずれか以降、PgBouncer は 1.26.2 が修正版です。

2026年12月18日（金）の動画は、「PHPにCritical 5件! 差分から攻撃される前に FortiWeb・PgBouncerも要確認 2026年12月18日(金)」という題で5本を取り上げました。テーマは「表から見えない門番と裏方こそ、壊れたときの被害がいちばん広い」です。このテーマでくくれるのは、1本目（WAF の FortiWeb）、2本目（接続プーラーの PgBouncer）、5本目（PHP のランタイム）の3本です。3本目の X.Org Server 26.1 と4本目の Opensky は、このテーマとは別の話です。3本をテーマで結ぶのは書き手の考察で、各節では一次ソースの記述に戻ります。

確認時点は2026年12月18日（日本時間）で、動画は12月17日 21:05 UTC（日本時間 12月18日 6:05）に公開されました。今回、放送内容に訂正はありません。5本とも、節の末尾に「動画の訂正はありません。」と書いています。

{{< youtube "bSrL3d4uuBc" >}}

## 1. FortiWeb の認証回避 CVE-2026-142383

Fortinet は2026年12月9日（水）に、[FG-IR-26-280](https://fortiguard.fortinet.com/psirt/FG-IR-26-280)で、FortiWeb の GUI にパストラバーサル（CWE-22）の脆弱性があると公表しました。Fortinet の説明は、リモートの未認証の攻撃者が認証を回避し、管理者として任意の要求を実行できる可能性がある、というものです。アドバイザリは2026年12月14日に影響版の記載を更新しています。一次ソースが書いているのは認証回避までで、リモートコード実行とは書いていません。

- CVSS: 3.1 で 9.8（Critical）です。採点は Fortinet で、[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142383) では Secondary の扱いです。NVD 自身の採点は確認時点でありません。
- 影響版と修正版: 8.0.2〜8.0.5 は 8.0.6、7.6.5〜7.6.9 は 7.6.10、7.4.10〜7.4.13 は 7.4.14、7.2.12 は 7.2.13 以降です。Fortinet のアドバイザリに、アップグレード以外の対処は書かれていません。
- 条件: 悪用に必要なのは管理画面（GUI）に届くことです。管理画面がインターネットから届くかを確かめるのは、書き手の助言です。
- 前回との関係: 2025年11月に KEV へ追加された CVE-2025-64446 の修正版は、今回の影響版の最小の版と一致します。前回の対策を済ませた環境でも、今回の修正版への更新が要ります。
- KEV: [CISA の KEV カタログ](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-142383)への追加は12月16日（水、米国の日付）、期限は12月19日（土）です。根拠は [BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) で、期限は連邦文民行政機関向けです。BOD 26-04 は BOD 22-01 を置き換えたものです。
- 観測（Lava）: セキュリティベンダーの [Lava](https://lava.security/blog/fortiweb-cve-2026-142383-exploited-in-the-wild) は、自社のハニーポット1台で12月15日（火）に最初の悪用を観測したと書きます。アドバイザリの公表から6日後です。オンラインにしてから24時間以内に8つの送信元が来て、最初の1つは2時間以内でした。一方、Fortinet のアドバイザリは、12月14日の更新版の時点で "Known Exploited" が No でした。
- 侵入後（Lava）: Lava が記録した1件では、侵入者が管理者アカウントを作り、そのアカウントで2時間半以上ログインしていました。設定のバックアップ全体も取得しています。Lava は、バックアップに管理者のパスワードのハッシュ、ディレクトリやバックアップ用アカウントのパスワード、保護対象サイトの TLS 秘密鍵が入ると書きます。パッチを当てても、すでに作られたアカウントは消えません。
- 対処（Lava の勧告）: 管理画面をインターネットから外し、管理者ごとに Trusted Hosts を設定します。見覚えのない管理者を消します。見つかった場合は設定が持ち出されたと見て、保存されている認証情報を変更し、秘密鍵を持つ証明書を再発行する、という勧告です。Fortinet の指示ではありません。
- PoC: Lava は、公開された PoC が12月13日（日）ごろに現れたと書きます。所在は書きません。
- 発見の経緯: Fortinet は、Product Security チームが社内で、AI モデルの Claude Mythos を使って見つけたと書いています。

動画の訂正はありません。

## 2. PgBouncer 1.26.2 の10件のセキュリティ修正

PgBouncer は2026年12月15日（火）に、1.26.2 を公開しました。[changelog](https://www.pgbouncer.org/changelog.html#pgbouncer-126x)のリリース名は "Ten for the price of one" で、CVE-2026-145678 から CVE-2026-145687 までの10件を直しています。10件とも CVSS 3.1 で、採点は PostgreSQL の CNA です。NVD の分析は、確認時点で未了です。GitHub Advisory Database のラベルでは、critical が4件、high が4件、medium が2件です。

- CVE-2026-145678（9.1）: auth_query が NULL のパスワードを返したとき、PgBouncer が文字列 md5 をそのロールのパスワードとして保存し、有効として受け入れます。標準の auth_query では期限切れのロールが、どの auth_query でもパスワードを持たないロールが、対象になります。ロール名を知る未認証の攻撃者が、そのロールとしてログインできる可能性があります。影響は 1.6.0〜1.26.1 で、1.6 は2015年8月1日のリリースです。「md5」は小文字で、一次ソースもそう書いています。
- CVE-2026-145679（9.8）: auth_type が hba で、LDAP のルールを含む HBA ファイルを使うとき、レプリケーション接続で誤った HBA ルールを確認します。auth_file に項目のないユーザーとして、未認証でログインできる可能性があります。影響は 1.25.0〜1.26.1 です。
- CVE-2026-145680（9.8）: auth_type が scram-sha-256 で、保存されたパスワードが空のユーザーに、空のパスワードの SCRAM ログインが成功します。1.26.2 より前が対象です。
- CVE-2026-145683（9.9、10件で最も高い値）: transaction pooling または statement pooling で、クライアントがパケットを転送している途中にサーバー接続がプールに戻ります。残りが別の接続に流れ、別のユーザーとして別のデータベースで SQL が実行されます。前提は、有効なログインを1つ持つクライアントです。既定の session pooling は対象外です。
- 残りの6件: CVE-2026-145681（8.5）、145682（8.8）、145684（8.4）、145686（7.5）が high、145685（5.9）と 145687（5.9）が medium です。メモリまわりの不具合のほか、auth_query の使用時にクライアントのクエリが auth_user の権限で動く件（[CVE-2026-145682 の GHSA](https://github.com/advisories/GHSA-2gv9-m74x-xv5m)）も含みます。影響版と条件は CVE ごとに違うので、各 GHSA で確かめてください。
- 前の版: 9月23日の 1.26.0 と10月14日の 1.26.1 にも、3件ずつ CVE の修正がありました。
- 回避策: 一次ソースに、回避策の記述はありません。PgBouncer の告知は、すべての利用者にアップグレードを求めています。コンテナで使っているなら、イメージの版も確かめます。PgBouncer を内部で使うマネージドサービスは、提供元の案内を確かめるのが無難です。これは書き手の助言です。

動画の訂正はありません。

## 3. X.Org Server 26.1.0

X.Org Server 26.1.0 は、2026年12月16日 17:40 UTC（日本時間 12月17日 2:40）に、Alan Coopersmith 氏が [xorg-announce で告知](https://lists.x.org/archives/xorg-announce/2026-December/003775.html)しました。メールは、前回のメジャーリリースから5年と書きます。前回の 21.1.0 のタグは2021年10月27日で、21.1 系はその後も保守版が出ており、最終は2026年11月10日の 21.1.26 です。

- ビルド: Autoconf と Automake が削除され、Meson だけになりました。Meson は 1.0.0 以上が要ります。プロジェクト名は xserver から xorg-server に変わりました。
- XWayland: xorg-server のリポジトリから外れました。「Drop XWayland DDX」のコミットで、2万1657行が削除されています。Xwayland 26.1.0 は、同じ12月16日（13:58 UTC）に別の[告知](https://lists.x.org/archives/xorg-announce/2026-December/003774.html)で出ました。26.1.0 の対象は Xorg、Xephyr、Xnest、Xvfb、Xwin、Xquartz です。
- 既定の変更: バイトオーダーの違うクライアントの接続と、フォントサーバーへの接続は、既定で無効になりました。必要な場合に再び有効にする方法は、一次ソースで確かめてください。Fedora は Fedora 38 で、バイトオーダーの違うクライアントを既定で拒否する変更を先に入れています。
- ドライバ: ABI の版が上がりました。ABI_VIDEODRV_VERSION は 25.2 から 28.0、ABI_XINPUT_VERSION は 24.4 から 26.0、ABI_EXTENSION_VERSION は 10.0 から 11.0 です。ABI が合わないドライバは読み込まれないので、使っているドライバの対応状況は、更新の前に確かめる必要があります。個別のベンダーの状況は、一次ソースでは確かめられていません。
- SECURITY.md: 削除されておらず、2026年12月9日（水）に改訂されました。原文は、サーバーのクラッシュが情報漏えいや権限昇格につながらない場合は、セキュリティ問題として扱わない、という趣旨です。
- そのほか: BSD 系で DRM のプラットフォームが追加され、XQuartz は X11 のウィンドウをアクセシビリティ機能から操作できるようになりました。

12月9日の SECURITY.md の改訂は、[xorg-server-26.1.0 のタグ](https://gitlab.freedesktop.org/xorg/xserver/-/blob/xorg-server-26.1.0/SECURITY.md)で読めます。

動画の訂正はありません。

## 4. デスクトップ AI エージェント Opensky

Opensky は、声や文字でデスクトップを操作する AI エージェントです。[GitHub のリポジトリ](https://github.com/saadkamal/opensky)で、作者の Saad Kamal 氏が MIT ライセンスで公開しています。README は、OpenAI の Skydive の代替だと位置づけています。確認時点の版は v0.9.1（12月17日 17:46 UTC、日本時間 12月18日 2:46）で、Electron で作られています。

- 接続先: 設定には4つあります。ChatGPT へのサインイン、手元のモデル、各社の API キー、自前のサーバーです。
- 手元のモデル: Mac と Windows では、Qwen3-VL 2B を手元で動かす設定があります。1.9 GB を1回ダウンロードします。README は、この設定では音声も画面も手元の外に出ない、と書きます。音声認識の Whisper も Mac と Windows には同梱です。Linux のアプリには、音声認識が入っていません。Linux で手元のモデルを使う手順は、[docs/local.md](https://github.com/saadkamal/opensky/blob/main/docs/local.md)にあります。
- 画面の送り方: 基本は、必要なときにスクリーンショットを送ります。ライブ会話のモードでは、止めるまで音声と主画面が、選んだ AI の提供元に送られます。
- 操作の安全面: モデルの返事から操作が動くのは、tool_calls で返ってきた場合だけです。平文の返事に書かれた内容では動きません。README では、トラブル対処の節にある説明です。簡単な組み込みコマンドはモデルを呼びません。クリックや文字入力は、設定によって承認が要ります。
- 速度: README には、作者の Mac で、手元の Whisper と ChatGPT の接続を使い、スクロールが約266ミリ秒だったとあります。画面を持たない Electron のテスト用ウィンドウで測った値で、README 自身が、どちらのアプリが速いかは言えないと書いています。
- Linux: [docs/linux.md](https://github.com/saadkamal/opensky/blob/main/docs/linux.md)によると、0.9.1 の Linux x64 は X11 と、Omarchy の Hyprland に対応します。GNOME の Wayland は、デスクトップポータルを使います。
- Skydive: OpenAI の[告知](https://openai.com/index/meet-skydive/)は2026年12月14日付で、macOS の ChatGPT デスクトップアプリで使えます。[ヘルプ](https://learn.chatgpt.com/docs/features/skydive)によると、対象は macOS 26 以降で、音声モードでは画面の映像と音声をリアルタイムでモデルに送ります。提供の対象は Pro（欧州経済領域・英国・スイスを除く）と Business Premium の利用者です。

画面を操作するエージェントが、Wayland で一手間かかるという見方は、書き手の連想です。X.Org の節とつなげて読むときの参考にしてください。

動画の訂正はありません。

## 5. PHP のセキュリティリリース（Critical 5件）

[php.net](https://www.php.net/archive/2026.php)は、2026年12月16日（水）に、Critical を含むセキュリティリリースを予告しました。12月17日（木）に、8.2.37、8.3.38、8.4.29、8.5.14、8.6.1 が公開されています。GitHub の公開は日本時間 12月17日 23時台です。修正は15件で、php-src の GHSA のラベルでは Critical が5件、High が3件、Moderate が7件です。CVSS は 4.0 で、採点は php-src の GHSA です。Critical は4件が 9.2、CVE-2026-151070 が 9.3 です。

php.net の予告は、Critical について "require either non-default configuration or uncommon setups" と書きます。Critical の条件は、次のとおりです。

- CVE-2026-150691（JIT）: JIT を有効にしていて、複数の PHP プロセスが1つの OPcache を共有するサーバーが条件です。JIT は既定で無効です。[GHSA](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m)は、コマンド実行は実証されていないが、可能だと考える必要がある、と書きます。opcache.jit=disable か opcache.jit_buffer_size=0 で、問題はなくなると書いています。
- CVE-2026-150630（mod_php）: Apache 組み込みの mod_php が対象で、PHP-FPM と PHP-CGI は対象外です。virtual() か SSI で PHP を読み込み、その include が中断される場合です。GHSA は、すべての virtual() の使い方に当てはまる攻撃ではない、と書きます。
- CVE-2026-151113（mod_php）: PHP が処理する ErrorDocument などへの内部リダイレクトが関わります。PHP のエラーページを設定しただけで、悪用できるとは限りません。PHP-FPM と PHP-CGI は対象外です。
- CVE-2026-151070（MySQLnd）: 接続の文字コードが gb18030 の場合です。接続で文字コードを選ばず、サーバーの既定が gb18030 の場合も含みます。utf8mb4 など gb18030 以外は影響を受けません。gbk、big5、sjis、cp932 は正しくエスケープされます。
- CVE-2026-128988（シェルのエスケープ）: GBK、GB18030、Big5、Shift_JIS 系のように、後続バイトに ASCII を含む文字コードが条件です。mail() の第5引数や、escapeshellcmd() の出力を実行する場合に関わります。PHP とシェルの両方が C か UTF-8 のロケールなら、GHSA の実証した発火条件は当てはまりません。

コマンド実行の実証の程度は、CVE ごとに違います。High の3件は、CVE-2024-8928（8.7。中断されたリクエストの一時ファイルが残り、ディスクを埋める可能性。CGI、FPM、LiteSpeed が対象で、アップロードは既定で有効）、CVE-2026-150739、CVE-2026-150185 です。年が他と違う CVE-2024-8928 の番号は、GHSA と ChangeLog のとおりです。

- 悪用: 確認時点（2026年12月18日、日本時間）で、今回の CVE は [CISA の KEV カタログ](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)にありません。php.net の告知と GHSA にも、悪用の記述はありません。悪用がないとは言い切れません。
- 差分: 修正が公開されると、直す前後の差分を読めます。今回の PHP の修正について、差分からの攻撃が確認されたわけではありません。動画の題の「差分から攻撃される前に」は、この一般論の話で、AI で手口を割り出すのが手軽になった、という見方は書き手の考えです。
- 8.2: セキュリティサポートは、[supported-versions](https://www.php.net/supported-versions.php)で2026年12月31日（木）までです。php.net は、この日を過ぎると修正が出ないと書いています。8.2.37 が最後のパッチだとは、公式に明言されていません。
- 配布: Docker の公式 php イメージでは、8.2〜8.6 の修正版のタグが、日本時間 12月18日 1:06〜4:05 に更新されました。Debian では bookworm が 8.2.37、trixie が 8.4.29 で修正済みです（[Debian のトラッカー](https://security-tracker.debian.org/tracker/CVE-2026-151070)）。ほかのディストリビューションやホスティングは、確かめていません。

動画の訂正はありません。

## まとめ

実務で確かめる点を、一次ソースの範囲で挙げます。

- FortiWeb: 8.0.6、7.6.10、7.4.14、7.2.13 のいずれか以降へ更新します（[FG-IR-26-280](https://fortiguard.fortinet.com/psirt/FG-IR-26-280)）。KEV の期限は12月19日です。管理画面がインターネットから届くか、見覚えのない管理者がいないかも確かめます。後者は Lava の勧告です（[Lava](https://lava.security/blog/fortiweb-cve-2026-142383-exploited-in-the-wild)）。
- PgBouncer: 1.26.2 に更新します（[changelog](https://www.pgbouncer.org/changelog.html#pgbouncer-126x)）。auth_query の使用の有無と、transaction pooling か statement pooling かを、CVE の条件と照らします。
- X.Org Server: 26.1.0 への更新の前に、使っているドライバの ABI の対応を確かめます（[告知](https://lists.x.org/archives/xorg-announce/2026-December/003775.html)）。
- Opensky: 0.9 系なので、試すときは手元のモデルか、送られる範囲を確かめてからにします（[SECURITY.md](https://github.com/saadkamal/opensky/blob/main/SECURITY.md)）。
- PHP: 各ブランチの修正版へ更新します。更新できないときは、Critical 5件の条件に、自分の構成が当たるかを照らします（[php.net](https://www.php.net/archive/2026.php)）。8.2 のサポートは12月31日までです（[supported-versions](https://www.php.net/supported-versions.php)）。

## 参考リンク

- [Fortinet PSIRT: FG-IR-26-280](https://fortiguard.fortinet.com/psirt/FG-IR-26-280)
- [CISA: BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk)
- [PgBouncer: changelog](https://www.pgbouncer.org/changelog.html#pgbouncer-126x)
- [xorg-announce: X.Org Server 26.1.0](https://lists.x.org/archives/xorg-announce/2026-December/003775.html)
- [Opensky: リポジトリ](https://github.com/saadkamal/opensky)
- [php.net: 2026年のニュース](https://www.php.net/archive/2026.php)

（2026/12/18 Linux・OSSトレンド）
