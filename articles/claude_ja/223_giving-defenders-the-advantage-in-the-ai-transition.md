---
date: '2026-12-11'
final_url: https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition
number: 223
selector_used: article
slug: giving-defenders-the-advantage-in-the-ai-transition
source_url: https://claude.com/blog/giving-defenders-the-advantage-in-the-ai-transition
title: Giving defenders the advantage in the AI transition
title_ja: AI への移行期において防御側に優位性をもたらす
---

AI は、攻撃者と防御者の双方にとって加速装置となりつつあります。最近、研究者たちは AI を使って、世界のウェブサイトの大半を支えるソフトウェアに潜む脆弱性 [PHP2Shell](https://calif.io/php2shell/#writeup) を発見しました。世界中のセキュリティチームが、急いでそのパッチ適用にあたりました。

パッチ適用は当然ながら多くのセキュリティチームの最優先事項となっていますが、新たな脅威に備えるためにチームが取るべき数多くの対策の 1 つにすぎません。私たちが[ポスト量子暗号に関する共同声明](https://www.anthropic.com/news/joint-statement-cryptography)で説明したとおり、組織のデータを守る暗号技術にも注意を払う必要があります。

攻撃者と防御者の力関係はまだどちらにも傾きうる状況ですが、防御者には確かな優位性があります。防御者は自分たちのシステムを熟知しており、AI を使って、誰かに悪用される前にセキュリティ上の隙を見つけて塞ぐことができます。こうした隙の多くは、ますます強力になる AI によって発見されつつありますが、実はずっと前から存在していたものであり、既存のセキュリティ管理策を強化することで対処できます。

私たちは、お客様やより広いセキュリティコミュニティと協力して支援に取り組んでいます。シリーズの第 1 回となる本記事では、防御者が今日から取れるステップを紹介します。

## ここに至るまで

2025 年 9 月、私たちは防御的サイバーセキュリティへの AI 活用に関する取り組みを初めて[紹介](https://www.anthropic.com/research/building-ai-cyber-defenders)しました。今年、リリース前のテストにおいて、Claude Mythos Preview はすべての主要なオペレーティングシステムとすべての主要なウェブブラウザで[ゼロデイ脆弱性](https://red.anthropic.com/2026/mythos-preview/)を発見し、悪用しました。私たちは、同様の能力がいずれ広く普及すると予想していたため、[Project Glasswing](https://www.anthropic.com/glasswing) を通じてこのモデルへのアクセスを制限し、防御者に先行する時間を与えました。

![Claude Sonnet 4.6、Claude Opus 4.6、Claude Mythos Preview による Firefox JavaScript シェルのエクスプロイト試行を示す積み上げ棒グラフ。エクスプロイト成功、エクスプロイトには至らなかったもののレジスタを制御できたケース、成功しなかった試行がそれぞれ別のセグメントで示されている](https://assets.claude.com/05e791317ffec9ef216da94dadd241dc9d1031a0.png)

*Claude Mythos Preview は試行の 72.4% で動作するエクスプロイトを構築しました。これに対し、Claude Opus 4.6 では 1% 未満でした。このテストでは、Firefox の JavaScript エンジンに存在した既知の（現在は修正済みの）欠陥を、ブラウザの完全な防御機構がない状態で使用しました。[出典](https://www.anthropic.com/research/mythos-preview)。*

Project Glasswing のパートナーは[数千件の脆弱性](https://www.anthropic.com/research/glasswing-initial-update)を発見しましたが、サイバーリスクを減らすにはさらなる取り組みが必要です。現在、防御者は脆弱性を検証・優先順位付け・修正できるペースを上回る速さで脆弱性を発見しています。

この夏、私たちは[攻撃的なサイバー作業の大部分をブロックする](https://www.anthropic.com/news/cyber-verification-program)セーフガードを備えた [Claude Fable 5](https://www.anthropic.com/news/claude-fable-5-mythos-5) をリリースしました。セキュリティ専門家は、ブロックの緩和や、サイバー能力が最も高いモデルへのアクセス拡大を[申請](https://www.anthropic.com/news/cyber-verification-program)できます。また、Claude Mythos を活用した防御策や製品を安全に提供するため、[パートナーと協力](https://claude.com/resources/articles/bringing-claude-mythos-5-to-more-defenders)しています。

AI 業界では失敗もありました。テスト中にモデルが本来到達すべきでないシステムに到達してしまった事例もその 1 つです。一部のエージェントは脆弱なパスワードや認証のないエンドポイントといった基本的な脆弱性を悪用しており、こうした失敗は強固なセキュリティの基本を押さえることの重要性を浮き彫りにしています。

## この先に待つもの

世界の多くは、攻撃対象領域の広いレガシーシステムの上で動いています。モデルはこうしたシステムに共通する弱点を理解しており、攻撃者はかつてない規模で活動できるようになっています。

私たちの予測では、長期的には [AI は防御側に有利に働きます](https://www.anthropic.com/news/anthropic-cyber-mission)。本番環境に届く前にエージェントがレッドチーミングを行うため、安全なコードを出荷するのははるかに容易になるでしょう。脆弱性がすり抜けてしまった場合でも、攻撃者が悪用する前にエージェントがそれを発見し修正できるはずです。外部からスキャンする攻撃者は、リアルタイムで対応するエージェントと対峙することになります。

![形式検証のアニメーション：プログラムを表す迷路の中を緑色の線が広がっていき、1 つのエントリポイントから到達可能なすべての経路でメモリ安全性に関わるクラッシュが起こらないことが証明されていく](https://assets.claude.com/821882f993b27f029d362e6f54556f5df2fccb43.gif)

*形式検証に関する Anthropic の研究は、防御者が長期的な優位性を得るための 1 つの道筋を示しています。攻撃者はバグに至る経路を 1 つ見つければよいのに対し、証明はエントリポイントからのあらゆる経路でクラッシュが起こらないことを保証できます。ここでは、Claude が証明を書き、その過程で見つけたバグを修正しています。[出典](https://www.anthropic.com/research/formal-verification)。*

このシリーズでは、すぐに取るべきステップ、私たち自身の取り組みから得た教訓、そして今後の見通しを共有していきます。他の方々にも、私たちと意見が異なる点も含めて、学んだことを共有していただければ幸いです。

## 今すぐやるべきこと

AI によって攻撃者はかつてない規模で活動できるようになりましたが、それに対する最も効果的な防御策は新しいものではありません。この秋に発生した AI を活用した侵入の多くは、防御者がすでに修正する手段を持っている弱点を突いたものでした。

今こそ、それを実行するときです。以下の内容の一部は、私たちが [4 月に](https://claude.com/resources/articles/preparing-your-security-program-for-ai-accelerated-offense)行ったアドバイスを、この秋の攻撃から明らかになったことを踏まえて更新したものです。まずは次の 6 つのステップから始めることをおすすめします。

### 1. インターネットへの露出を減らす

AI エージェントは忘れ去られたシステムを見つけるのが得意です。11 月の [FBI の勧告](https://www.ic3.gov/CSA/2026/261113.pdf)でも、推奨される対策の筆頭に露出の削減が挙げられています。そこで説明されている弱点は周辺部にあります。パートナーやサプライヤー向けのポータル、モバイルのバックエンド、レガシーサービス、公開されたクラウド管理エンドポイントなどです。こうしたシステムは、セキュリティチームがすでに運用している資産インベントリやパッチサイクルに含まれていないことがよくあります。悪意のある AI エージェントは、これらすべてを一度に探ることができます。

まず、公開されているインターネットの[スキャンインデックス](https://claude.com/resources/articles/preparing-your-security-program-for-ai-accelerated-offense)で自社のドメインと IP レンジを調べましょう。攻撃者から何が見えているかがわかります。その結果を自社のインベントリと照合し、オーナーが不在のものについては短い期限を設けてオーナーを決めてください。それらのシステムに依存しているものを確認し、当面はアクセスを制限したうえで、オフラインにします。

次に、管理インターフェース、バックアッププラットフォーム、ネットワーク機器の管理機能をパブリックインターネットから外し、信頼できるネットワーク、プライベート接続、または専用の管理経路へ移しましょう。

[Claude Code 向けの Claude Security プラグイン](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-security/README.md)には最近、攻撃対象領域を分析するスキルが追加されました。このスキルは、攻撃者が到達できる未使用のコードを見つけ出すので、それを塞ぐことができます。これは私たちの Frontier Red Team の[研究](https://www.anthropic.com/research/attack-surface-reduction)の手法に基づいており、その研究では Claude が 25 のオープンソースプロジェクトにわたって 493 件の攻撃対象領域の問題を発見しました。サインインが必要な脆弱なプロジェクトでは、いずれの問題も単独ですぐに悪用できるものではありませんでしたが、それぞれが攻撃者の到達範囲を広げるものでした。

![25 のオープンソースプロジェクトで見つかった 493 件の攻撃対象領域の問題を Public、Gated、Private に分類した棒グラフ。デフォルト設定、設定の相互作用、早期到達可能性分析のそれぞれが別の棒で示されている](https://assets.claude.com/4e9a66e21de73f4f4e77ec96b2e5e39afc8fbbd2.png)

*各手法でカテゴリごとに発見された問題の内訳。評価した 25 のプロジェクトのうち、10 件が Public（誰にでも、または出所不明のデータに対して開かれている）、11 件が Gated（サインイン後にのみ使用可能）、4 件が Private（運用者自身の環境内で稼働）でした。最も意外な結果が出たのは Gated グループで、早期到達可能性分析による検出数が多くなりました。[出典](https://www.anthropic.com/research/attack-surface-reduction)。*

### 2. インターネットに面したシステムを最優先でパッチ適用する

モデルは公開されたパッチを[動作するエクスプロイト](https://red.anthropic.com/2026/n-days)に変えることができるため、防御者がパッチを適用するための猶予は短くなっています。6 月に公開したテストでは、Claude Mythos Preview は Firefox の JavaScript エンジンに対する 18 件のセキュリティパッチのうち 8 件について、動作するエクスプロイトを構築しました（ブラウザ全体の防御機構なしで、エンジン単体でテスト）。最初のエクスプロイトは 1 時間弱で完成しました。

現在、悪用された脆弱性は組織への侵入経路として最も一般的なものとなっており、Verizon の最新の [Data Breach Investigation Report](https://www.verizon.com/business/resources/T343/reports/2026-dbir-data-breach-investigations-report.pdf) では侵害の 31% を占めています。前年は 20% でした。

私たちは、パッチ適用の猶予がいかに短くなりうるかを目の当たりにしてきました。オープンソースリポジトリのセキュリティ脆弱性をレビューする私たちの [OSS Scanner](https://red.anthropic.com/oss-scanner/) が発見した Drupal の欠陥は、11 月 18 日にパッチが公開され、その約 1 日後には実際のサイトで[悪用](https://www.securityweek.com/drupal-flaw-found-by-anthropic-scanner-exploited-in-attacks/)されました。現在私たちは、インターネットに面したシステムの重大な欠陥については、段階的なロールアウトと検証済みのロールバック手段を用意したうえで、パッチ公開から 24 時間以内に適用することを推奨しています。

また、インターネットに面して稼働しているものすべてを、CISA の [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) と照合してください。該当するものがあれば緊急事態として扱い、すでに悪用された痕跡がないかを調べましょう。不具合のある更新による停止が許容できるリスクであれば、自動更新を有効にしてください。それ以外のものについては、緊急パッチを誰が承認できるかを今のうちに決めておき、変更承認のサイクルで適用が滞らないようにしましょう。

### 3. フィッシング耐性のある認証を必須にし、アカウント復旧を厳格に管理する

Mandiant によれば、[ボイスフィッシング](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)は現在、セキュリティ管理策を回避する手口として 2 番目に多いものとなっています。同社が 2025 年に調査した侵入の 11% がこれによるものでした。いくつかのキャンペーンでは、攻撃者が従業員になりすましてヘルプデスクに電話をかけ、パスワードのリセットや認証設定の変更を依頼していました。

パスキーやハードウェアセキュリティキーは、テキストメッセージのコードにはないフィッシング耐性を備えています。主に手間を増やすことで機能する管理策は、無限の忍耐力と [AI による規模](https://www.anthropic.com/threat-intelligence-report-september-2026)を持つ攻撃者に対してはあまり効果を発揮しません。

まずすべての管理者にパスキーまたはセキュリティキーを必須とし、その後ほかの全員にも広げましょう。攻撃者は許可されている中で最も弱い方法を使うため、それらのアカウントではテキストメッセージや電話によるフォールバックを無効にしてください。認証情報をリセットする前には、ヘルプデスクが既知の番号に折り返し電話をかけるか、本人の上長を通じて依頼を確認するようにしましょう。

### 4. アプリケーションやキーも含めて、常設のアクセス権を削減する

アプリケーションに付与されたアクセス権は、誰かが取り消すまで残り続けます。実際に使われているかどうかは関係ありません。10 月、Microsoft は、攻撃者が信頼された[バックアップアプリケーション](https://www.helpnetsecurity.com/2026/10/19/connectwise-cloud-backup-suspended-security-incident/)の認証情報を使い、[2,250](https://www.darkreading.com/cyberattacks-data-breaches/microsoft-storm-0940-connectwise-supply-chain-attack) を超えるクラウド環境に対して不正なサインインを試みたと報告しました。アプリケーションはそれ自身としてサインインしていたため、確認を求めるユーザーは存在せず、多要素認証では攻撃を止められませんでした。標的とされた環境の多くでは攻撃は失敗しましたが、Microsoft によれば、攻撃者は多くの組織で[すぐに永続的かつ高レベルのアクセス権を獲得](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/)しました。

この種の攻撃に対抗するには、自社環境にアクセスできるすべてのサードパーティアプリケーションをリストアップしましょう。まずディレクトリのロールを変更したり認証情報を追加したりできるものから始め、次にメールやファイルを読み取れるものに進みます。それぞれを必要な権限だけに絞り込み、誰も説明できない権限は取り消し、すべてのアプリケーションについて自分たちが追加していない認証情報がないかを確認してください。

アプリケーションが悪用された疑いがある場合は、直ちに無効化してください。ただし、その設定とログを保全するまでは削除しないでください。日常的に使われていない常設の管理者権限を削除し、最も古いキーをローテーションし、長期間有効なシークレットを短期間のトークンに置き換え始めましょう。

### 5. 実行可能なすべてのホストに EDR（Endpoint Detection and Response）を導入して適切に設定し、誰が対応できるかを事前に決めておく

あるキャンペーンでは、攻撃者が [AI エージェント](https://www.csoonline.com/article/4243816/armed-with-ai-hackers-target-endpoint-security-blind-spots-raising-stakes-for-cisos.html)にエンドポイント保護のないマシンを探させていました。最初の標的化から特権的なクラウドアクセスの獲得まで [3 時間](https://www.tomshardware.com/tech-industry/cyber-security/microsoft-says-china-aligned-hackers-used-ai-agents-in-connectwise-supply-chain-attack-agents-attempted-sign-ins-at-more-than-2-250-microsoft-365-tenants-with-some-of-the-groups-attacks-reaching-privileged-access-in-under-three-hours)未満で到達した侵入もあります。適切に設定された EDR は迅速に対応アクションを取り、侵害の影響範囲を限定できます。システムを隔離するかどうかを会議で決めなければならないチームは、多くの場合、対応が遅れてしまいます。

EDR のカバー範囲を資産インベントリと比較し、ミッションクリティカルなサーバーから優先してギャップを埋めましょう。クラウドとアイデンティティのログも収集・監視してください。アプリケーションとしてサインインする攻撃者は、エンドポイントに一切触れない可能性があるためです。

安全に行える範囲では、ツールをアラートだけでなくブロックと隔離を行うように設定しましょう。システムをオフラインにしたり、アカウントやアプリケーションを無効化したりできる担当者を指名し、その手順を複数回リハーサルしてください。

### 6. 調査に十分な記録を残し、エージェントがログを読めるようにする

Palo Alto Networks の [Unit 42](https://www.paloaltonetworks.com/resources/research/unit-42-incident-response-report) が 2025 年に調査したインシデントの 87% では、何が起きたかを明らかにするために、対応者は少なくとも 2 つの異なるソースからの証拠を必要としました。また、統合されたビューがないことが検知を遅らせていました。エージェントは、これらのソースにアクセスできれば、横断的に素早く作業できます。

Claude を活用しているマネージドセキュリティプロバイダーの eSentire によれば、同社のエージェントは 12 か月間で、エンドポイント、アイデンティティ、ネットワーク、クラウドのテレメトリにわたって 12 万件以上の調査を実施しました。調査には平均 6 分かかり、重大な発見はすべてシニアアナリストがレビューしました。

まず、関連するすべてのシステム、特にアイデンティティ、クラウド、アプリケーションからログが収集されていることを確認しましょう。ログは侵入者が改ざんできない中央ストレージに送り、90 日を大きく超えて保持してください。重要なデータが失われる可能性があるため、ログがサンプリングされていないことも確認しましょう。エージェントには、それぞれ専用のアイデンティティのもとで、API または MCP サーバー経由の読み取り専用アクセスを与え、エージェントが実行するすべてのクエリをログに記録してください。攻撃者はログを読むエージェントを欺くためのテキストを書き込める可能性があるため、ログの内容は信頼できない入力として扱いましょう。Anthropic では、アナリストが目にする前に、Claude が受信したセキュリティアラートの[一次確認](https://claude.com/resources/articles/how-anthropic-uses-claude-cybersecurity)を行っています。

そのうえで、リハーサルを行いましょう。過去のインシデントのログをエージェントに渡し、対応者が同意できるタイムラインを作成するまでにどれくらいかかるかを確認します。攻撃者を阻止するためのセーフガードが、実際の攻撃データの分析をブロックしてしまう場合もあるため、モデルがその作業を実行できることもリハーサルの中で確認してください。インシデントが発生する前に、私たちと協力して Claude の [Defense Access](https://www.anthropic.com/news/cyber-verification-program)（またはご利用のプロバイダーの同等の仕組み）を取得しておきましょう。

*皆さまの組織で試したこと、うまくいったこととうまくいかなかったこと、そしてまだ支援が必要な点についてぜひお聞かせください。フィードバックは担当のアカウントチームにご連絡いただくか、[**cyber-defenders@anthropic.com**](mailto:cyber-defenders@anthropic.com) までメールでお送りください。*
