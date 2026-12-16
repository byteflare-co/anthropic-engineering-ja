---
date: '2026-12-16'
final_url: https://claude.com/resources/articles/claude-for-microsoft-365-enterprise
number: 231
selector_used: article
slug: claude-for-microsoft-365-enterprise
source_url: https://claude.com/blog/claude-for-microsoft-365-enterprise
title: Advancing Claude for Microsoft 365
title_ja: Claude for Microsoft 365 のさらなる進化
---

[Claude for Outlook](https://marketplace.microsoft.com/en-us/product/WA200010724?tab=Overview) がすべての有料プランで一般提供（GA）となり、[Claude for Excel、PowerPoint、Word](https://marketplace.microsoft.com/en-us/product/WA200010725) に加わりました。

あわせて、Word での赤入れ（レッドライン）機能を刷新し、PowerPoint で Claude がデッキを作成する方法も改善しました。

### Outlook、Word、PowerPoint の新機能

**Outlook でのメールと会議。** Claude は未読メールのキャッチアップや返信の下書きを手伝います。今回のアップデートにより、下書きがあなたの文体に合っていない場合（たとえば堅すぎる、長すぎるなど）にそれを Claude に伝え、そのフィードバックを今後のメール下書きのために保存できるようになりました。定例会議（繰り返しの会議）にも対応しました。

**Word での赤入れ。** 特に契約書を扱う法務チームにとって、Claude による編集をより追いやすくしたいと考えました。Claude の変更履歴は一か所にまとめて一覧表示され、それぞれを承諾または却下できるようになりました。また、拡張サイドバーではチャットの横に編集内容が表示されるため、いずれかの編集について疑問があればその場で質問できます。

![A screenshot showing tracked changes](https://assets.claude.com/5e911ef188dcd5372ad34a3fab6a625252e2e868.png)

Claude はすべての変更履歴を一か所に一覧表示し、チャットの横の拡張サイドバーに編集内容を表示します。このスクリーンショットはデモ用の情報で生成したもので、説明のみを目的としています。

**PowerPoint でのデッキ作成。** Claude は、会社のテンプレートに沿うことや、データに適したグラフを選ぶことが上手になりました。また、複数のスライドを同時に作業でき、最初に作成したスライドを残りのデッキのスタイルガイドとして使用します。

![A screenshot showing Claude working in PowerPoint](https://assets.claude.com/64fc467f059229331bce9025e993c389d5c23b60.png)

PowerPoint のデッキで作業する Claude の様子を示したイメージ画像です。

> 「社内評価において、Claude for PowerPoint の改善は明らかで、基本的な書式設定だけでなくビジュアル面の完成度も向上しています。当社のコンサルタントもそれを実感しており、レイアウトの理解が大きく改善し、スライドがより本番で使える水準に近づいたと報告しています。」

Abhirath Sharma、Manager, TSG Product Management、Bain & Company

> 「PwC では、チームが日々頼りにしている Microsoft 365 ツールの中で Claude for PowerPoint を活用しており、複雑な分析をクライアントにとって明快で説得力のあるストーリーへと変える水準を引き上げています。私たちのメンバーは、クライアントが大きな価値を感じる部分、つまり考えを検証し、洞察を磨き、提言を形づくることに力を注いでいます。すべての成果物は、クライアントに届く前に必ず人によるレビューを受けます。それが、信頼とともに AI をスケールさせる方法です。」

Sanjay Subramanian、Anthropic Alliance Leader and Principal、PwC US

### セキュリティチーム向けのコントロール

Enterprise プランでは、セキュリティチームが [Compliance API](https://support.claude.com/en/articles/13015708-access-the-compliance-api) を通じてアドインのセッションを確認したり、アクティビティを自社の [OpenTelemetry コレクター](https://support.claude.com/en/articles/14447276-configure-a-custom-opentelemetry-collector-for-office-agents)にストリーミングしたりできます。また、カスタマー管理の鍵でアドインのデータを暗号化することも可能です。[Microsoft Purview](https://claude.com/resources/articles/microsoft-purview-sensitivity-labels) を利用している場合は、どの秘密度ラベルを対象外（アクセス禁止）にするかを選択できます。

### はじめ方

管理者は Microsoft 365 管理センターからアドインをインストールできます。[Excel、PowerPoint、Word](https://marketplace.microsoft.com/en-us/product/WA200010725) 用のリスティングと、[Outlook](https://marketplace.microsoft.com/en-us/product/WA200010724?tab=Overview) 用のリスティングがそれぞれ用意されています。展開計画についてのご相談は、[営業チームにお問い合わせください](https://claude.com/contact-sales)。

Amazon Bedrock、Google Cloud Vertex AI、Microsoft Foundry、または独自のゲートウェイを通じて Claude を利用しているお客様は、[Enterprise Admin Console](https://claude.com/docs/office-agents/admin-console)（ベータ版）からアドインを管理できるようになりました。
