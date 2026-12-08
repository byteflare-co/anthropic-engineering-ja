---
date: '2026-12-08'
final_url: https://claude.com/resources/articles/claude-tag-generally-available-in-slack
number: 216
selector_used: article
slug: claude-tag-generally-available-in-slack
source_url: https://claude.com/blog/claude-tag-generally-available-in-slack
title: Claude Tag is now generally available in Slack
title_ja: Claude Tag が Slack で一般提供開始
---

![Mila が Slack で @Claude に今週のフィードバックのまとめを依頼し、Claude が完成したチェックリストで返信している](https://assets.claude.com/2d4ad15aee741526041fa24df17a825b7e721d37.png)

Claude Tag が Slack で一般提供（GA）となりました。スレッドで **@Claude** をタグ付けするだけで、チームがすでに会話している場所で Claude に仕事を任せられます。

Claude をチャンネルに招待すると、Claude は会話やスレッドを理解できるため、誰かが大きな文脈を説明しなくても、会話に加わったり作業を引き受けたりできます。Claude はチームの一員のように参加し、新しいメッセージが届くたびに適応します。そのため、チーム全体で Claude を導いたり、誰かが途中までやった作業を Claude に引き継がせたりできます。

現在、100 か国以上の 20,000 を超える組織が毎週 Claude Tag を利用しています。6 月の最初の[ベータ版（新しいタブで開きます）](https://www.anthropic.com/news/introducing-claude-tag)リリース以降、新しい機能や管理者向けのコントロールも追加してきました。ユーザーは、自分の依頼に対して Claude に[個人用コネクタ（新しいタブで開きます）](https://claude.com/docs/claude-tag/concepts/personal-connectors)を使わせたり、Claude をグループ DM に追加したりできます。管理者は [Slack Connect チャンネル（新しいタブで開きます）](https://claude.com/changelog/claude-tag-slack-connect)で Claude Tag を有効にできるようになりました。Enterprise では、管理者は委任管理に加えて、Claude Tag とそのアクセスを管理するための [Claude Tag API（新しいタブで開きます）](https://claude.com/changelog/claude-tag-api)（ベータ版）も利用できます。

## チームがスレッドの中で成し遂げること

Claude は、チャンネルの最近のメッセージ、自身のメモリ、そしてチームが与える指示をもとに、いつ介入するかを判断します。Claude はチャンネルごとにメモを残し、メンバーはそれを修正できます。そのため Claude は時間とともにチームの仕事の進め方についての文脈を蓄積し、それをもとに[タグ付けされなくても会話に加わる（新しいタブで開きます）](https://claude.com/changelog/claude-tag-reads-the-channel)かどうかを判断します。この動作をオフにするには、チャンネルを「Only when @-mentioned」に設定します。

話しかけるだけで具体的な指示を与えれば、Claude は組織固有のさまざまな振る舞いや役割を担えるようになります。GitHub を接続したエンジニアリングチームなら、バグを報告して[プルリクエストのドラフトを受け取る（新しいタブで開きます）](https://claude.com/resources/articles/claude-tag-guide-for-startups)ことができます。Snowflake のようなデータウェアハウスを接続すれば、チャンネルの誰もが自然な言葉でデータに関する質問をし、私たち自身のチームと同じように[クエリとチャートを受け取る（新しいタブで開きます）](https://claude.com/resources/articles/self-service-data-analytics-in-slack-how-anthropic-deploys-claude-tag-for-ad-hoc-questions)ことができます。

![Theo が Slack で @Claude に週ごとのサインアップ数を尋ね、Claude が 4 週連続で増加している棒グラフで返信している](https://assets.claude.com/c1d6c7c8e49ddc9d0a9ed0dd6c574e5eeb8608fd.png)

多くのチームが、オンコールのアラート、バグ報告、サポートリクエストのトリアージと調査を担う一次対応者として Claude を設定しています。Claude によるインシデント調査の約 5 件に 4 件は、誰もタグ付けしないうちに始まっています。

[アラートを監視するよう設定する（新しいタブで開きます）](https://claude.com/docs/claude-tag/admins/setup-oncall)と、Claude は接続されたツールを使って調査を行えます。アラートを拾った場合、Claude は通常 1 分以内に返信します。

「私たちのチームは Claude Tag を使って、Slack に届いた本番アラートから、調査、プルリクエスト、人間によるレビュー、そして最終的な解決までを進めています」と、Carvana の SVP of Engineering and Analytics である Alex Devkar 氏は述べています。同社のリテールサイエンスチャンネルでは、Claude が同じアラートを何度も片付けるのではなく、繰り返し発生する根本原因にチームが対処できるよう支援したことで、アラート量が [56% 減少しました（新しいタブで開きます）](https://claude.com/customers/carvana)。

Anthropic 社内の新しいサービスの 1 つで約 44 件のテストが実行されなくなったときには、Claude がその原因を、その日の朝に有効化された[フィーチャーフラグまで突き止め（新しいタブで開きます）](https://claude.com/resources/articles/ai-ci-cd-on-call)、チームがそれを元に戻した後にエラー率がベースラインに戻ったことを確認しました。

## コントロールと可視性を保ちながら展開する

![#eng-oncall と #incidents に読み取り専用の監視アクセスを付与しているアクセス割り当てテーブル](https://assets.claude.com/22fa64d14946379153dbc4b5f754024ee181830a.png)

Claude は当初、外部システムへの独自のアクセス権を一切持っていません。管理者は、追加した各コネクタをどのチャンネルで共有するかを選択します。コネクタタブでサービスに対して最初に保存された認証情報は、Slack 全体に適用されます。各メンバーはカレンダー、ドライブ、CRM などの自分のアカウントを接続することもでき、それによって Claude はそのメンバーのためにより多くのことを行えるようになります。Claude は、各ツールの監査ログに表示される[専用のサービスアカウント（新しいタブで開きます）](https://claude.com/resources/articles/agent-identity-access-model)のもとでチャンネル内で動作するよう設定できます。また、メンバー自身のコネクタを使って Claude が行った操作は、そのメンバーの名前で記録されます。

Anthropic がホストするチャンネルセッションはサンドボックス内で実行され、管理者が追加した認証情報はその中には置かれません。デフォルトでは、Claude は自分が参加していないパブリックチャンネルも検索できます。Owner はこの検索アクセスを制限でき、検索にはプライベートチャンネルは含まれません。

ペアリングされたワークスペースでは、Owner が[制限する（新しいタブで開きます）](https://claude.com/docs/claude-tag/admins/restrict-access)までは誰でも Claude をタグ付けできます。一方、ゲストチャンネルと Slack Connect チャンネルでは、管理者が有効にするまで Claude はオフのままです。また、チャンネル内のパーミッションチェッカーによって、Claude が実行しようとしているアクションにフラグを立てたり、停止したりすることもできます。

Slack への Claude の追加にはシート単位の料金はかからず、チャンネルやグループ DM での作業は、利用可能な場合は[利用上限（新しいタブで開きます）](https://claude.ai/redirect/claude_com.v1.aa870a07-e049-41f5-9a96-08feaf3e5d79/admin-settings/usage/claude-tag)の範囲内で使用量に応じて課金されます。接続済みアカウントからの 1 対 1 の DM は、その上限とは別に、その人のシートに課金されます。

![組織全体の上限とチャンネルごとの上限に対する支出。#eng-oncall が上限に近づいている](https://assets.claude.com/b0c88c2a4f09b887f90cd69a92c7134ae23e1919.png)

## はじめに

Claude Tag は Team プランと Enterprise プランで利用できます。Owner は、ワークスペースをペアリングして利用上限を設定することで、[Claude Tag をセットアップして有効にします（新しいタブで開きます）](https://claude.ai/redirect/claude_com.v1.aa870a07-e049-41f5-9a96-08feaf3e5d79/admin-settings/claude-tag)。Team プランでは、先に使用量クレジットを購入します。

Claude Tag は、ゼロデータ保持（ZDR）、顧客管理の暗号鍵、または Claude Code と Cowork 向けの HIPAA 構成を利用している組織では利用できず、データレジデンシーにも対応していません。BAA の対象外であるため、保護対象保健情報（PHI）を扱わない作業でのみ使用してください。詳細は [Help Center（新しいタブで開きます）](https://support.claude.com/en/articles/15594475-what-is-claude-tag) と[セキュリティとデータに関するドキュメント（新しいタブで開きます）](https://claude.com/docs/claude-tag/concepts/security-and-data)をご覧ください。

まずは、忙しいトリアージチャンネルやオンコールチャンネルから始めましょう。そこに Claude を追加し、次の依頼で Claude をタグ付けしてみてください。
