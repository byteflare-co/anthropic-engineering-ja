---
date: '2026-12-15'
final_url: https://claude.com/resources/articles/claude-science-easier-to-use-and-share
number: 228
selector_used: article
slug: claude-science-easier-to-use-and-share
source_url: https://claude.com/blog/claude-science-easier-to-use-and-share
title: Making Claude Science easier to use and share
title_ja: Claude Science をより使いやすく、共有しやすく
---

Claude Science はスタンドアロンアプリから Web 版およびデスクトップ版の Claude へと移行し、その中核機能もそのまま引き継がれます。科学データベースを検索し、自分の計算クラスター上で数時間におよぶ解析や GPU ジョブを実行し、生データを再現可能な図へと変換できます。すべての図にはそれを生成したコードが付属するため、どのようにしてその結果にたどり着いたのかを確認できます。

Claude への移行により、[Claude Science (opens in new tab)](https://claude.com/product/claude-science) はさらに使いやすくなります。Team プランと Enterprise プランでは、作業内容を共有して同僚が続きから作業を引き継げるようになりました。別途ソフトウェアをインストールする必要はなく、一度セットアップすれば、長時間実行される解析の進捗を別のコンピューターや Claude モバイルアプリから確認できます。

Claude Science は、天体物理学、化学、物理学などの分野で活用されてきました。

- [天体物理学 (opens in new tab)](https://www.anthropic.com/research/the-missing-map-of-the-sky)：それぞれ空の一部しかカバーしていない複数のサーベイを統合・較正し、これまで一度も観測されていなかった約 3 分の 1 の領域を予測することで、初の全天紫外線マップを作成しました。手作業では数週間かかるところを、数日で完了しました。
- [化学 (opens in new tab)](https://www.anthropic.com/research/Claude-accelerates-protein-design#claude-runs-the-analytical-chemistry-workflow)：定期的な品質管理サンプルの生データファイルを 25 分未満で処理・解釈しました。その結果はラボ自身の処理結果と一致し、純度はラボの 96.33% に対して 96.4% と測定されました。
- [物理学 (opens in new tab)](https://www.anthropic.com/research/yes-claude-can-do-nine-loops)：シンプルなプロンプトから 9 ループの散乱振幅を計算し、従来の記録を 1 ループ上回りました。その記録の樹立に携わった物理学者が結果を検証しています。

今後も、科学研究のために特化した新機能を追加していきます。今月初めにアプリのユーザーと管理者の皆さまにお知らせしたとおり、スタンドアロンの Claude Science アプリは、Pro、Max、Ultra、Team プランでは 2026 年 12 月 16 日まで、Enterprise プランでは 2027 年 1 月 8 日まで利用できます。

## 既存の作業を移行する方法

Claude Science アプリへのアクセスが終了しても、アプリで行った作業が削除されることはありません。この作業は Claude アカウントではなく、Claude Science アプリがインストールされたコンピューターまたはサーバー上に保存されているため、Anthropic が自動的に移行することはできません。プロジェクト、チャット、ファイル、プロジェクトメモリを Claude に移行するには、アプリを使用していたコンピューターで [claude.ai/move-claude-science (opens in new tab)](https://claude.ai/redirect/claude_com.v1.1fe4ea2c-a40c-4fe8-8473-1a2bf35c26b0/move-claude-science) にアクセスしてください。

- **Pro、Max、Ultra プラン**：いつでも作業を移行できます。
- **Team、Enterprise プラン**：先に管理者が作業の移行を許可する必要がある場合があります。

ラボのマシンやクラスターを接続していた場合は、[再度セットアップ (opens in new tab)](https://claude.com/docs/claude-science-in-claude/your-own-compute)する必要があります。

## 提供状況

Claude Science はベータ版として有料プランに含まれており、料金に変更はありません。

- **Pro、Max、Ultra プラン：** [claude.ai/science (opens in new tab)](https://claude.ai/redirect/claude_com.v1.1fe4ea2c-a40c-4fe8-8473-1a2bf35c26b0/science) で有効にできます。
- **Team、Enterprise プラン：** オーナーが[組織設定 (opens in new tab)](https://claude.ai/redirect/claude_com.v1.1fe4ea2c-a40c-4fe8-8473-1a2bf35c26b0/admin-settings/claude-science)で有効にでき、ラボのコンピューターへの接続を管理者が許可する必要がある場合もあります。その後、メンバーは [claude.ai/science (opens in new tab)](http://claude.ai/redirect/claude_com.v1.1fe4ea2c-a40c-4fe8-8473-1a2bf35c26b0/science) で有効にできます。まだ組織で利用できない場合は、[FAQ (opens in new tab)](https://claude.com/docs/claude-science/migration-faq) をご覧ください。

**ライフサイエンス研究向け**

[ライフサイエンスプラグイン (opens in new tab)](https://claude.com/docs/claude-science-in-claude/connectors-and-skills)を追加すると、Claude を PubMed、UniProt、GEO などのデータベースに接続できます。生物学研究を行う組織は、[Life Sciences Verification Program (opens in new tab)](https://www.anthropic.com/news/life-sciences-verification-program) に[申請 (opens in new tab)](https://claude.com/form/life-sciences-verification-program)することもできます。このプログラムでは Claude が用いるセーフガードを調整し、チームがより幅広い作業を行えるようにします。
